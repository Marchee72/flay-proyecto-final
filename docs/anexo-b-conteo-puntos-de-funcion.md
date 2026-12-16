# Anexo B — Conteo de puntos de función

Detalle del conteo IFPUG que se resume en el punto 9. Cada título repite el número de la sección de origen.

## B.9.2 Conteo de archivos lógicos internos (ILF)

| # | Archivo lógico | Entidades que agrupa | RET | DET | Complejidad | PF |
|---:|---|---|---:|---:|---|---:|
| 1 | Estructura del consorcio | Consorcio, Unidad, CoeficienteHistorico | 3 | 28 | Media | 10 |
| 2 | Personas y accesos | Persona, Usuario, Ocupacion, Habilitacion | 4 | 35 | Media | 10 |
| 3 | Gastos | Gasto, Comprobante | 2 | 24 | Media | 10 |
| 4 | Rubros de gasto | RubroGasto | 1 | 5 | Baja | 7 |
| 5 | Proveedores | Proveedor | 1 | 9 | Baja | 7 |
| 6 | Liquidaciones | Periodo, Liquidacion, DetalleLiquidacion | 3 | 32 | Media | 10 |
| 7 | Cobranzas | Pago, PagoImputacion | 2 | 12 | Baja | 7 |
| 8 | Reclamos | Reclamo, ReclamoHistorial | 2 | 24 | Media | 10 |
| 9 | Espacios y reservas | EspacioComun, Reserva | 2 | 22 | Media | 10 |
| 10 | Novedades | Novedad | 1 | 8 | Baja | 7 |
| 11 | Documentación del consorcio | DocumentoConsorcio, FragmentoDocumento | 2 | 15 | Baja | 7 |
| 12 | Notificaciones | Notificacion | 1 | 11 | Baja | 7 |
| 13 | Auditoría | Auditoria | 1 | 10 | Baja | 7 |
| 14 | Asistencia automática | ExtraccionComprobante, SugerenciaReclamo, ConsultaDocumental | 3 | 30 | Media | 10 |
| | | | | | **Subtotal ILF** | **119** |


## B.9.3 Conteo de archivos de interfaz externa (EIF)

**Subtotal EIF: 0 puntos de función.**

El sistema no lee ningún grupo lógico de datos mantenido por otra aplicación. Los servicios externos
que consume (correo transaccional, almacenamiento de objetos y servicios de procesamiento
automático) son servicios de proceso, no archivos de datos: no se recupera de ellos información
persistente que otra aplicación mantenga. Contabilizarlos como EIF sería un error de aplicación del
método.


## B.9.4 Conteo de entradas externas (EI)

| # | Entrada externa | FTR | DET | Compl. | PF |
|---:|---|---:|---:|---|---:|
| 1 | Alta de consorcio | 2 | 12 | Media | 4 |
| 2 | Modificación de consorcio | 2 | 12 | Media | 4 |
| 3 | Baja lógica de consorcio | 1 | 3 | Baja | 3 |
| 4 | Alta de unidad funcional | 2 | 9 | Media | 4 |
| 5 | Modificación de unidad funcional | 2 | 9 | Media | 4 |
| 6 | Baja lógica de unidad | 1 | 3 | Baja | 3 |
| 7 | Carga masiva de unidades y coeficientes | 3 | 10 | Alta | 6 |
| 8 | Alta o modificación de coeficiente con validación del 100 % | 2 | 6 | Media | 4 |
| 9 | Alta de persona | 1 | 8 | Baja | 3 |
| 10 | Modificación de persona | 1 | 8 | Baja | 3 |
| 11 | Alta de ocupación con verificación de solapamiento | 3 | 8 | Alta | 6 |
| 12 | Baja de ocupación | 2 | 4 | Media | 4 |
| 13 | Alta de usuario e invitación por correo | 3 | 9 | Alta | 6 |
| 14 | Alta o modificación de habilitación por consorcio | 2 | 6 | Media | 4 |
| 15 | Baja de usuario | 1 | 3 | Baja | 3 |
| 16 | Inicio de sesión con control de intentos | 1 | 4 | Baja | 3 |
| 17 | Cambio de contraseña | 1 | 4 | Baja | 3 |
| 18 | Restablecimiento de contraseña por correo | 2 | 5 | Media | 4 |
| 19 | Alta de rubro de gasto | 1 | 5 | Baja | 3 |
| 20 | Modificación de rubro de gasto | 1 | 5 | Baja | 3 |
| 21 | Alta de proveedor | 1 | 9 | Baja | 3 |
| 22 | Modificación de proveedor | 1 | 9 | Baja | 3 |
| 23 | Baja lógica de proveedor | 1 | 3 | Baja | 3 |
| 24 | Alta de gasto | 4 | 14 | Alta | 6 |
| 25 | Modificación de gasto con control de período liquidado | 4 | 14 | Alta | 6 |
| 26 | Baja de gasto | 2 | 5 | Media | 4 |
| 27 | Subida de comprobante con validación y huella | 2 | 8 | Media | 4 |
| 28 | Confirmación o corrección de la extracción asistida | 4 | 14 | Alta | 6 |
| 29 | Apertura de período | 1 | 5 | Baja | 3 |
| 30 | Cierre de período | 2 | 5 | Media | 4 |
| 31 | Ejecución de la liquidación de expensas | 5 | 20 | Alta | 6 |
| 32 | Anulación de liquidación con emisión de rectificativa | 3 | 8 | Alta | 6 |
| 33 | Registro de pago con imputación automática | 3 | 12 | Alta | 6 |
| 34 | Anulación de pago | 2 | 5 | Media | 4 |
| 35 | Alta de reclamo | 3 | 11 | Alta | 6 |
| 36 | Cambio de estado de reclamo con registro en historial | 3 | 8 | Alta | 6 |
| 37 | Asignación de responsable y proveedor al reclamo | 2 | 6 | Media | 4 |
| 38 | Cierre de reclamo | 2 | 6 | Media | 4 |
| 39 | Alta de espacio común con sus reglas | 2 | 11 | Media | 4 |
| 40 | Modificación de espacio común | 2 | 11 | Media | 4 |
| 41 | Solicitud de reserva con validación de reglas | 3 | 10 | Alta | 6 |
| 42 | Confirmación o cancelación de reserva | 2 | 6 | Media | 4 |
| 43 | Alta de novedad | 1 | 7 | Baja | 3 |
| 44 | Modificación o baja de novedad | 1 | 7 | Baja | 3 |
| 45 | Carga de documento del consorcio con indexación | 2 | 9 | Media | 4 |
| 46 | Baja de documento del consorcio | 1 | 4 | Baja | 3 |
| 47 | Marcado de notificación como leída | 1 | 3 | Baja | 3 |
| 48 | Registro de consulta documental en lenguaje natural | 3 | 7 | Alta | 6 |
| | | | | **Subtotal EI** | **201** |


