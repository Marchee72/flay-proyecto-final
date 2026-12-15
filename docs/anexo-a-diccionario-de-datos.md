# Anexo A — Diccionario de datos

Detalle de las entidades del modelo conceptual de § 7.3, que se resume en § 7.4. Cada título repite
el número de la sección de origen.

## A.7.4 Diccionario de datos

Convenciones: **PK** clave primaria, **FK** clave foránea, **UQ** único, **NN** obligatorio. Todas las
entidades incluyen `creado_en` y `actualizado_en` de tipo marca temporal con zona horaria, omitidos
del detalle por repetitivos. Los identificadores son universalmente únicos, no secuenciales, para no
exponer el volumen de datos en las direcciones web.

### A.7.4 Consorcio

Un edificio o complejo sometido al régimen de propiedad horizontal.

| Atributo | Tipo | Restricción | Descripción |
|---|---|---|---|
| id | uuid | PK | Identificador |
| nombre | texto(120) | NN | Denominación de uso corriente |
| cuit | texto(13) | UQ, NN | Clave del consorcio como sujeto tributario |
| direccion | texto(200) | NN | Domicilio |
| localidad | texto(80) | NN | Localidad |
| fecha_alta | fecha | NN | Inicio de la administración |
| archivado_en | marca temporal | | Fin de la administración: el consorcio queda archivado y en solo lectura (RN-22); nulo si vigente |
| dia_vencimiento | entero | NN | Día del mes de vencimiento de las expensas, entre 1 y 28 |
| tasa_mora_mensual | decimal(6,4) | NN, def 0 | Tasa mensual de interés por mora fijada en asamblea; cero en los consorcios que no cobran mora (RN-25) |
| instrucciones_pago | texto(1000) | | Cómo pagar por fuera de la pasarela: alias, CBU, horario de la administración |

### A.7.4 Unidad

Unidad funcional: departamento, cochera, local o baulera.

| Atributo | Tipo | Restricción | Descripción |
|---|---|---|---|
| id | uuid | PK | Identificador |
| consorcio_id | uuid | FK, NN | Consorcio al que pertenece |
| designacion | texto(20) | NN | Designación según el reglamento, por ejemplo "4°B" |
| tipo | enumerado | NN | departamento, cochera, local, baulera |
| piso | texto(10) | | Piso |
| superficie_m2 | decimal(8,2) | | Superficie según el reglamento |
| baja_desde | fecha | | Baja lógica: desde cuándo deja de liquidarse; nula mientras está activa |

Restricciones: `UQ (consorcio_id, designacion)`; una unidad dada de baja tiene coeficiente cero, así
la suma del padrón vigente sigue siendo 100 % (RN-01) y su historia económica queda intacta.

### A.7.4 CoeficienteHistorico

Coeficiente de participación de la unidad, con vigencia temporal. Materializa RN-02.

| Atributo | Tipo | Restricción | Descripción |
|---|---|---|---|
| id | uuid | PK | Identificador |
| unidad_id | uuid | FK, NN | Unidad |
| coeficiente | decimal(12,8) | NN | Porcentaje de participación |
| vigente_desde | fecha | NN | Inicio de vigencia |
| vigente_hasta | fecha | | Fin de vigencia; nulo si es el vigente |
| motivo | texto(200) | | Razón del cambio: subdivisión, unificación, corrección |

### A.7.4 Persona

| Atributo | Tipo | Restricción | Descripción |
|---|---|---|---|
| id | uuid | PK | Identificador |
| apellido | texto(80) | NN | Apellido |
| nombre | texto(80) | NN | Nombre |
| tipo_documento | enumerado | NN | DNI, LC, LE, pasaporte, CUIT |
| numero_documento | texto(20) | UQ, NN | Número de documento |
| email | texto(160) | | Correo de contacto |
| telefono | texto(40) | | Teléfono de contacto |

### A.7.4 Ocupacion

Vínculo entre una persona y una unidad, con vigencia. Es la entidad que resuelve la deficiencia
principal del modelo anterior.

