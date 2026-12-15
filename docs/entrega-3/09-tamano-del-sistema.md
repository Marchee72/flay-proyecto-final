# 9. Cálculo del tamaño del sistema

> **Requisito de la cátedra (3° Entrega, punto 9):** *"Cálculo del tamaño del sistema."*

## 9.1 Método adoptado

Se aplica **Análisis de Puntos de Función** según IFPUG (Albrecht, 1979; International Function Point
Users Group, 2010), en un conteo de **proyecto de desarrollo**. Mide la funcionalidad entregada,
independiente de la tecnología, que es lo único medible antes de tener código; se apoya en el modelo
del punto 7 y los requerimientos del punto 4, y permite recalcular cuando cambia el alcance.

| Componente | Sigla | Descripción | Bajo | Medio | Alto |
|---|---|---|---:|---:|---:|
| Archivo lógico interno | ILF | Grupo lógico de datos mantenido dentro de la aplicación | 7 | 10 | 15 |
| Archivo de interfaz externa | EIF | Grupo lógico de datos referenciado pero mantenido por otra aplicación | 5 | 7 | 10 |
| Entrada externa | EI | Proceso que mantiene un archivo lógico interno | 3 | 4 | 6 |
| Salida externa | EO | Proceso que presenta información **con lógica de derivación** | 4 | 5 | 7 |
| Consulta externa | EQ | Proceso que recupera información **sin lógica de derivación** | 3 | 4 | 6 |

La complejidad surge de cruzar tipos de registro (RET) y datos elementales (DET) para los archivos, y
archivos referenciados (FTR) y DET para las transacciones, según las tablas del método.

## 9.2 Conteo de archivos lógicos internos (ILF)

Catorce archivos lógicos: **119 PF**. El detalle está en el Anexo B, § B.9.2.

## 9.3 Conteo de archivos de interfaz externa (EIF)

**0 PF**: la aplicación no referencia datos mantenidos por otra (Anexo B, § B.9.3).

## 9.4 Conteo de entradas externas (EI)

**201 PF**, el mayor componente: altas, modificaciones y procesos que mantienen archivos lógicos
(Anexo B, § B.9.4).

## 9.5 Conteo de salidas externas (EO)

**103 PF**: liquidaciones, documentos e indicadores con lógica de derivación (Anexo B, § B.9.5).

## 9.6 Conteo de consultas externas (EQ)

**103 PF**: recuperaciones sin derivación (Anexo B, § B.9.6).

## 9.7 Puntos de función sin ajustar

| Componente | Puntos de función |
|---|---:|
| Archivos lógicos internos (ILF) | 119 |
| Archivos de interfaz externa (EIF) | 0 |
| Entradas externas (EI) | 201 |
| Salidas externas (EO) | 103 |
| Consultas externas (EQ) | 103 |
| **Puntos de función sin ajustar (UFP)** | **526** |

Las entradas concentran el 38 % del tamaño, coherente con un sistema administrativo cuyo trabajo
principal es registrar y mantener información.

## 9.8 Factor de ajuste

Catorce características generales, de 0 (sin influencia) a 5 (influencia fuerte):

| # | Característica general | Grado | Fundamento |
|---:|---|:---:|---|
| 1 | Comunicación de datos | 4 | Aplicación web accedida desde múltiples ubicaciones y dispositivos |
| 2 | Procesamiento distribuido | 2 | Servicios externos de correo, almacenamiento y procesamiento automático |
| 3 | Rendimiento | 3 | RNF-06 y RNF-07 fijan tiempos de respuesta explícitos |
| 4 | Configuración fuertemente utilizada | 1 | Volumen reducido, sin restricciones de infraestructura |
| 5 | Tasa de transacciones | 2 | Carga concentrada en el cierre mensual, moderada el resto del mes |
| 6 | Entrada de datos en línea | 5 | La totalidad de las entradas son en línea |
| 7 | Eficiencia del usuario final | 4 | RNF-01, RNF-10 y RNF-11; usuarios no técnicos y heterogéneos |
| 8 | Actualización en línea | 5 | Todos los archivos lógicos se actualizan en línea, con control de concurrencia sobre liquidaciones |
| 9 | Procesamiento complejo | 4 | Prorrateo por coeficiente, intereses por mora, imputación de pagos, detección de desvíos y búsqueda semántica |
| 10 | Reusabilidad | 3 | El sistema se comercializa a múltiples administradoras sin modificaciones |
| 11 | Facilidad de instalación | 2 | Despliegue automatizado; la conversión de datos es el punto de esfuerzo |
| 12 | Facilidad de operación | 4 | Sin personal técnico en el cliente: respaldos, recuperación e inicio deben ser automáticos |
| 13 | Múltiples sitios | 3 | Instancia única multiempresa, con aislamiento por consorcio y por administradora |
| 14 | Facilidad de cambio | 4 | RNF-15 exige que el proveedor de servicios automáticos sea reemplazable; reglas de negocio parametrizables por consorcio |
| | **Total de grados de influencia (TDI)** | **46** | |