## B.9.5 Conteo de salidas externas (EO)

Se clasifican como EO los procesos que aplican lógica de derivación: cálculo, agregación, comparación
contra un valor histórico o generación de un documento.

| # | Salida externa | FTR | DET | Compl. | PF |
|---:|---|---:|---:|---|---:|
| 1 | Documento descargable de liquidación por unidad | 5 | 22 | Alta | 7 |
| 2 | Resumen de liquidación del consorcio con control de cuadratura | 4 | 16 | Alta | 7 |
| 3 | Estado de cuenta de la unidad con saldo e intereses | 3 | 14 | Media | 5 |
| 4 | Certificado de deuda de la unidad | 3 | 12 | Media | 5 |
| 5 | Informe de morosidad por consorcio | 3 | 14 | Media | 5 |
| 6 | Informe nominado de morosidad por unidad | 3 | 12 | Media | 5 |
| 7 | Evolución mensual de la morosidad | 2 | 8 | Media | 5 |
| 8 | Gasto por rubro y período | 3 | 10 | Media | 5 |
| 9 | Detección de desvíos de gasto contra promedio móvil | 3 | 12 | Media | 5 |
| 10 | Ordenamiento de proveedores por costo y recurrencia | 3 | 11 | Media | 5 |
| 11 | Tiempo medio de resolución de reclamos | 2 | 9 | Media | 5 |
| 12 | Ocupación de espacios comunes | 2 | 8 | Media | 5 |
| 13 | Panel de indicadores consolidado | 6 | 20 | Alta | 7 |
| 14 | Aviso por correo de liquidación publicada | 3 | 10 | Media | 5 |
| 15 | Aviso por correo de cambio de estado de reclamo | 3 | 8 | Media | 5 |
| 16 | Aviso por correo de vencimiento próximo | 3 | 8 | Media | 5 |
| 17 | Respuesta a consulta documental con citas | 3 | 10 | Media | 5 |
| 18 | Informe de precisión de la asistencia automática | 3 | 10 | Media | 5 |
| 19 | Exportación completa de los datos del consorcio | 6 | 20 | Alta | 7 |
| | | | | **Subtotal EO** | **103** |


## B.9.6 Conteo de consultas externas (EQ)

