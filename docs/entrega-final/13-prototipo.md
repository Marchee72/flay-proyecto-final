# 13. Prototipo

> **Requisito de la cátedra (Última entrega, punto 13):** *"Prototipo."*

## 13.1 Naturaleza del prototipo

Conforme a § 8.4 conviven dos prototipos: el de interfaz, desechable, que se valida con el cliente y
se descarta (§ 13.2), y el **prototipo del sistema, evolutivo, que se convierte en el sistema
entregado**. Este último es el que exige este punto: el resultado de las tres iteraciones de § 8.3.1,
desplegado y operativo, no una maqueta.

## 13.2 Prototipo de interfaz — resultado de la validación

El prototipo de interfaz del paquete 2.5 no se hizo como entregable aparte. Al 09/09/2026 no había
pantallas ni acta de validación, la prueba de concepto del paquete 5.1 pasó a la iteración 3 (donde
se ejecutó, § 8.4.3) y la demostración de la iteración 1 se postergó porque la etapa de andamiaje no
construía ningún requerimiento. La validación con el cliente de las seis pantallas de § 12.5.3 quedó
pendiente de reprogramación sobre el prototipo evolutivo.

## 13.3 Alcance del prototipo entregado

Está construido el alcance vigente de § 9.14: 751 puntos de función sin ajustar, que son los 433
comprometidos en § 9.11, diez funcionalidades diferidas que se reincorporaron y RF-27 a RF-33. Las
trece diferidas restantes siguen con su paliativo (§ 13.7). Desde la iteración 3 las pantallas
cuelgan del consorcio en la ruta, con un resumen por consorcio y una bandeja global de lo que espera
decisión.

| Módulo | Requerimientos | Lo construido |
|---|---|---|
| Usuarios, roles y habilitaciones | RF-03 | Invitación por correo, habilitación en tres niveles (plataforma, administradora, consorcio), bloqueo por intentos fallidos, recuperación de contraseña por enlace de un solo uso, alta y fin de alquiler, y acceso que sigue a las ocupaciones (RN-23, RN-24) |
| Consorcios y unidades | RF-01, RF-02 | Administradoras con su CUIT; padrón con tipo de unidad, cambio de coeficiente hacia el futuro y suma exacta impuesta por un disparador diferido; importación de padrón y ocupantes desde planilla, que registra y no invita |
| Gastos y comprobantes | RF-04 a RF-06, RF-10 | Alta, edición y baja en período abierto; comprobante subido directo al almacenamiento; carga asistida con confirmación humana; exportación |
| Liquidación | RF-07, RF-08 | Motor del dominio con 100 % de ramas y coincidencia al centavo con las tres planillas del cliente; emisión en una transacción, anulación de la última vigente y reemisión con el candado en la base; documento por unidad en diferido; hasta tres vencimientos con recargo, congelados al emitir (RN-25, RN-26) |
| Pagos y morosidad | RF-09, RF-28 | Imputación por antigüedad; saldo a favor aplicado en la emisión siguiente; nómina de deudores solo para administración y consejo; instrucciones de pago por consorcio; **pago en línea en entorno de prueba de la pasarela**, confirmado por tres caminos con un solo registro y credenciales cifradas por administradora |
| Reclamos | RF-11 a RF-13 | Máquina de estados con historial, RN-11 impuesta por la base, sugerencia de clasificación que no decide y aviso al vecino en cada cambio |
| Reservas | RF-15, RF-16 | Espacios con reglas y horario en hora argentina; superposición rechazada por una restricción de exclusión de la base; la deuda vencida bloquea la reserva |
| Proveedores | RF-17 | Alta y edición, también al confirmar una factura |
| Comunicación y documentación | RF-14, RF-18 a RF-20 | Novedades con aviso; documentos con visibilidad, indexación en segundo plano y consulta que cita o se abstiene; sugerencias de configuración desde reglamentos, actas y contratos (RN-14); avisos por la cola con reintentos y campana de notificaciones |
| Indicadores | RF-21 a RF-25 | Seis indicadores sobre vistas materializadas, validados contra un cálculo independiente con tolerancia cero |
| Asistente conversacional | RF-27 | Consulta y opera en lenguaje natural dentro de lo que el rol permite; propone y ejecuta solo tras confirmación; sin datos personales (RNF-13) |
| Asambleas | RF-29 a RF-33 | Convocatoria con orden del día fijo, poderes, quórum, votación por unidad con doble mayoría en una sala en vivo, decisión provisoria con oposición, acta redactada con ayuda de IA, revisada y firmada por cuatro personas |
| Archivado | RN-22 | Consorcio, espacio y documento se archivan con historia o se borran sin ella, y se restauran; el archivado queda en solo lectura por un candado de la base |
| Auditoría | RF-26 | Todas las tablas económicas y de servicios auditadas por disparador; la aplicación no puede escribir la bitácora |