| Atributo | Tipo | Restricción | Descripción |
|---|---|---|---|
| id | uuid | PK | Identificador |
| unidad_id | uuid | FK, NN | Unidad |
| persona_id | uuid | FK, NN | Persona |
| tipo | enumerado | NN | propietario, inquilino |
| vigente_desde | fecha | NN | Inicio del vínculo |
| vigente_hasta | fecha | | Fin del vínculo; nulo si vigente |
| recibe_notificaciones | booleano | NN | Si recibe avisos por correo |

Restricción de exclusión que materializa RN-09: no pueden solaparse dos ocupaciones del mismo tipo
sobre la misma unidad.

### A.7.4 Usuario

Credencial de acceso. Se separa de `Persona` porque no toda persona registrada accede al sistema, y
porque los datos de autenticación tienen un ciclo de vida y un régimen de seguridad propios.

| Atributo | Tipo | Restricción | Descripción |
|---|---|---|---|
| id | uuid | PK | Identificador |
| persona_id | uuid | FK, UQ, NN | Persona titular |
| email | texto(160) | UQ, NN | Identificador de acceso |
| hash_password | texto(255) | NN | Contraseña derivada; nunca en texto plano |
| rol_global | enumerado | NN | administrador, operador, consorcista |
| email_verificado | booleano | NN | Verificación del correo |
| ultimo_acceso | marca temporal | | Último ingreso exitoso |
| intentos_fallidos | entero | NN | Contador para la limitación de intentos |
| bloqueado_hasta | marca temporal | | Bloqueo temporal por intentos fallidos |
| activo | booleano | NN | Estado |

### A.7.4 Habilitacion

Autoriza a un usuario sobre un consorcio determinado. Materializa RN-12: el aislamiento entre
consorcios es una entidad del modelo, no una condición dispersa en el código.

| Atributo | Tipo | Restricción | Descripción |
|---|---|---|---|
| id | uuid | PK | Identificador |
| usuario_id | uuid | FK, NN | Usuario |
| consorcio_id | uuid | FK, NN | Consorcio |
| rol | enumerado | NN | administrador, operador, consejo, consorcista |
| vigente_desde | fecha | NN | Inicio |
| vigente_hasta | fecha | | Fin; nulo si vigente |

Restricción: `UQ (usuario_id, consorcio_id, rol)`.

### A.7.4 RubroGasto

| Atributo | Tipo | Restricción | Descripción |
|---|---|---|---|
| id | uuid | PK | Identificador |
| nombre | texto(80) | UQ, NN | Denominación: ascensor, limpieza, energía eléctrica, sueldos, seguros |
| naturaleza | enumerado | NN | ordinario, extraordinario. Materializa RN-04 y RN-05 |
| es_recurrente | booleano | NN | Si se espera en todos los períodos; habilita la detección de faltantes |
| activo | booleano | NN | Estado |

### A.7.4 Proveedor

| Atributo | Tipo | Restricción | Descripción |
|---|---|---|---|
| id | uuid | PK | Identificador |
| razon_social | texto(160) | NN | Razón social |
| cuit | texto(13) | UQ | Clave única de identificación tributaria |
| rubro_principal_id | uuid | FK | Rubro habitual |
| telefono | texto(40) | | Contacto |
| email | texto(160) | | Contacto |
| atiende_urgencias | booleano | NN | Si atiende fuera de horario |
| activo | booleano | NN | Estado |

### A.7.4 Gasto