| # | Consulta externa | FTR | DET | Compl. | PF |
|---:|---|---:|---:|---|---:|
| 1 | Listado de consorcios | 1 | 8 | Baja | 3 |
| 2 | Consulta de un consorcio | 1 | 10 | Baja | 3 |
| 3 | Listado de unidades del consorcio | 2 | 9 | Media | 4 |
| 4 | Consulta de unidad con sus ocupantes | 3 | 12 | Alta | 6 |
| 5 | Listado de personas y usuarios | 2 | 10 | Media | 4 |
| 6 | Listado de gastos con filtros por período y rubro | 4 | 14 | Alta | 6 |
| 7 | Consulta de gasto con su comprobante | 3 | 12 | Alta | 6 |
| 8 | Descarga de comprobante | 2 | 5 | Baja | 3 |
| 9 | Listado de rubros | 1 | 5 | Baja | 3 |
| 10 | Listado de proveedores | 1 | 9 | Baja | 3 |
| 11 | Consulta de proveedor con histórico de trabajos | 3 | 11 | Alta | 6 |
| 12 | Listado de períodos y su estado | 2 | 7 | Media | 4 |
| 13 | Listado de liquidaciones del consorcio | 2 | 10 | Media | 4 |
| 14 | Descarga de la liquidación de la unidad | 2 | 6 | Media | 4 |
| 15 | Listado de pagos de una unidad | 2 | 9 | Media | 4 |
| 16 | Bandeja de reclamos con filtros | 3 | 13 | Alta | 6 |
| 17 | Consulta de reclamo con su historial | 3 | 12 | Alta | 6 |
| 18 | Agenda de reservas de un espacio común | 3 | 10 | Alta | 6 |
| 19 | Listado de reservas propias | 2 | 8 | Media | 4 |
| 20 | Listado de novedades del consorcio | 2 | 8 | Media | 4 |
| 21 | Listado de documentos del consorcio | 2 | 8 | Media | 4 |
| 22 | Descarga de documento | 2 | 5 | Baja | 3 |
| 23 | Listado de notificaciones del usuario | 1 | 8 | Baja | 3 |
| 24 | Consulta de la bitácora de auditoría | 2 | 11 | Media | 4 |
| | | | | **Subtotal EQ** | **103** |


## B.9.14 Alcance que se incorpora en la recalibración

Detalle de lo que § 9.14 incorpora, contado una sola vez con las tablas y pesos de § 9.1.

**Diferidas que se reincorporan**

| # en 9.11 | Funcionalidad | Tipo | PF |
|---:|---|---|---:|
| 2 | Exportación completa de los datos del consorcio | EO | 7 |
| 3 | Informe de precisión de la asistencia automática | EO | 5 |
| 6 | Carga masiva de unidades y coeficientes (importación del padrón desde planilla, RF-02) | EI | 6 |
| 7 | Anulación de liquidación con rectificativa (solo la última vigente, RN-06) | EI | 6 |
| 11 | Baja lógica de consorcio (archivado, RN-22) | EI | 3 |
| 12 | Baja lógica de unidad | EI | 3 |
| 15 | Baja de documento del consorcio (archivado, RN-22) | EI | 3 |
| 17 | Marcado de notificación como leída | EI | 3 |
| 18 | Modificación de espacio común | EI | 4 |
| 23 | Listado de notificaciones del usuario | EQ | 3 |
| | **Total reincorporado** | | **43** |

**Archivos lógicos internos nuevos**

| # | Archivo lógico | Entidades que agrupa | RET | DET | Complejidad | PF |
|---:|---|---|---:|---:|---|---:|
| 15 | Vencimientos y recargos | TramoVencimiento, VencimientoLiquidacion, InteresLiquidado | 3 | 16 | Baja | 7 |
| 16 | Pagos en línea | IntentoDePago, CredencialPagoAdministradora | 2 | 18 | Baja | 7 |
| 17 | Conversaciones con el asistente | ConversacionAsistente, MensajeAsistente | 2 | 12 | Baja | 7 |
| 18 | Asambleas | Asamblea, PuntoAsamblea, OpcionPunto, UnidadEnAsamblea, VotoAsamblea, OposicionDecision, ObservacionAsamblea | 7 | 45 | Alta | 15 |
| 19 | Poderes | Poder | 1 | 8 | Baja | 7 |
| 20 | Actas | ActaAsamblea, FirmanteActa | 2 | 14 | Baja | 7 |
| 21 | Sugerencias de configuración | SugerenciaConfiguracion | 1 | 10 | Baja | 7 |
| | | | | | **Subtotal ILF** | **57** |

**Archivos de interfaz externa nuevos**

| # | Archivo | RET | DET | Complejidad | PF |
|---:|---|---:|---:|---|---:|
| 1 | Estado de los cobros en la pasarela de pagos externa | 1 | 8 | Baja | 5 |
| | | | | **Subtotal EIF** | **5** |

A diferencia de los servicios del punto 9.3, la pasarela sí mantiene un grupo lógico de datos que el
sistema lee: el estado de cada cobro, que se consulta para conciliar el pago.

**Entradas externas nuevas**