### Lo que la iteración 3 deja verificado

Lo que las tres iteraciones dejaron medido (el detalle de cada prueba, en el punto 15):

| Criterio | Medición |
|---|---|
| Suma de coeficientes de los consorcios de § 13.4 | `100.00000000` en ambos, comparada en decimal |
| Cuadratura del prorrateo sobre 1, 12, 96 y 100 unidades | Tolerancia cero; 33 pruebas de dominio sin base, 100 % de ramas |
| Tres liquidaciones reales del cliente | Coincidencia al centavo (§ 15.2.1) |
| Liquidación de 100 unidades (RNF-07) | 1.155 ms en la peor de cinco corridas, contra 30.000 |
| 96 documentos en diferido | 38 s en dos disparos, contra 10 min; una falla inyectada deja intactos los otros 95 |
| Emisión doble y reservas concurrentes (RN-10) | Exactamente una prospera; la otra la rechaza la base |
| Aislamiento por consorcio y por rol (RT-04) | 92 pruebas de integración; ningún filtro escrito a mano; la expensa ajena por identificador directo responde «No encontramos lo que buscabas» |
| Tiempo de respuesta (RNF-06) | p95 de 363 ms en el listado de 10.800 gastos y de 184 ms en el panel de indicadores |
| Indicadores contra cálculo independiente | 554 filas, tolerancia cero |
| Extracción de comprobantes (PI-01) | 149 de 150 campos sobre 30 comprobantes, contra el 80 % |
| Búsqueda semántica (PI-06) | 20 de 20 preguntas con el fragmento correcto entre los tres primeros, contra el 85 % |
| Abstención sin respaldo (PI-07) | Diez preguntas sin respuesta, diez abstenciones, cero invenciones |
| Confirmación humana (RN-14) y degradación (RNF-14) | Ningún gasto nace sin el envío de la persona; con el servicio nulo y el correo caído, ninguna operación de negocio falla |
| Exportación abierta (§ 5.5.4) | Los tres archivos cuadran al centavo contra la base |
| Accesibilidad (RNF-11) | Cero infracciones A/AA |

### Ensayo del recorrido sobre el entorno desplegado (SC-014)

El 2026-09-10 se recorrió el guion de la iteración 1 sobre el entorno desplegado, desde el navegador.
Encontró tres cosas que ninguna prueba automática podía ver: al entorno le faltaban el secreto de
sesión y el almacén de objetos (se configuraron ese día); la bitácora no tenía pantalla, de modo que
el guion suponía una vista inexistente; y sin servicio de correo la persona invitada no puede fijar
su contraseña, coherente con RNF-14 pero un límite para la demostración.

## 13.4 Datos de demostración

`npm run semilla` carga datos **ficticios** y determinísticos —**no se usan datos reales de Grupo
Delta**, conforme a § 5.3.2—:

- Dos consorcios contrastantes: C-A Mitre 456, de **12 unidades** (12.50000000/7.50000000/5.00000000 =
  100.00000000), y C-B San Martín 7890, de **96 unidades** (95×1.04166667 + 1×1.04166635 =
  100.00000000).
- Reclamos RC-01 a RC-05 en todos los estados, dos espacios comunes por consorcio, el reglamento como
  documento del consorcio de 12 y un usuario por rol: administrador, consejo, consorcistas al día y
  morosos.
- Encima, dos edificios más con proveedores, seis meses de gastos liquidados con sus pagos, reclamos,
  reservas y novedades, cargados con los casos de uso reales.

`npm run semilla:volumen` agrega el volumen anual de 10.800 gastos. La semilla es código, así que su
huella es la del control de versiones; los archivos de `datos-cliente/juego-ficticio-13-4/` son su
especificación legible.

## 13.5 Acceso al prototipo