```
VAF = 0,65 + (0,01 × TDI) = 0,65 + (0,01 × 46) = 1,11
```

```
AFP = UFP × VAF = 526 × 1,11 = 583,86 ≈ 584 puntos de función ajustados
```

## 9.9 Conversión a esfuerzo

### 9.9.1 Verificación mediante COCOMO y motivo de su descarte

A 40 líneas por punto de función, el tamaño es de unos 23,4 KLOC, y COCOMO básico orgánico (Boehm
et al., 2000) da:

```
E = 2,4 × (23,4)^1,05 ≈ 66 personas-mes ≈ 10.000 horas
```

**Se descarta por falta de calibración:** fue calibrado con proyectos industriales de décadas atrás,
con equipos grandes y sin entornos que resuelven de fábrica enrutamiento, validación, acceso a datos,
autenticación y componentes; aquí sobreestima en un orden de magnitud.

### 9.9.2 Razón de productividad adoptada

El entorno elegido (§ 5.5) provee enrutamiento, formularios, validación, acceso a datos generado
desde el esquema y componentes de interfaz, con lenguaje y tipos compartidos entre cliente y
servidor; y alrededor del 55 % de las entradas y consultas son mantenimiento estándar. En contra
pesan la poca experiencia en búsqueda semántica y servicios automáticos (iteración 3) y el desarrollo
guiado por pruebas de la liquidación (iteración 2).

> **Razón adoptada: 1,6 horas por punto de función ajustado.**

Es exigente frente a las referencias de la industria, de 2 a 8 horas por punto de función (Jones,
2007), y se recalibra al cierre de cada iteración con las horas insumidas (§ 8.3.2).

### 9.9.3 Esfuerzo del alcance completo

```
Esfuerzo = 584 PF × 1,6 h/PF = 934 horas
```

## 9.10 Contraste con la capacidad disponible

| Concepto | Valor |
|---|---:|
| Inicio del proyecto | 9 de marzo de 2026 |
| Límite de entrega del prototipo | 18 de diciembre de 2026 |
| Semanas disponibles | 41 |
| Capacidad semanal del equipo, 2 personas por 12 horas | 24 h |
| **Capacidad total** | **984 horas** |
| Esfuerzo del alcance completo | 934 horas |
| **Holgura** | **50 horas, equivalentes al 5 %** |

**Una holgura del 5 % es inaceptable** con dos brechas técnicas (§ 5.2.2), fechas fijas y un equipo
de dos personas que cursa otras materias: cualquier desvío la consume. La práctica sitúa la reserva
entre el 15 % y el 25 %. Es el hallazgo principal del dimensionamiento y obliga a decidir el alcance.

## 9.11 Decisión de alcance

Se difieren funcionalidades que no son requisitos obligatorios de la cátedra (soporte a la decisión y
seguridad), no impiden operar y pueden resolverse transitoriamente a mano o por soporte.

| # | Funcionalidad diferida | Tipo | PF | Cómo se resuelve mientras tanto |
|---:|---|---|---:|---|
| 1 | Certificado de deuda | EO | 5 | Se emite manualmente a partir del estado de cuenta |
| 2 | Exportación completa de los datos del consorcio | EO | 7 | Obligación contractual atendida por soporte, con volcado de la base |
| 3 | Informe de precisión de la asistencia automática | EO | 5 | El dato se registra igualmente; se consulta por base de datos |
| 4 | Ocupación de espacios comunes | EO | 5 | Indicador secundario, no vinculado a un objetivo del punto 3 |
| 5 | Aviso de vencimiento próximo | EO | 5 | Se cubre con el aviso de liquidación publicada |
| 6 | Carga masiva de unidades y coeficientes | EI | 6 | Carga unitaria durante la implementación inicial |
| 7 | Anulación de liquidación con rectificativa | EI | 6 | Procedimiento asistido por soporte, con registro en auditoría |
| 8 | Anulación de pago | EI | 4 | Ídem anterior |
| 9 | Alta de rubro de gasto | EI | 3 | Los rubros se precargan en la implementación |
| 10 | Modificación de rubro de gasto | EI | 3 | Ídem anterior |
| 11 | Baja lógica de consorcio | EI | 3 | Se resuelve por soporte; es una operación excepcional |
| 12 | Baja lógica de unidad | EI | 3 | Ídem anterior |
| 13 | Baja de usuario | EI | 3 | Se cubre con la desactivación de la habilitación |
| 14 | Baja lógica de proveedor | EI | 3 | Ídem anterior |
| 15 | Baja de documento del consorcio | EI | 3 | Ídem anterior |
| 16 | Modificación o baja de novedad | EI | 3 | Se republica una novedad nueva |
| 17 | Marcado de notificación como leída | EI | 3 | Las notificaciones llegan por correo; no hay centro de notificaciones |
| 18 | Modificación de espacio común | EI | 4 | Se resuelve por soporte |
| 19 | Consulta de proveedor con histórico | EQ | 6 | Se cubre parcialmente con el ordenamiento de proveedores, RF-24 |
| 20 | Consulta de la bitácora de auditoría | EQ | 4 | El registro se produce igual; se consulta por base de datos |
| 21 | Listado de rubros | EQ | 3 | Los rubros aparecen en los selectores de carga |
| 22 | Descarga de comprobante como transacción independiente | EQ | 3 | Se descarga desde la consulta del gasto |
| 23 | Listado de notificaciones del usuario | EQ | 3 | Ídem punto 17 |
| | **Total diferido** | | **93** | |

