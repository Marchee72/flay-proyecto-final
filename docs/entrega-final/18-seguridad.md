# 18. Seguridad

> **Requisito de la cátedra (Última entrega, punto 18):** *"Seguridad."*
> Es además uno de los **dos requisitos obligatorios** declarados desde el abstract: *"buenas prácticas de seguridad"*.

El diseño de seguridad está en § 12.11. Este punto dice qué hay que proteger y de qué, qué control
de § 12.11 quedó implementado y cómo se verificó, qué falta, y cómo se opera. Los controles siguen
la guía de verificación de OWASP (OWASP Foundation, 2021a) y la clasificación de activos sigue
ISO/IEC 27001 (International Organization for Standardization, 2022).

## 18.1 Alcance y activos a proteger

| Activo | Sensibilidad | Qué pasa si se expone o altera |
|---|---|---|
| Deuda y morosidad por unidad | Crítica | Afecta el crédito y la reputación del vecino; es el dato más sensible (RN-13) |
| Datos personales de consorcistas | Alta | Incumplimiento de la Ley 25.326 y daño a la administradora |
| Comprobantes, liquidaciones y pagos | Alta | Una alteración compromete la rendición de cuentas del consorcio |
| Documentación del consorcio | Media | Reglamentos, contratos y actas; algunos reservados al consejo |
| Credenciales y sesiones | Crítica | Dan acceso a todo lo anterior |
| Credenciales de la pasarela de pago | Crítica | Permitirían operar la cuenta de cobro de la administradora |
| Bitácora de auditoría | Crítica | Sin ella no hay reconstrucción posible después de un incidente |

El sistema no recibe ni guarda datos de tarjetas: el cobro en línea ocurre en la pasarela, a la que
el consorcista es redirigido (§ 12.4.7).

## 18.2 Modelo de amenazas

Las amenazas se identificaron con STRIDE sobre la arquitectura de § 12.1.

| # | Amenaza | Contramedida principal |
|---|---|---|
| A1 | Lectura de datos de otro consorcio | Filtro por consorcio en la capa de acceso a datos (RN-12, RT-04) |
| A2 | Robo o prueba de credenciales | Derivación lenta de contraseñas, bloqueo tras intentos fallidos, mensaje único de error |
| A3 | Inyección de SQL | Consultas parametrizadas exclusivamente |
| A4 | Ejecución de código en el navegador | Escapado por defecto del entorno de renderizado |
| A5 | Archivo malicioso subido como comprobante | Lista cerrada de tipos, límite de tamaño, almacenamiento fuera del alcance de ejecución |
| A6 | Acceso directo a un comprobante sin sesión | Enlaces firmados de vencimiento corto (D-01, remediado) |
| A7 | Alteración de un importe ya liquidado | Liquidación inmutable, auditoría por disparadores, permisos mínimos |
| A8 | Datos personales enviados a un servicio de IA | Proyección explícita y saneamiento antes de cada llamada (RNF-13) |
| A9 | Pérdida de datos | Respaldos de la base administrada con restauración a un punto en el tiempo |
| A10 | Abuso de un usuario interno | Bitácora de cada cambio económico, sin posibilidad de borrarla |
| A11 | Escalada de privilegios salteando la interfaz | Autorización en el servidor en cada caso de uso |
| A12 | Notificación de pago falsificada | Firma de la notificación verificada y pago confirmado contra la pasarela |

A1 es el riesgo principal del proyecto (RT-04): mostrarle a un vecino la deuda de un edificio ajeno
es una falta legal y la pérdida del cliente. Por eso es el único control que no depende de que cada
consulta se escriba bien.

## 18.3 Controles implementados y verificados

Cada control de § 12.11 con su estado. **Implementado** quiere decir que está en el código y tiene
una prueba que lo afirma; **plataforma**, que lo provee el servicio administrado sin código propio;
**pendiente**, que no está.

### 18.3.1 Autenticación y sesiones

| Control (§ 12.11.1) | Estado | Cómo |
|---|---|---|
| Derivación de contraseñas con costo configurable (RNF-04) | Implementado | Argon2id |
| Longitud mínima de 12 caracteres | Implementado | Al elegir y al cambiar la contraseña |
| Cotejo contra listas de contraseñas filtradas | **Pendiente** | — |
| Bloqueo tras intentos fallidos | Implementado | Cinco fallos seguidos bloquean 15 minutos; el error es el mismo para cuenta inexistente, clave errónea o bloqueo, y el tiempo de respuesta no delata si el correo existe |
| Cookies de solo servidor, seguras y de misma procedencia; identificador nuevo al ingresar | Implementado | Sesión cifrada de Auth.js |
| Restablecimiento de un solo uso, vencimiento breve, sin revelar si el correo existe | Implementado | Se guarda solo el resumen del enlace |

### 18.3.2 Autorización