| Atributo | Tipo | Restricción | Descripción |
|---|---|---|---|
| id | uuid | PK | Identificador |
| periodo_id | uuid | FK, NN | Período al que se imputa |
| rubro_id | uuid | FK, NN | Rubro |
| proveedor_id | uuid | FK | Proveedor; nulo en gastos sin proveedor identificable |
| reclamo_id | uuid | FK | Reclamo que originó el gasto, si corresponde |
| descripcion | texto(300) | NN | Detalle |
| importe | decimal(14,2) | NN | Importe total; debe ser mayor que cero |
| fecha | fecha | NN | Fecha del comprobante |
| naturaleza | enumerado | NN | Hereda del rubro; puede excepcionarse por gasto |
| cuota_actual | entero | | Número de cuota, si el gasto se prorratea en varios períodos |
| cuota_total | entero | | Cantidad de cuotas |
| cargado_por | uuid | FK, NN | Usuario que lo registró |

### A.7.4 Comprobante

| Atributo | Tipo | Restricción | Descripción |
|---|---|---|---|
| id | uuid | PK | Identificador |
| gasto_id | uuid | FK, NN | Gasto que respalda |
| nombre_archivo | texto(255) | NN | Nombre original |
| tipo_mime | texto(80) | NN | Tipo de contenido validado |
| tamano_bytes | entero | NN | Tamaño |
| clave_almacenamiento | texto(400) | NN | Ubicación en el almacenamiento de objetos |
| hash_sha256 | texto(64) | NN | Huella del archivo; detecta alteración y duplicados |
| subido_por | uuid | FK, NN | Usuario que lo subió |

El campo `hash_sha256` cumple dos funciones: permite detectar que un comprobante fue reemplazado
después de liquidado, y evita cargar dos veces la misma factura, que era un error frecuente en el
proceso manual.

### A.7.4 Periodo

| Atributo | Tipo | Restricción | Descripción |
|---|---|---|---|
| id | uuid | PK | Identificador |
| consorcio_id | uuid | FK, NN | Consorcio |
| anio | entero | NN | Año |
| mes | entero | NN | Mes, entre 1 y 12 |
| estado | enumerado | NN | abierto, cerrado, liquidado, anulado |
| fecha_cierre | marca temporal | | Cierre de la carga de gastos |
| fecha_vencimiento | fecha | NN | Vencimiento del pago |

Restricción: `UQ (consorcio_id, anio, mes)`. Materializa RN-03 y RN-06.

### A.7.4 Liquidacion

| Atributo | Tipo | Restricción | Descripción |
|---|---|---|---|
| id | uuid | PK | Identificador |
| periodo_id | uuid | FK, UQ, NN | Período liquidado |
| total_ordinario | decimal(14,2) | NN | Suma de gastos ordinarios |
| total_extraordinario | decimal(14,2) | NN | Suma de gastos extraordinarios |
| total_general | decimal(14,2) | NN | Total del período |
| emitida_en | marca temporal | NN | Momento de emisión |
| emitida_por | uuid | FK, NN | Usuario que la ejecutó |
| estado | enumerado | NN | vigente, anulada |
| anula_a_id | uuid | FK | Liquidación que anula, si corresponde |

### A.7.4 DetalleLiquidacion

| Atributo | Tipo | Restricción | Descripción |
|---|---|---|---|
| id | uuid | PK | Identificador |
| liquidacion_id | uuid | FK, NN | Liquidación |
| unidad_id | uuid | FK, NN | Unidad |
| coeficiente_aplicado | decimal(12,8) | NN | Coeficiente vigente al emitir. Materializa RN-02 |
| importe_ordinario | decimal(14,2) | NN | A cargo del ocupante |
| importe_extraordinario | decimal(14,2) | NN | A cargo del propietario |
| deuda_anterior | decimal(14,2) | NN | Saldo impago de períodos anteriores |
| interes_mora | decimal(14,2) | NN | Interés calculado |
| ajuste_redondeo | decimal(14,2) | NN | Diferencia de redondeo asignada. Materializa RN-07 |
| total_unidad | decimal(14,2) | NN | Total a pagar |
| clave_documento | texto(400) | | Ubicación del documento descargable |

Restricción: `UQ (liquidacion_id, unidad_id)`.

### A.7.4 Vencimientos, recargos y cargos por arrastre