### Tamaño y esfuerzo del alcance comprometido

| Concepto | Valor |
|---|---:|
| Puntos de función sin ajustar, alcance completo | 526 |
| Puntos de función diferidos | (93) |
| **Puntos de función sin ajustar, alcance comprometido** | **433** |
| Factor de ajuste (VAF) | 1,11 |
| **Puntos de función ajustados** | **481** |
| Razón de productividad | 1,6 h/PF |
| **Esfuerzo comprometido** | **770 horas** |

| Verificación | Valor |
|---|---:|
| Capacidad total disponible | 984 h |
| Esfuerzo comprometido | 770 h |
| **Reserva de contingencia** | **214 h, equivalentes al 21,7 %** |

La reserva queda dentro del rango recomendado.

### Verificación de que no se afectan los requisitos obligatorios

| Requisito obligatorio | Estado tras la reducción |
|---|---|
| Herramientas para la toma de decisiones basadas en datos del sistema | **Intacto.** Se conservan los seis indicadores de RF-21 a RF-25 y el panel consolidado. Solo se difiere el indicador de ocupación de espacios comunes, que no responde a ningún objetivo del punto 3 |
| Buenas prácticas de seguridad | **Intacto.** Se conserva el registro completo de auditoría; solo se difiere su pantalla de consulta |
| Objetivos OBJ-1 a OBJ-5 del punto 3 | **Todos conservados.** Ninguna funcionalidad diferida es la única que satisface un objetivo |

## 9.12 Distribución del esfuerzo

Corresponde al **esfuerzo vigente** de 771 horas (§ 9.14): análisis y diseño conservan sus horas y el
resto se reparte en las proporciones del plan inicial. La distribución por rol, con sus valores hora,
es la de § 6.1.1.

### Por etapa del ciclo de vida

| Etapa | Porcentaje | Horas |
|---|---:|---:|
| Análisis y relevamiento | 14 % | 108 |
| Diseño | 16 % | 123 |
| Construcción | 46 % | 355 |
| Pruebas | 15 % | 116 |
| Documentación, capacitación y despliegue | 9 % | 69 |
| **Total** | **100 %** | **771** |

### Por iteración

| Iteración | PF ajustados | Razón | Horas | Semanas a 24 h |
|---|---:|---:|---:|---:|
| Iteración 1 — Núcleo | 138 | 1,6 | 221 | 9,2 |
| Iteración 2 — Liquidación | 149 | 0,7 | 104 | 4,3 |
| Iteración 3 — Servicios y análisis | 477 | 0,7 | 334 | 13,9 |
| Cierre y actividades transversales | 70 | 1,6 | 112 | 4,7 |
| **Total** | **834** | | **771** | **32,1** |

Cada iteración incluye su parte de análisis y diseño (231 horas en total, paquetes 1 y 2 de
§ 10.2); las 428 horas restantes de las tres iteraciones son construcción y pruebas.

## 9.13 Comparación con la estimación preliminar

| Estimación | Método | Horas | Desvío |
|---|---|---:|---:|
| Preliminar, punto 4.5.3 | Analogía y juicio experto | 655 | — |
| Formal, alcance completo | Puntos de función IFPUG | 934 | +42,6 % |
| Formal, alcance comprometido | Puntos de función IFPUG | 770 | +17,6 % |
| Recalibrada al cierre de la iteración 1 | Puntos de función IFPUG, razón recalibrada (punto 9.14) | 771 | +17,7 % |