| # | Entrada externa | FTR | DET | Compl. | PF |
|---:|---|---:|---:|---|---:|
| 49 | Configuración de vencimientos escalonados y tasa de mora | 2 | 10 | Media | 4 |
| 50 | Importación en lote de ocupantes con invitación posterior | 3 | 10 | Alta | 6 |
| 51 | Archivado de espacio común | 1 | 4 | Baja | 3 |
| 52 | Restauración de lo archivado | 2 | 4 | Media | 4 |
| 53 | Inicio de pago en línea | 3 | 8 | Alta | 6 |
| 54 | Confirmación del pago por aviso o conciliación con la pasarela | 4 | 10 | Alta | 6 |
| 55 | Configuración de las credenciales de la pasarela | 1 | 5 | Baja | 3 |
| 56 | Configuración de los medios de pago fuera de la pasarela | 1 | 5 | Baja | 3 |
| 57 | Mensaje al asistente conversacional | 4 | 10 | Alta | 6 |
| 58 | Confirmación de la operación propuesta por el asistente | 3 | 8 | Alta | 6 |
| 59 | Aplicación o descarte de una sugerencia de configuración | 3 | 8 | Alta | 6 |
| 60 | Solicitud de análisis de configuración de un documento | 2 | 4 | Media | 4 |
| 61 | Convocatoria de asamblea con orden del día | 3 | 15 | Alta | 6 |
| 62 | Modificación o cancelación de la asamblea antes de convocar | 2 | 10 | Media | 4 |
| 63 | Otorgamiento y revocación de poder | 3 | 6 | Alta | 6 |
| 64 | Apertura de la asamblea con congelado del padrón | 4 | 10 | Alta | 6 |
| 65 | Acreditación de asistencia por unidad | 3 | 5 | Alta | 6 |
| 66 | Emisión o cambio de voto | 3 | 5 | Alta | 6 |
| 67 | Apertura y cierre de la votación de un punto | 3 | 6 | Alta | 6 |
| 68 | Notas de la sala y observaciones de los presentes | 2 | 5 | Media | 4 |
| 69 | Edición del acta | 2 | 8 | Media | 4 |
| 70 | Firma electrónica del acta | 3 | 6 | Alta | 6 |
| 71 | Registro de oposición a una decisión provisoria | 3 | 6 | Alta | 6 |
| 72 | Finalización de la asamblea | 3 | 6 | Alta | 6 |
| | | | | **Subtotal EI** | **123** |

**Salidas externas nuevas**

| # | Salida externa | FTR | DET | Compl. | PF |
|---:|---|---:|---:|---|---:|
| 20 | Monto exigible según la fecha y el vencimiento vigente | 3 | 8 | Media | 5 |
| 21 | Resultado en vivo por doble mayoría | 4 | 12 | Alta | 7 |
| 22 | Verificación del quórum | 3 | 8 | Media | 5 |
| 23 | Convocatoria por correo con evento de calendario | 3 | 10 | Media | 5 |
| 24 | Aviso a los ausentes de las decisiones provisorias | 3 | 8 | Media | 5 |
| 25 | Documento del acta para firma y publicación | 5 | 20 | Alta | 7 |
| 26 | Borrador del acta redactado por el servicio automático | 4 | 12 | Alta | 7 |
| 27 | Respuesta del asistente conversacional | 4 | 12 | Alta | 7 |
| 28 | Recordatorio de firmas pendientes | 2 | 6 | Baja | 4 |
| | | | | **Subtotal EO** | **52** |

**Consultas externas nuevas**

| # | Consulta externa | FTR | DET | Compl. | PF |
|---:|---|---:|---:|---|---:|
| 25 | Consulta de los vencimientos configurados | 1 | 6 | Baja | 3 |
| 26 | Estado de un intento de pago | 2 | 6 | Media | 4 |
| 27 | Historial de conversaciones con el asistente | 2 | 8 | Media | 4 |
| 28 | Sugerencias de configuración por documento | 2 | 10 | Media | 4 |
| 29 | Listado de asambleas | 1 | 8 | Baja | 3 |
| 30 | Consulta de la asamblea con orden del día y padrón | 4 | 15 | Alta | 6 |
| 31 | Listado de poderes | 2 | 8 | Media | 4 |
| 32 | Consulta del acta y sus firmas | 2 | 10 | Media | 4 |
| 33 | Listado de lo archivado | 3 | 8 | Alta | 6 |
| | | | | **Subtotal EQ** | **38** |

**Resumen de lo incorporado**

| Origen | Puntos de función sin ajustar |
|---|---:|
| Diferidas que se reincorporan | 43 |
| Archivos lógicos internos nuevos | 57 |
| Archivos de interfaz externa nuevos | 5 |
| Entradas externas nuevas | 123 |
| Salidas externas nuevas | 52 |
| Consultas externas nuevas | 38 |
| **Total incorporado** | **318** |