| `TramoVencimiento` | Tipo | Restricción | Descripción |
|---|---|---|---|
| id | uuid | PK | Identificador |
| consorcio_id | uuid | FK, NN | Consorcio (aislado por contexto) |
| orden | entero | NN | Posición del vencimiento, de 1 a 3. Único por consorcio |
| dia_del_mes | entero | NN | Día del mes hasta el que se paga con este recargo |
| recargo_porcentaje | decimal(6,4) | NN, def 0 | Recargo sobre el saldo base. El primer tramo es el base y vale 0 |

| `VencimientoLiquidacion` | Tipo | Restricción | Descripción |
|---|---|---|---|
| id | uuid | PK | Identificador |
| liquidacion_id | uuid | FK, NN | Liquidación que los congela al emitirse. Único con `orden` |
| orden | entero | NN | Posición del vencimiento |
| fecha | fecha | NN | Fecha calendario resuelta al emitir |
| recargo_porcentaje | decimal(6,4) | NN, def 0 | Recargo vigente hasta esa fecha |

| `InteresLiquidado` | Tipo | Restricción | Descripción |
|---|---|---|---|
| id | uuid | PK | Identificador |
| detalle_id | uuid | FK, NN | Detalle de la liquidación que lo carga |
| liquidacion_origen_id | uuid | FK, NN | Liquidación impaga de la que proviene |
| tipo | enumerado | NN, def mora | mora o recargo |
| capital | decimal(14,2) | NN | Capital impago sobre el que se calculó |
| tasa_mensual | decimal(6,4) | NN | Tasa aplicada |
| meses | entero | NN | Meses computados |
| importe | decimal(14,2) | NN | Importe del cargo |

El interés se guarda desglosado, una fila por liquidación impaga: el total solo no permite rehacer qué
estaba impago al emitir, porque apenas llega un pago posterior esa información se pierde. Una
liquidación emitida antes de existir el escalonado no tiene vencimientos congelados y se trata como un
solo vencimiento sin recargo. `PagoImputacion` suma `recargo_cobrado` (decimal(14,2), def 0) para
separar el capital del recargo al imputar (RN-26).

### A.7.4 Cobranzas, pagos e integración con pasarela

| `Pago` | Tipo | Restricción | Descripción |
|---|---|---|---|
| id | uuid | PK | Identificador |
| consorcio_id | uuid | FK, NN | Consorcio (aislado por contexto) |
| unidad_id | uuid | FK, NN | Unidad que paga |
| fecha_pago | fecha | NN | Fecha efectiva |
| importe | decimal(14,2) | NN | Importe recibido |
| medio | enumerado | NN | transferencia, efectivo, depósito, debito, mercado_pago |
| referencia | texto(120) | | Número de operación o identificador externo |
| saldo_a_favor | decimal(14,2) | NN, def 0 | Excedente no imputado a favor de la unidad |
| registrado_por | uuid | FK, NN | Usuario que lo registró |

| `PagoImputacion` | Tipo | Restricción | Descripción |
|---|---|---|---|
| id | uuid | PK | Identificador |
| pago_id | uuid | FK, NN | Pago |
| detalle_liquidacion_id | uuid | FK, NN | Detalle al que se imputa |
| importe_imputado | decimal(14,2) | NN | Parte del pago aplicada |
| revertida_en | marca temporal | | Fecha de anulación si fue revertida |

La imputación como entidad separada permite que un pago cubra parcialmente varios meses y que un mes
se cancele con varios pagos, que es el comportamiento real de la cobranza de expensas. Materializa
RN-08: la imputación se aplica por antigüedad cubriendo primero interés de mora y luego capital, de
modo que el pago de la última expensa vigente cancela también los períodos impagos arrastrados sin
doble cómputo de deuda ni capitalización de intereses.