La estimación preliminar subestimaba el alcance completo en un 42,6 %, sobre todo en las
transacciones de mantenimiento (201 PF que una a una parecen triviales), las salidas con derivación
y las funciones asistidas: es la razón por la que la consigna pide calcular el tamaño antes del
cronograma. La fila recalibrada queda apenas arriba de la comprometida aunque el alcance creció un
73 %, porque la razón se corrigió con lo medido (§ 9.14).

## 9.14 Recalibración al cierre de la iteración 1

Como fija § 9.9.2 (y la acción preventiva de RG-02, punto 11), la razón se recalibró al cerrar la
iteración 1, y eso permitió ampliar el alcance.

### Dato medido

| Concepto | Valor |
|---|---:|
| Puntos de función ajustados de la iteración 1 | 138 |
| Esfuerzo planificado | 221 h |
| Tiempo de reloj medido | 18,4 h |
| Razón resultante | 0,13 h/PF |

No hubo parte de horas: se midió tiempo de reloj, el lapso diario entre el primer y el último
registro del repositorio, que incluye pausas y tiende a sobrestimar las horas persona (§ 14.5).

### Por qué no se adopta la razón medida

Sería calibrar con una sola iteración, con otra unidad de medida y con la iteración de más
mantenimiento estándar, justo lo que el entorno resuelve de fábrica; lo que resta tiene más lógica
propia (liquidación con pruebas primero, servicios automáticos, pasarela de pagos). Se adopta una
razón más de cinco veces la medida:

> **Razón recalibrada (R): 0,7 horas por punto de función ajustado**, para las iteraciones 2 y 3.

Se eligió para que la reserva quede al nivel del plan inicial (21,7 %); con 0,8 h/PF caería al
15,2 %, el piso del rango de § 9.10. La iteración 1 y las actividades transversales conservan
1,6 h/PF.

### Alcance que se incorpora

La capacidad liberada se aplica a funcionalidades diferidas en § 9.11 y a pedidos del cliente durante
la iteración 1 (RF-27 a RF-33 y la ampliación de RF-02, RF-03, RF-08, RF-09 y RF-15), contadas una
sola vez: **43 PF reincorporados y 275 nuevos, 318 PF sin ajustar** (detalle en el Anexo B,
§ B.9.14). No contradice la acción de RG-05 (punto 11): lo nuevo se dimensiona y entra con capacidad
liberada, sin tocar la reserva.

### Factor de ajuste

Se mantiene en **1,11**: los servicios externos nuevos (pasarela, canal en tiempo real) ya estaban
dentro del grado 2 de procesamiento distribuido. Con grado 3, el VAF sería 1,12 y el tamaño crecería
menos del 1 %.

### Esfuerzo vigente

```
UFP vigente = 433 + 318 = 751
AFP vigente = 751 × 1,11 = 833,61 ≈ 834 puntos de función ajustados
            = 481 del alcance inicial + 353 incorporados

Esfuerzo vigente = iteración 1 + transversales + (iteraciones 2 y 3) × R
                 = 138 × 1,6 + 70 × 1,6 + (149 + 477) × 0,7
                 = 221 + 112 + 438
                 = 771 horas
```

La iteración 2 suma vencimientos escalonados y anulación de liquidación (25 PF sin ajustar, 28
ajustados); la 3, todo lo demás (293 y 325), incluida la importación del padrón, que se incorporó
después de cerrar la 1.

| Verificación | Valor |
|---|---:|
| Capacidad total disponible | 984 h |
| Esfuerzo vigente | 771 h |
| **Reserva de contingencia** | **213 h, equivalentes al 21,6 %** |

### Funcionalidades que siguen diferidas

| # en 9.11 | Funcionalidad | Tipo | PF |
|---:|---|---|---:|
| 1 | Certificado de deuda | EO | 5 |
| 4 | Ocupación de espacios comunes | EO | 5 |
| 5 | Aviso de vencimiento próximo | EO | 5 |
| 8 | Anulación de pago | EI | 4 |
| 9 | Alta de rubro de gasto | EI | 3 |
| 10 | Modificación de rubro de gasto | EI | 3 |
| 13 | Baja de usuario | EI | 3 |
| 14 | Baja lógica de proveedor | EI | 3 |
| 16 | Modificación o baja de novedad | EI | 3 |
| 19 | Consulta de proveedor con histórico | EQ | 6 |
| 20 | Consulta de la bitácora de auditoría | EQ | 4 |
| 21 | Listado de rubros | EQ | 3 |
| 22 | Descarga de comprobante como transacción independiente | EQ | 3 |
| | **Total que sigue diferido** | | **50** |

Mientras tanto se resuelven como indica la tabla de § 9.11.
