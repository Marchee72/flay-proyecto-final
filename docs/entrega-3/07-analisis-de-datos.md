# 7. Análisis de datos

> **Requisito de la cátedra (3° Entrega, punto 7):** *"Análisis de datos."*

## 7.1 Alcance y punto de partida

El modelo reemplaza al de una revisión anterior del proyecto, de siete entidades, que tenía tres
deficiencias: confundía persona con rol (ahora se separan `Persona` y `Ocupacion`, un vínculo con
vigencia temporal); la unidad no tenía coeficiente, así que el prorrateo no era representable (ahora
`Unidad` lo tiene, con historia en `CoeficienteHistorico`); y el gasto no tenía rubro ni proveedor,
lo que impedía todo indicador (ahora `RubroGasto` y `Proveedor` son obligatorios). Se usa
**unidad funcional**, el término del Código Civil y Comercial, que comprende también cocheras, locales
y bauleras. El modelado sigue a Elmasri y Navathe (2016).

## 7.2 Reglas de negocio que gobiernan los datos

Cada regla se implementa como restricción de base de datos cuando es posible y como validación de
aplicación cuando no. Cómo se implementa cada una consta en las entidades del Anexo A.

| Código | Regla |
|---|---|
| RN-01 | La suma de los coeficientes de las unidades de un consorcio debe ser exactamente 100,000000 % |
| RN-02 | Un coeficiente solo puede modificarse hacia el futuro. Las liquidaciones ya emitidas conservan el coeficiente vigente al momento de emitirse |
| RN-03 | Un gasto pertenece a un único consorcio y a un único período, y no puede modificarse una vez que el período fue liquidado |
| RN-04 | Todo gasto debe estar clasificado como ordinario o extraordinario |
| RN-05 | Las expensas ordinarias son a cargo del ocupante; las extraordinarias, del propietario, conforme a la Ley 27.551 |
| RN-06 | Un período solo puede liquidarse una vez. Corregir exige anular la última liquidación vigente —el período vuelve a abrirse— y emitir una nueva, dejando ambas registradas |
| RN-07 | La suma de los importes de `DetalleLiquidacion` debe igualar el total de `Liquidacion`, con tolerancia cero |
| RN-08 | Un pago se imputa en orden de antigüedad sobre el saldo propio de cada liquidación (total menos deuda anterior arrastrada), cubriendo primero intereses de mora y luego capital, de modo que abonar la última expensa cancela los períodos pendientes sin doble cómputo ni capitalización de intereses |
| RN-09 | Una unidad no puede tener dos ocupaciones vigentes del mismo tipo en la misma fecha |
| RN-10 | Una reserva no puede superponerse con otra confirmada del mismo espacio común |
| RN-11 | Un reclamo siempre tiene un estado y, salvo en el estado inicial, un responsable asignado |
| RN-12 | Un usuario solo accede a datos de los consorcios sobre los que tiene una habilitación vigente |
| RN-13 | La nómina nominada de deudores solo es visible para el administrador y el consejo de propietarios |
| RN-14 | Ninguna salida de un servicio automático impacta en un dato económico sin confirmación humana |
| RN-15 | Toda operación que modifica un dato económico queda registrada en la bitácora de auditoría |
| RN-16 | En una asamblea se vota por unidad, y cada punto se decide por doble cómputo: por cantidad de unidades y por coeficientes (CCyC art. 2060). La base son los presentes con voto o la totalidad de las unidades, según lo que fije el consorcio |
| RN-17 | Una unidad tiene un solo voto por punto, que se emite y se cambia solo mientras el punto está en votación; cerrado el punto no se modifica, y nunca se borra |
| RN-18 | Desde la convocatoria, el orden del día y los datos de la asamblea no cambian: tratar un tema que no estaba es nulo (CCyC art. 2059) |
| RN-19 | La unidad que adeuda más expensas que el umbral del consorcio no vota, pero cuenta para el quórum |
| RN-20 | Un poder vale para una sola asamblea, lo otorga el propietario vigente y un apoderado no representa más unidades que el tope del consorcio |
| RN-21 | Con la regla de la totalidad, lo que aprueba solo la mayoría de los presentes queda provisorio quince días: se notifica a los ausentes, y la decisión cae si sus oposiciones impiden la mayoría sobre el total (CCyC art. 2060) |
| RN-22 | Un consorcio, un espacio común o un documento con historia no se borra: se archiva, deja de mostrarse y se consulta en la sección de eliminados, desde donde se restaura. Solo se borra definitivamente lo que nunca tuvo movimiento: un espacio sin reservas, o un consorcio sin períodos, gastos, liquidaciones, pagos, reclamos, reservas, asambleas, documentos ni novedades. Un documento siempre se archiva, y su archivo se conserva. Un consorcio archivado queda en solo lectura para todos; no se archiva con pagos en línea sin confirmar, con una asamblea convocada o en curso ni con un acta esperando firmas, y al archivarlo se cancelan sus reservas futuras (CCyC arts. 328 y 2067) |
| RN-23 | El inquilino accede a las liquidaciones de su unidad desde el mes de su ingreso; el propietario, a toda la historia |
| RN-24 | El acceso de un consorcista sigue a sus ocupaciones: se cierra el día en que termina la última |
| RN-25 | Un consorcio puede fijar hasta tres vencimientos con recargo. El primero es el base y no lleva recargo; el último es el vencimiento firme. Cada vencimiento tiene un día del mes mayor que el anterior y un recargo porcentual creciente, y la mora mensual debe superar al recargo más alto. Al emitir, la liquidación congela sus vencimientos. El recargo se deriva de la fecha y no se guarda en el total de la unidad |
| RN-26 | Pasado el vencimiento firme no se acepta ningún pago, en línea ni manual, hasta emitir la liquidación siguiente. Esa liquidación arrastra el saldo base y le suma, una sola vez, el recargo más alto del escalonado y, una vez por liquidación impaga, la mora. El recargo cobrado se registra como cargo propio al imputar, no como saldo a favor |