| Control (§ 12.11.2) | Estado | Cómo |
|---|---|---|
| Filtro por consorcio en la capa de acceso a datos | Implementado | Una extensión del cliente de base de datos inyecta el consorcio activo; `filtro-unico.spec.ts` falla si alguien escribe el filtro a mano (SC-003) |
| Rol verificado en la capa de aplicación | Implementado | Cada caso de uso pasa por una sola envoltura de autorización |
| Nómina de deudores solo para administración y consejo (RN-13) | Implementado | PA-03 |
| Filtro por consorcio y visibilidad **antes** de recuperar documentación | Implementado | En la consulta de similitud; PA-04 |
| Pruebas de acceso cruzado por entidad | Implementado | PA-01 a PA-07 (§ 15.3) |
| Consorcio archivado en solo lectura (RN-22) | Implementado | Disparador que rechaza toda escritura |

### 18.3.3 Validación e integridad

| Control (§ 12.11.3) | Estado | Cómo |
|---|---|---|
| Consultas parametrizadas | Implementado | Mapeador objeto-relacional y plantillas parametrizadas; ninguna concatenación |
| Escapado en el navegador | Implementado | Por defecto del entorno de renderizado |
| Política de seguridad de contenido | **Pendiente** | Sin cabecera propia |
| Falsificación de petición entre sitios | Implementado | Las acciones de servidor verifican el origen; cookies de misma procedencia |
| Archivos: tipo, tamaño, fuera del alcance de ejecución, enlace firmado | Implementado en parte | Tipo por lista cerrada declarada, no por contenido; tamaño máximo antes de transferir; almacenamiento de objetos aparte; enlaces de 10 minutos (D-01) |
| Huella de comprobantes para detectar duplicados | **Pendiente** | D-02, PR-05 |
| Esquemas de validación en el servidor | Implementado | Además del cliente, que solo ayuda (§ 14.2) |
| Salida de servicios externos validada contra esquema | Implementado | Una salida malformada se descarta (RN-14) |
| Importes en decimal de precisión fija | Implementado | Regla de análisis estático que prohíbe aritmética de punto flotante con dinero |
| Pago en línea: firma, verificación y un solo registro | Implementado | Firma de la notificación con tolerancia de cinco minutos; candado sobre el intento (§ 12.4.7) |
| Voto inmutable y orden del día fijo (RN-17, RN-18) | Implementado | Disparadores de base de datos |

### 18.3.4 Protección de la información

| Control (§ 12.11.4) | Estado | Cómo |
|---|---|---|
| Cifrado en tránsito con transporte estricto (RNF-05) | Plataforma | La plataforma de despliegue solo sirve por HTTPS |
| Cifrado en reposo | Plataforma | Base y almacenamiento de objetos administrados |
| Credenciales de la pasarela cifradas | Implementado | Cifrado autenticado por administradora; la pantalla muestra cuatro caracteres |
| Minimización hacia servicios de IA (RNF-13) | Implementado | Proyección explícita, saneamiento y exclusión de nóminas; pruebas canario lo verifican |
| Sala de asamblea sin datos en el canal | Implementado | El canal avisa que algo cambió y cada pantalla relee con sus permisos |
| Respaldos diarios, retención de 30 días (RNF-09) | Plataforma | Restauración a un punto en el tiempo de la base administrada |
| Restauración probada antes de la puesta en marcha | **Pendiente** | PN-05 |
| Retención de 10 años | Implementado | Lo que tiene historia se archiva, no se borra (RN-22) |
| Anonimización de la dirección de origen a los 24 meses | **Pendiente** | La bitácora no guarda la dirección de origen todavía |
| Exportación en formato abierto | Implementado | CSV de gastos, liquidaciones y pagos (§ 6.4.5) |
| Secretos fuera del repositorio | Implementado | Variables de entorno; escaneo de secretos en cada integración |

### 18.3.5 Auditoría y monitoreo

| Control (§ 12.11.5) | Estado | Cómo |
|---|---|---|
| Disparadores de base de datos sobre los datos económicos (RN-15) | Implementado | 31 tablas: gastos, liquidaciones, pagos, unidades, coeficientes, reclamos, reservas, asambleas, credenciales de pago y más |
| Bitácora de solo agregado (RNF-12) | Implementado | El usuario de la aplicación no tiene permiso de modificar ni borrar; SC-008 |
| Registro de lecturas de datos sensibles | **Pendiente** | Hoy se registran cambios, no consultas |
| Contenido: usuario, acción, entidad, antes y después, momento | Implementado | Falta la dirección de origen |

## 18.4 Cumplimiento de la Ley 25.326 de Protección de los Datos Personales