| Dato | Valor |
|---|---|
| Dirección del sistema | <https://flay-bamba-team.vercel.app> — sigue al último despliegue verde de `main`; `/api/salud` dice qué versión y qué migración sirve |
| Usuario de plataforma | `admin@flay.test`, creado por `npm run semilla:arranque` con la clave en variable de entorno. **La clave no se versiona** y se rota en el primer ingreso (FR-005). Alcanza los dos consorcios |
| Usuario administrador | `admin1@flay.demo` (Grupo Delta, administra C-A y C-B) y `operador1@flay.demo` (administrador sólo de C-B) |
| Usuario consejo | `consejo1@flay.demo` (consejo y consorcista de C-A) |
| Usuarios consorcistas | `vecino1a@flay.demo` (1A, al día), `moroso3b@flay.demo` (3B, en mora), `inquilino1c@flay.demo` (1C, inquilino), `vecinob010@flay.demo` (C-B) |
| Clave de los usuarios ficticios | La de `DEMO_CLAVE` en el entorno de demostración, una sola para los siete; sin esa variable nacen `invitado` y no entran. **No se versiona** |
| Usuario operador | No existe como rol: los roles son administrador, consejo y consorcista (RF-03). `operador1@flay.demo` es un administrador acotado a un consorcio |
| Repositorio de código | <https://github.com/Marchee72/flay-proyecto-final> |
| Versión entregada | `v0.4.0` — etiqueta de cierre de la iteración 3 sobre `main` (§ 8.3.5) |

## 13.6 Guion de demostración

Con la semilla de § 13.4 y los usuarios de § 13.5:

1. **Carga asistida** — como `admin1`, Gastos → «Cargar comprobante con asistencia» con un
   comprobante de total manuscrito: en menos de un minuto aparece el formulario precargado
   (`62500.00`) junto al comprobante, y el gasto existe recién al registrarlo.
2. **Liquidación** — Períodos → cerrar y emitir: total, cuadratura y 12 documentos en diferido. Pagar
   las unidades al día y dejar 3B, 1C y 2C en mora.
3. **El consorcista** — como `vecino1a`, desde el teléfono: su expensa con detalle y descarga, los
   gastos con sus comprobantes, y la expensa de otra unidad: «No encontramos lo que buscabas».
4. **Reclamo** — «El ascensor quedó parado con una persona atrapada»: la sugerencia propone rubro,
   urgencia crítica y proveedor; la gestión hasta el cierre queda en el historial y avisa al vecino.
5. **Consulta documental** — «¿Cuántas personas entran en el salón de usos múltiples?» responde
   «cuarenta» citando el reglamento; «¿Cuánto cuesta el estacionamiento para visitas?» responde «No lo
   encontramos en la documentación cargada».
6. **Indicadores** — morosidad contra el 12 %, gasto por rubro con desvíos, proveedores, reclamos
   contra 72 h y carga administrativa contra 38 h.
7. **Asamblea y pago en línea** — convocar, acreditar, votar con doble mayoría desde dos teléfonos,
   y pagar la última expensa en el entorno de prueba de la pasarela.
8. **Degradación** — sin la clave del proveedor de IA, la carga asistida deja el formulario vacío, el
   reclamo nace sin sugerencia y la consulta lleva a los documentos; todo lo demás sigue igual
   (RNF-14, § 12.8.1).

## 13.7 Limitaciones conocidas

**Diferidas en § 9.11 que siguen diferidas** (13 de 23, con el paliativo allí enumerado): certificado
de deuda; ocupación de espacios como indicador; aviso de vencimiento próximo; anulación de un pago
suelto (se anula la liquidación entera); alta y modificación de rubro (el catálogo se siembra); baja
de usuario (se cierra la habilitación); baja de proveedor; modificación o baja de novedad (se puede
descartar del inicio); consulta de proveedor con histórico; pantalla de la bitácora; listado de
rubros; y descarga del comprobante como transacción aparte. Las otras diez se reincorporaron
(§ 9.14).

**Defectos abiertos y diferencias con lo diseñado:**

- D-01 (media, § 15.4): la dirección de descarga de un archivo no vence; solo se obtiene con sesión y
  habilitación, pero después se puede reutilizar. El enlace firmado de vencimiento corto (§ 18) queda
  para producción con un almacén privado.
- D-02 (media): el comprobante no guarda huella y el duplicado no se detecta (sí en los documentos).
- Los depósitos se registran sin conciliación bancaria, que nunca estuvo en el alcance.
- HEIC y TIFF se ofrecen solo para descarga, y un PDF escaneado sin texto no se indexa (queda en
  error con el motivo legible).
- No hay rol «operador»: lo cumple un administrador acotado a un consorcio.
- La cola se drena con la navegación y con una tarea diaria, sin proceso aparte: alcanza para la
  demostración.
- La restauración de respaldo (PN-05) y la revisión de mensajes por una persona ajena (PN-06) quedan
  como puerta de producción (§ 18).