## 7.3 Modelo conceptual

### 7.3.1 Diagrama entidad-relación

```mermaid
erDiagram
    CONSORCIO ||--o{ UNIDAD : "se compone de"
    CONSORCIO ||--o{ PERIODO : "liquida por"
    CONSORCIO ||--o{ ESPACIO_COMUN : "dispone de"
    CONSORCIO ||--o{ NOVEDAD : "publica"
    NOVEDAD ||--o{ NOVEDAD_DESCARTADA : "es descartada en"
    UNIDAD |o--o{ NOVEDAD : "es destinataria de"
    CONSORCIO ||--o{ DOCUMENTO_CONSORCIO : "conserva"
    CONSORCIO ||--o{ HABILITACION : "otorga"
    CONSORCIO ||--o{ RECLAMO : "recibe"

    UNIDAD ||--o{ COEFICIENTE_HISTORICO : "tiene vigente"
    UNIDAD ||--o{ OCUPACION : "es ocupada por"
    UNIDAD ||--o{ DETALLE_LIQUIDACION : "es liquidada en"
    UNIDAD ||--o{ PAGO : "registra"
    UNIDAD ||--o{ RECLAMO : "origina"
    UNIDAD ||--o{ RESERVA : "solicita"

    PERSONA ||--o{ OCUPACION : "ocupa como"
    PERSONA ||--o{ USUARIO : "accede mediante"
    USUARIO ||--o{ HABILITACION : "recibe"
    USUARIO ||--o{ NOTIFICACION : "recibe"
    USUARIO ||--o{ AUDITORIA : "genera"

    PERIODO ||--o{ GASTO : "acumula"
    PERIODO ||--|| LIQUIDACION : "produce"
    LIQUIDACION ||--o{ DETALLE_LIQUIDACION : "se desagrega en"

    RUBRO_GASTO ||--o{ GASTO : "clasifica"
    PROVEEDOR ||--o{ GASTO : "factura"
    PROVEEDOR ||--o{ RECLAMO : "atiende"
    GASTO ||--o{ COMPROBANTE : "se respalda con"
    COMPROBANTE ||--o| EXTRACCION_COMPROBANTE : "fue procesado por"

    PAGO ||--o{ PAGO_IMPUTACION : "se imputa mediante"
    DETALLE_LIQUIDACION ||--o{ PAGO_IMPUTACION : "recibe imputacion de"

    RECLAMO ||--o{ RECLAMO_HISTORIAL : "evoluciona en"
    RECLAMO ||--o| SUGERENCIA_RECLAMO : "fue clasificado por"
    RUBRO_GASTO ||--o{ RECLAMO : "categoriza"

    ESPACIO_COMUN ||--o{ RESERVA : "se reserva en"
    DOCUMENTO_CONSORCIO ||--o{ FRAGMENTO_DOCUMENTO : "se indexa en"
    DOCUMENTO_CONSORCIO ||--o{ CONSULTA_DOCUMENTAL : "responde"

    CONSORCIO ||--o{ ASAMBLEA : "convoca"
    ASAMBLEA ||--o{ PUNTO_ASAMBLEA : "trata"
    PUNTO_ASAMBLEA ||--o{ OPCION_PUNTO : "ofrece"
    ASAMBLEA ||--o{ UNIDAD_EN_ASAMBLEA : "congela el padron en"
    UNIDAD ||--o{ UNIDAD_EN_ASAMBLEA : "asiste como"
    ASAMBLEA ||--o{ PODER : "admite"
    UNIDAD ||--o{ PODER : "es representada por"
    PUNTO_ASAMBLEA ||--o{ VOTO_ASAMBLEA : "recibe"
    UNIDAD ||--o{ VOTO_ASAMBLEA : "emite"
    PUNTO_ASAMBLEA ||--o{ OPOSICION_DECISION : "admite"
    ASAMBLEA ||--o| ACTA_ASAMBLEA : "se documenta en"
    ACTA_ASAMBLEA ||--o{ FIRMANTE_ACTA : "es firmada por"
    ACTA_ASAMBLEA |o--o| DOCUMENTO_CONSORCIO : "se publica como"
```