| `CredencialPagoAdministradora` | Tipo | Restricción | Descripción |
|---|---|---|---|
| id | uuid | PK | Identificador |
| administradora_id | uuid | FK, NN, Único | Administradora titular de la cuenta |
| access_token_cifrado | texto | NN | Token de acceso a la API cifrado simétricamente con AES-256-GCM |
| secreto_webhook_cifrado | texto | NN | Clave secreta para validación de firma HMAC-SHA256 cifrada |
| ultimos_cuatro | texto(4) | NN | Últimos 4 caracteres del token para visualización segura |
| creado_en / actualizado_en | marca temporal | NN | Fechas de auditoría |

| `IntentoDePago` | Tipo | Restricción | Descripción |
|---|---|---|---|
| id | uuid | PK | Identificador (referencia externa en pasarela) |
| consorcio_id | uuid | FK, NN | Consorcio (aislado) |
| unidad_id | uuid | FK, NN | Unidad funcional |
| detalle_liquidacion_id | uuid | FK, NN | Última expensa vigente al iniciar |
| importe | decimal(14,2) | NN | Saldo exigible consolidado fijado por el servidor |
| estado | enumerado | NN | iniciado, aprobado, rechazado, vencido |
| preferencia_id | texto | | Identificador de preferencia en pasarela |
| url_pago | texto | | URL de redirección al checkout |
| pago_externo_id | texto | Único (parcial) | Identificador del cobro en la pasarela |
| pago_id | uuid | FK, Único (parcial) | Pago generado al confirmarse |
| iniciado_por | uuid | FK, NN | Usuario que inició el pago |
| vence_en | marca temporal | NN | Expiración del intento (24 horas) |

La tabla `IntentoDePago` posee un índice único parcial `(detalle_liquidacion_id) WHERE estado = 'iniciado'`
para garantizar que no coexistan múltiples transacciones abiertas sobre la misma expensa, y
disparador `fn_auditar()` para trazabilidad en `BitacoraAuditoria` (RN-15).

### A.7.4 Reclamo y ReclamoHistorial

| `Reclamo` | Tipo | Restricción | Descripción |
|---|---|---|---|
| id | uuid | PK | Identificador |
| consorcio_id | uuid | FK, NN | Consorcio |
| unidad_id | uuid | FK | Unidad que reclama; nulo si es de área común |
| creado_por | uuid | FK, NN | Usuario que lo generó |
| titulo | texto(140) | NN | Título |
| descripcion | texto | NN | Descripción del problema |
| alcance | enumerado | NN | individual, general |
| rubro_id | uuid | FK | Rubro asignado |
| urgencia | enumerado | NN | baja, media, alta, crítica |
| estado | enumerado | NN | abierto, asignado, en curso, resuelto, cerrado, rechazado |
| responsable_id | uuid | FK | Usuario responsable. Materializa RN-11 |
| proveedor_id | uuid | FK | Proveedor asignado |
| fecha_apertura | marca temporal | NN | Apertura |
| fecha_resolucion | marca temporal | | Resolución. Base del indicador OBJ-4.4 |

| `ReclamoHistorial` | Tipo | Restricción | Descripción |
|---|---|---|---|
| id | uuid | PK | Identificador |
| reclamo_id | uuid | FK, NN | Reclamo |
| estado_anterior | enumerado | | Estado previo |
| estado_nuevo | enumerado | NN | Estado alcanzado |
| comentario | texto | | Observación |
| usuario_id | uuid | FK, NN | Quien produjo el cambio |
| ocurrido_en | marca temporal | NN | Momento |

### A.7.4 EspacioComun y Reserva

| `EspacioComun` | Tipo | Restricción | Descripción |
|---|---|---|---|
| id | uuid | PK | Identificador |
| consorcio_id | uuid | FK, NN | Consorcio |
| nombre | texto(80) | NN | Denominación |
| capacidad_maxima | entero | | Cupo de personas |
| anticipacion_minima_horas | entero | NN | Anticipación mínima para reservar |
| anticipacion_maxima_dias | entero | NN | Anticipación máxima |
| duracion_maxima_horas | entero | NN | Duración máxima |
| reservas_max_mes_unidad | entero | NN | Tope mensual por unidad |
| requiere_deposito | booleano | NN | Si exige depósito de garantía |
| importe_deposito | decimal(14,2) | | Importe del depósito |
| activo | booleano | NN | Habilitado para reservar; falso mientras está deshabilitado (reforma, daños) |
| archivado_en | marca temporal | | Momento en que se archivó (RN-22); nulo si vigente |