| Obligación | Cómo se cumple |
|---|---|
| Finalidad (art. 4) | Los datos se usan para liquidar, cobrar, comunicar y atender reclamos del consorcio; nada más |
| Calidad y minimización (art. 4) | Se pide lo necesario para cada función; a los servicios de IA no sale ningún dato identificatorio (RNF-13) |
| Seguridad (art. 9) | Los controles de § 18.3 |
| Confidencialidad (art. 10) | La deuda nominal solo la ven administración y consejo (RN-13) |
| Acceso (art. 14) | Cada consorcista ve en el sistema sus expensas, pagos, reclamos y reservas |
| Rectificación (art. 16) | La administración corrige los datos de contacto a pedido; la contraseña la cambia el propio usuario |
| Supresión | Los datos económicos se conservan diez años por obligación contable (CCyC art. 328); el acceso se cierra al terminar la última ocupación (RN-24) |
| Prestación por cuenta de terceros (art. 25) | Grupo Delta es responsable del tratamiento y el proveedor de Flay, encargado, según el contrato de § 6.4 |
| Decisiones automatizadas (art. 20) | Ninguna salida de IA impacta un dato económico ni decide sobre una persona sin confirmación humana (RN-14) |
| Registro de bases (art. 3) | A cargo de Grupo Delta, con asistencia del equipo |

## 18.5 Verificación externa: auditoría de seguridad y penetración

La auditoría independiente presupuestada en § 6.1.2 **no se ejecutó**. Es la puerta de la puesta en
producción (hito de § 10.7): un hallazgo de severidad alta la bloquea. Su alcance, en orden, es el de
§ 12.11.6: aislamiento entre consorcios y administradoras, autenticación y sesiones, archivos
cargados, autorización por caso de uso y las diez categorías de riesgo de OWASP (OWASP Foundation,
2021b).

Hasta entonces, la verificación es la interna. Las pruebas de acceso cruzado PA-01 a PA-07 pasan, el
gate corre el análisis estático y las pruebas en cada cambio, y la integración continua agrega el
escaneo de secretos y la auditoría de dependencias. El registro de defectos de § 15.4 tiene dos hallazgos de
severidad media:

| Hallazgo | Estado |
|---|---|
| D-01: los enlaces de los comprobantes no vencían | **Remediado**: dirección prefirmada de 10 minutos (PA-07) |
| D-02: el mismo comprobante se puede subir dos veces | **Abierto**: falta la huella del archivo (PR-05) |

## 18.6 Procedimiento operativo de gestión de incidentes

| Fase | Plazo | Qué se hace |
|---|---|---|
| 1. Detección | Inmediato | Alerta, registro anómalo o aviso de un usuario |
| 2. Contención | 2 h | Revocar sesiones, bloquear cuentas o cortar el servicio. **La bitácora no se toca** |
| 3. Evaluación | 24 h | Consorcios, cuentas y registros afectados, y desde cuándo |
| 4. Aviso al cliente | 24 h | Informe preliminar a Grupo Delta |
| 5. Aviso a titulares y autoridad | 72 h | Si hubo datos personales comprometidos, Grupo Delta avisa a los afectados y a la autoridad de aplicación, con asistencia del equipo |
| 6. Remediación | Según severidad | Corrección de la causa, prueba que la reproduce y despliegue |
| 7. Informe posterior | 15 días | Cronología, causa raíz, impacto y mejoras |

Preservar la bitácora en la contención no se negocia: restaurar o vaciar la base en ese momento
destruye la evidencia que dice qué pasó y a quién.

## 18.7 Seguridad en el ciclo de vida del desarrollo (DevSecOps)

1. **Secretos.** Ninguno en el repositorio: viven en variables de entorno, con una plantilla sin
   valores. La integración continua escanea cada commit en busca de secretos.
2. **Dependencias.** La integración continua rechaza un cambio si alguna dependencia de producción
   tiene una vulnerabilidad alta o crítica conocida.
3. **Permisos mínimos.** La aplicación se conecta con un usuario sin permisos de definición de datos
   ni de modificar la bitácora; las migraciones usan otro.
4. **Revisión.** Ningún cambio entra a la rama principal sin la aprobación del otro integrante
   (§ 8.3), y las superficies críticas —autenticación, aislamiento y liquidación— se programaron en
   pareja.

## 18.8 Resultados finales de la verificación de seguridad

| Indicador | Meta | Resultado |
|---|---|---|
| Controles de § 12.11 | Todos | 29 implementados (uno en parte), 3 provistos por la plataforma y 6 pendientes (§ 18.3) |
| Pruebas de acceso cruzado | 100 % | PA-01 a PA-07 pasan |
| Hallazgos altos o críticos abiertos | 0 | 0 en la revisión interna; la auditoría externa no se hizo |
| Hallazgos medios | Documentados | 2: D-01 remediado, D-02 abierto |
| Restauración de respaldo probada | Antes de producción | No ensayada (PN-05) |
| Dependencias de producción con vulnerabilidades altas | 0 | 0, verificado en cada integración |
| Secretos en el historial | 0 | 0, verificado en cada integración |

Antes de producción quedan: la auditoría externa, el ensayo de restauración, la huella de
comprobantes, la política de seguridad de contenido, el cotejo de contraseñas filtradas y el
registro de lecturas sensibles con su dirección de origen.