*Ilustración 8 — Diagrama entidad-relación.*

### 7.3.2 Agrupación por subsistema

| Subsistema | Entidades | Requerimientos que soporta |
|---|---|---|
| Estructura del consorcio | `Consorcio`, `Unidad`, `CoeficienteHistorico`, `EspacioComun` | RF-01, RF-02, RF-15 |
| Personas y accesos | `Persona`, `Usuario`, `Ocupacion`, `Habilitacion` | RF-03 |
| Gastos | `RubroGasto`, `Proveedor`, `Gasto`, `Comprobante` | RF-04, RF-05, RF-10, RF-17 |
| Liquidación | `Periodo`, `Liquidacion`, `DetalleLiquidacion` | RF-07, RF-08 |
| Cobranzas y pagos en línea | `Pago`, `PagoImputacion`, `IntentoDePago`, `CredencialPagoAdministradora` | RF-09, RF-28 |
| Reclamos | `Reclamo`, `ReclamoHistorial` | RF-11, RF-13 |
| Reservas | `Reserva` | RF-16 |
| Comunicación | `Novedad`, `DocumentoConsorcio`, `Notificacion` | RF-14, RF-18, RF-19 |
| Asistencia automática | `ExtraccionComprobante`, `SugerenciaReclamo`, `FragmentoDocumento`, `ConsultaDocumental` | RF-06, RF-12, RF-20 |
| Asambleas | `Asamblea`, `PuntoAsamblea`, `OpcionPunto`, `Poder`, `UnidadEnAsamblea`, `VotoAsamblea`, `OposicionDecision`, `ActaAsamblea`, `FirmanteActa` | RF-29 a RF-33 |
| Auditoría | `Auditoria` | RF-26 |

## 7.4 Diccionario de datos

Las entidades de § 7.3.2 se detallan atributo por atributo en el **Anexo A, § A.7.4**. Convenciones
comunes: identificadores universalmente únicos y no secuenciales, para no exponer volumen en las
direcciones web; marcas temporales de alta y modificación con zona horaria en todas las entidades;
importes en decimal de precisión fija y coeficientes con ocho decimales.

## 7.5 Volumetría y proyección de crecimiento

Base: 11 consorcios, 418 unidades, 900 gastos y 70 reclamos mensuales.