Estos atributos son la traducción a datos de las reglas del reglamento interno que hoy se aplican de
memoria y de manera desigual, según el relevamiento del punto 1.5.4.

Deshabilitar y archivar no son lo mismo. Deshabilitar es temporal y el espacio sigue a la vista;
archivar lo saca de las pantallas y de las reservas, conserva su historial y su nombre sigue ocupado
dentro del consorcio, de modo que un alta homónima ofrece restaurar el archivado (RN-22).

| `Reserva` | Tipo | Restricción | Descripción |
|---|---|---|---|
| id | uuid | PK | Identificador |
| espacio_id | uuid | FK, NN | Espacio común |
| unidad_id | uuid | FK, NN | Unidad solicitante |
| solicitada_por | uuid | FK, NN | Usuario solicitante |
| desde | marca temporal | NN | Inicio |
| hasta | marca temporal | NN | Fin |
| cantidad_personas | entero | | Asistentes previstos |
| estado | enumerado | NN | pendiente, confirmada, cancelada, cumplida |
| observaciones | texto | | Observaciones |

Restricción de exclusión sobre `(espacio_id, rango horario)` para las reservas confirmadas, que
materializa RN-10 en la base de datos y no en el código de la aplicación.

### A.7.4 Novedad, DocumentoConsorcio y Notificacion

| `Novedad` | Tipo | Restricción | Descripción |
|---|---|---|---|
| id | uuid | PK | Identificador |
| consorcio_id | uuid | FK, NN | Consorcio |
| titulo | texto(140) | NN | Título |
| cuerpo | texto | NN | Contenido |
| publicada_por | uuid | FK, NN | Autor |
| publicada_en | marca temporal | NN | Publicación |
| fijada | booleano | NN | Si se fija al inicio del listado |
| vigente_desde | fecha | NN | Desde cuándo se muestra |
| vigente_hasta | fecha | NN, ≥ vigente_desde | Hasta cuándo se muestra; después deja de aparecer |
| alcance | enumerado | NN | general, unidad, división |
| unidad_id | uuid | FK | Unidad destinataria, solo con alcance unidad |
| division | texto(4) | | Letra de la división destinataria (la columna 1A, 2A, 3A…), solo con alcance división |

| `NovedadDescartada` | Tipo | Restricción | Descripción |
|---|---|---|---|
| novedad_id | uuid | PK, FK | Novedad |
| usuario_id | uuid | PK | Quien la descartó y ya no la ve |
| descartada_en | marca temporal | NN | Cuándo |

| `DocumentoConsorcio` | Tipo | Restricción | Descripción |
|---|---|---|---|
| id | uuid | PK | Identificador |
| consorcio_id | uuid | FK, NN | Consorcio |
| tipo | enumerado | NN | reglamento de copropiedad, reglamento interno, acta, contrato, póliza, otro |
| titulo | texto(200) | NN | Título |
| clave_almacenamiento | texto(400) | NN | Ubicación del archivo |
| hash_sha256 | texto(64) | NN | Huella del archivo |
| fecha_documento | fecha | | Fecha del documento |
| visible_consorcistas | booleano | NN | Si es accesible a los consorcistas |
| estado_indexacion | enumerado | NN | pendiente, procesando, indexado, error |
| archivado_en | marca temporal | | Momento en que se archivó (RN-22); nulo si vigente. Archivado, sale del listado y de la consulta asistida, pero el archivo se conserva |