| Entidad | Registros al inicio | Crecimiento anual | A 5 años |
|---|---:|---:|---:|
| Consorcio | 11 | +3 | 26 |
| Unidad | 418 | +110 | 968 |
| Persona | 520 | +150 | 1.270 |
| Usuario | 300 | +120 | 900 |
| Gasto | 10.800 | +10.800 | 65.000 |
| Comprobante | 10.800 | +10.800 | 65.000 |
| Liquidacion | 132 | +132 | 790 |
| **DetalleLiquidacion** | **5.016** | **+5.016** | **35.000** |
| Pago | 4.500 | +4.500 | 27.000 |
| PagoImputacion | 5.400 | +5.400 | 32.000 |
| Reclamo | 840 | +840 | 5.000 |
| ReclamoHistorial | 3.360 | +3.360 | 20.000 |
| Reserva | 600 | +600 | 3.600 |
| FragmentoDocumento | 2.200 | +900 | 6.700 |
| Auditoria | 45.000 | +45.000 | 270.000 |

| Concepto | Volumen |
|---|---|
| Registros totales a 5 años | Menos de 600.000 |
| Tamaño estimado de la base relacional a 5 años | Inferior a 2 GB |
| Almacenamiento de comprobantes, 250 KB promedio | Alrededor de 16 GB a 5 años |
| Documentos del consorcio | Menos de 1 GB |

`DetalleLiquidacion` es la tabla consultada de mayor crecimiento y sostiene los indicadores de
morosidad. El volumen queda holgadamente dentro de las capas gratuitas del punto 4, lo que confirma
§ 5.2.

## 7.6 Índices previstos

Además de las claves, se prevén índices por consorcio en las tablas aisladas; por período y rubro, y
por proveedor y fecha, en `Gasto` (liquidación, RF-23 y RF-24); por unidad y liquidación en
`DetalleLiquidacion` y por detalle en `PagoImputacion` (estado de cuenta y saldo); por consorcio,
estado y fecha en `Reclamo` (OBJ-4.4); de exclusión sobre el rango horario en `Reserva` (RN-10);
vectorial en `FragmentoDocumento` (RF-20); por entidad y fecha en `Auditoria`; y por huella en
`Comprobante`, para detectar duplicados.

## 7.7 Vistas de apoyo a los indicadores

Los indicadores del punto 12 se calculan sobre vistas que encapsulan la agregación:

| Vista | Contenido | Indicador que soporta |
|---|---|---|
| `v_saldo_unidad` | Saldo pendiente por unidad: total liquidado menos total imputado | RF-22 |
| `v_morosidad_consorcio` | Deuda vencida y su porcentaje sobre la masa liquidada, por consorcio y por mes | RF-22 |
| `v_gasto_rubro_periodo` | Importe por rubro y período, con promedio móvil de los doce períodos anteriores | RF-23 |
| `v_desempeno_proveedor` | Costo acumulado, cantidad de contrataciones y tiempo medio de resolución por proveedor | RF-24 |
| `v_resolucion_reclamos` | Tiempo entre apertura y resolución, agrupado por rubro y urgencia | RF-25 |
| `v_precision_asistencia` | Porcentaje de extracciones confirmadas sin corrección y de sugerencias aceptadas | Punto 15 |

La última no responde a un requerimiento del cliente: mide la precisión de las funciones asistidas
y permite decidir con datos si conviene sostenerlas.

## 7.8 Consideraciones sobre datos personales

Conforme a § 5.3.2:

| Categoría | Atributos | Tratamiento |
|---|---|---|
| Identificatorios | Nombre, apellido, documento | Acceso restringido a administrador y operador |
| De contacto | Correo, teléfono | Rectificables por el propio titular |
| Económicos sensibles | Saldo, mora, historial de pagos | **Acceso restringido conforme a RN-13.** El consorcista ve exclusivamente su propia unidad; el conjunto ve solo el dato agregado sin identificación |
| De autenticación | Contraseña derivada | Nunca legible ni recuperable; solo restablecible |
| De navegación | Bitácora de auditoría, dirección IP | Retención de 24 meses, luego se anonimiza la dirección IP |

**Los datos personales de los consorcistas no se envían a servicios externos.** Se procesa afuera la
imagen del comprobante, el texto del reclamo, la documentación reglamentaria, los agregados de
asambleas (sin personas ni votos individuales) y las consultas del asistente (RF-27), limitadas a
unidades, estados, fechas e importes; nunca nombres de personas físicas, correos, teléfonos,
documentos ni nóminas de usuarios.