| `Notificacion` | Tipo | Restricción | Descripción |
|---|---|---|---|
| id | uuid | PK | Identificador |
| usuario_id | uuid | FK, NN | Destinatario |
| tipo | enumerado | NN | liquidación publicada, cambio de estado de reclamo, reserva confirmada, vencimiento próximo, novedad |
| titulo | texto(140) | NN | Título |
| cuerpo | texto | NN | Contenido |
| entidad_tipo | texto(60) | | Entidad referida |
| entidad_id | uuid | | Identificador de la entidad referida |
| enviada_en | marca temporal | | Envío efectivo |
| leida_en | marca temporal | | Lectura |
| estado_envio | enumerado | NN | pendiente, enviada, fallida |

### A.7.4 Entidades de la capa de asistencia automática

Estas cuatro entidades existen por una decisión de diseño explícita: **el resultado de un
procesamiento automático se conserva separado del dato definitivo**. Esto permite auditar la precisión
del procesamiento, sostener el informe de pruebas del punto 15 y garantizar RN-14.

| `ExtraccionComprobante` | Tipo | Restricción | Descripción |
|---|---|---|---|
| id | uuid | PK | Identificador |
| comprobante_id | uuid | FK, NN | Comprobante procesado |
| proveedor_detectado | texto(160) | | Razón social extraída |
| cuit_detectado | texto(13) | | Clave extraída |
| fecha_detectada | fecha | | Fecha extraída |
| importe_detectado | decimal(14,2) | | Importe extraído |
| rubro_sugerido_id | uuid | FK | Rubro sugerido |
| confianza | decimal(4,3) | | Nivel de confianza global, entre 0 y 1 |
| confianza_por_campo | json | | Confianza discriminada por campo |
| estado | enumerado | NN | pendiente, confirmada, corregida, descartada |
| confirmada_por | uuid | FK | Usuario que confirmó |
| campos_corregidos | json | | Qué campos debió corregir la persona |
| procesado_en | marca temporal | NN | Momento del procesamiento |

`campos_corregidos` es el dato que permite medir la precisión real de la extracción en producción y
decidir si conviene mantener, ajustar o retirar la función.

| `SugerenciaReclamo` | Tipo | Restricción | Descripción |
|---|---|---|---|
| id | uuid | PK | Identificador |
| reclamo_id | uuid | FK, UQ, NN | Reclamo |
| rubro_sugerido_id | uuid | FK | Rubro sugerido |
| urgencia_sugerida | enumerado | | Urgencia sugerida |
| proveedor_sugerido_id | uuid | FK | Proveedor sugerido |
| horas_estimadas | entero | | Estimación de resolución |
| confianza | decimal(4,3) | | Nivel de confianza |
| aceptada | booleano | | Si el operador aceptó la sugerencia sin modificarla |
| procesado_en | marca temporal | NN | Momento del procesamiento |

| `FragmentoDocumento` | Tipo | Restricción | Descripción |
|---|---|---|---|
| id | uuid | PK | Identificador |
| documento_id | uuid | FK, NN | Documento de origen |
| numero_fragmento | entero | NN | Orden dentro del documento |
| pagina | entero | | Página de origen, para la cita |
| contenido | texto | NN | Texto del fragmento |
| vector | vector(768) | NN | Representación semántica, con índice vectorial |

| `ConsultaDocumental` | Tipo | Restricción | Descripción |
|---|---|---|---|
| id | uuid | PK | Identificador |
| consorcio_id | uuid | FK, NN | Consorcio consultado |
| usuario_id | uuid | FK, NN | Quien consultó |
| pregunta | texto | NN | Pregunta formulada |
| respuesta | texto | | Respuesta generada |
| fragmentos_citados | json | NN | Identificadores de los fragmentos utilizados |
| sin_respaldo | booleano | NN | Verdadero cuando no se halló fragmento pertinente y se respondió que no hay respaldo documental |
| util | booleano | | Valoración del usuario |
| consultado_en | marca temporal | NN | Momento |

El campo `sin_respaldo` registra explícitamente los casos en que el sistema se abstuvo de responder.
Es la evidencia de que la función no improvisa cuando la documentación no contiene la respuesta.

### A.7.4 Asambleas

Las nueve entidades llevan `consorcio_id`: quedan aisladas igual que el resto (RN-12). Las
referencias a usuarios y personas se guardan como identificadores, como el responsable de un
reclamo.

| `Asamblea` | Tipo | Restricción | Descripción |
|---|---|---|---|
| id | uuid | PK | Identificador |
| consorcio_id | uuid | FK, NN | Consorcio |
| tipo | enumerado | NN | ordinaria, extraordinaria |
| titulo | texto(200) | NN | Título |
| fecha_hora | marca temporal | NN | Primera convocatoria; la segunda es media hora después (reglamento, art. 20) |
| lugar | texto(300) | NN | Lugar de la reunión presencial |
| organizador_id | uuid | NN | Quien la creó: consejo o administración |
| administracion_invitada | booleano | NN | Si la administración participa; sin invitación, la ve pero no la dirige |
| estado | enumerado | NN | borrador, convocada, en curso, finalizada, acta firmada, cancelada; sin retroceso |
| convocatoria_que_rige | enumerado | | primera o segunda; se fija al constituir |
| dirige_id, presidente_id, secretario_id | uuid | | Quien dirige y las autoridades, elegidas entre los presentes |
| regla_mayoria, anticipacion_dias, tope_apoderado, umbral_sin_voto | varios | | Reglas del consorcio copiadas al convocar (RN-19, RN-20, RN-21) |

| Entidad | Qué guarda | Restricciones principales |
|---|---|---|
| `PuntoAsamblea` | Punto del orden del día: modalidad (positivo/negativo/abstención u opciones), mayoría requerida, estado, resultado y conteo congelado, si es provisorio y hasta cuándo, y el resumen del acta | Orden único por asamblea; a lo sumo un punto en votación; resultado escrito una vez (RN-18) |
| `OpcionPunto` | Opción de un punto de opción múltiple | Solo en borrador |
| `Poder` | Poder de un propietario a otro usuario para una asamblea, en línea o recibido en papel | Uno vigente por unidad; tope por apoderado (RN-20) |
| `UnidadEnAsamblea` | Padrón congelado al abrir: coeficiente copiado, sin voto por mora, presencia y quién la representa | Una fila por unidad; la presencia solo pasa de ausente a presente (RN-19) |
| `VotoAsamblea` | Voto de una unidad en un punto: sentido u opción, quién lo emitió y si fue propio o cargado por quien dirige | Único por (punto, unidad); inmutable al cerrar el punto (RN-17) |
| `OposicionDecision` | Oposición de un ausente a una decisión provisoria | Única por (punto, unidad); dentro del plazo y solo de ausentes con voto (RN-21) |
| `ActaAsamblea` | Estado del acta (en redacción, a firmar, firmada), huella SHA-256 del contenido enviado a firmar y documento publicado | Una por asamblea; el contenido no cambia desde que se envía a firmar |
| `FirmanteActa` | Presidente, secretario y dos propietarios: cuándo firmó cada uno y sobre qué huella | La firma se registra una vez; solo se reemplaza a un firmante pendiente |

### A.7.4 Auditoria

| Atributo | Tipo | Restricción | Descripción |
|---|---|---|---|
| id | bigserial | PK | Identificador secuencial |
| usuario_id | uuid | FK | Autor de la operación; nulo en procesos automáticos |
| accion | enumerado | NN | alta, modificación, baja, liquidación, anulación, acceso |
| entidad_tipo | texto(60) | NN | Entidad afectada |
| entidad_id | uuid | NN | Identificador de la instancia |
| datos_anteriores | json | | Estado previo |
| datos_nuevos | json | | Estado posterior |
| direccion_ip | inet | | Origen de la solicitud |
| ocurrido_en | marca temporal | NN | Momento |

Tabla de solo agregado: la aplicación no dispone de permisos de actualización ni de borrado sobre
ella, conforme a RNF-12.

