# 15. Prueba

> **Requisito de la cátedra (Última entrega, punto 15):** *"Prueba."*

Cada resultado nombra la prueba automática o la medición que lo verifica; lo parcial y lo no
ejecutado se dice como tal, con su defecto en § 15.4.

## 15.1 Estrategia de prueba

Siete niveles: **unitario**, sobre la lógica de dominio aislada, continuo y obligatorio en la lógica
económica (§ 8.3.3); **integración**, casos de uso completos contra una base real, al cerrar cada
requerimiento; **sistema**, circuitos de extremo a extremo al cerrar cada iteración; **aceptación**,
del cliente contra los criterios de § 6.4.1; **seguridad**, por auditoría externa (paquete 6.2);
**rendimiento**, de RNF-06 y RNF-07; y **accesibilidad**, de RNF-11. Las automáticas corren todas en
la puerta única `npm run verificar` en cada integración.

## 15.2 Casos de prueba críticos

### 15.2.1 Motor de liquidación — riesgo RT-01

Derivan de las reglas de § 7.2 y de los flujos alternativos de CU-03; ninguno distinto de "supera"
cerraba la iteración 2.

| ID | Caso | Resultado esperado | Estado |
|---|---|---|---|
| PL-01 | Consorcio de 12 unidades con coeficientes exactos, sin deuda anterior | La suma de los detalles iguala el total, diferencia $ 0 | **Supera** (2026-09-10) |
| PL-02 | Consorcio de 96 unidades con coeficientes de ocho decimales | Diferencia de redondeo menor o igual a un centavo, asignada a la unidad de mayor coeficiente | **Supera** (2026-09-10) |
| PL-03 | Coeficientes que suman 99,9998 % | Se aborta e informa qué unidades revisar y la diferencia exacta | **Supera** (2026-09-10) |
| PL-04 | Período con gastos ordinarios y extraordinarios | Dos subtotales por unidad, conforme a RN-05 y a la Ley 27.551 | **Supera** (2026-09-10) |
| PL-05 | Unidad con deuda de tres períodos anteriores | Cada liquidación impaga vencida en firme lleva el recargo más alto una vez y la mora una vez por cada liquidación que la arrastra | **Supera** (2026-11-10), con el criterio de cargos por arrastre (RN-26) |
| PL-06 | Intento de liquidar un período ya liquidado | Se rechaza mientras haya una liquidación **vigente**; después de anular, la reemisión procede | **Supera** (2026-09-10) |
| PL-07 | Coeficiente modificado después de emitir una liquidación anterior | La liquidación anterior conserva su coeficiente; la nueva usa el vigente, conforme a RN-02 | **Supera** (2026-09-10) |
| PL-08 | Falla de persistencia a mitad de la operación | La transacción revierte por completo | **Supera** (2026-09-10) |
| PL-09 | Gasto en cuotas imputado a varios períodos | Solo la cuota del período se incluye en la liquidación | Abierto: el gasto en cuotas no se construyó |
| PL-10 | **Comparación contra tres liquidaciones reales del cliente** | Coincidencia al centavo en las tres | **Supera** (2026-09-10) |
PL-10 es el de mayor valor: es la validación en paralelo de § 5.1.2 y el criterio de aceptación del
entregable 3 (§ 6.4.1).

#### La única discrepancia de PL-10, y por qué no es un defecto

En **2026-07** la unidad `1A` difiere: la planilla dice `125000.09` de ordinario y el motor
`125000.13`, con **los totales iguales** (`150000.09`) y las otras once unidades idénticas. Es
convención, no cálculo: la planilla resta el ajuste de redondeo del ordinario (`125000.13 − 0.04`)
y además lo muestra aparte; el sistema deja el importe intacto y el ajuste **en un campo propio**
(RN-07), que es lo que permite explicarle a un propietario de dónde salieron sus centavos. Conviene
avisarle al cliente que la expensa mostrará el ajuste como línea separada.

### 15.2.2 Autorización — riesgo RT-04

Se ejecutan **por cada entidad expuesta**, no una sola vez.

| ID | Caso | Resultado esperado | Estado |
|---|---|---|---|
| PA-01 | Consorcista intenta acceder a una unidad de otro consorcio por su identificador | Denegado | **Cumple** `pruebas/integracion/consorcios.spec.ts` |
| PA-02 | Consorcista intenta descargar la liquidación de otra unidad | Denegado | **Cumple** `pruebas/e2e/expensa.spec.ts` |
| PA-03 | Consorcista consulta la nómina de morosos | Denegado, conforme a RN-13; solo accede al dato agregado | **Cumple** `pruebas/integracion/pagos.spec.ts` |
| PA-04 | Consorcista formula una consulta documental cuya respuesta está en el reglamento de otro consorcio | No se recupera ningún fragmento ajeno; se responde sin respaldo | **Cumple** `pruebas/integracion/consulta-documental.spec.ts` |
| PA-05 | Operador intenta ejecutar una liquidación | Denegado: la ejecución es del rol administrador | **Cumple** `pruebas/integracion/autorizacion.spec.ts` |
| PA-06 | Usuario con habilitación vencida | Denegado | **Cumple** `pruebas/integracion/autorizacion.spec.ts` |
| PA-07 | Acceso directo a un enlace de comprobante sin sesión | Denegado; los enlaces son firmados y de vencimiento corto | **Cumple** tras remediar D-01: la descarga es una dirección prefirmada de vencimiento corto, emitida solo con sesión y habilitación |

### 15.2.3 Funciones asistidas

| ID | Caso | Resultado esperado | Estado |
|---|---|---|---|
| PI-01 | Extracción sobre 30 comprobantes de formatos variados (ficticios, generados; ver § 14.3) | Al menos 80 % de campos correctos, según el criterio del punto 8.4.3 | **Supera**: 149 de 150 campos (99,3 %), 11/09/2026 |
| PI-02 | Comprobante ilegible o fuera de foco | Confianza por debajo del umbral; formulario vacío, sin precarga | **Cumple**: con el proveedor real, una foto desenfocada dio confianza 0,300 y no se precargó nada (D-05) |
| PI-03 | Servicio de extracción deshabilitado | La carga manual funciona sin degradación de ninguna otra función (RNF-14) | **Cumple** `pruebas/e2e/asistencia.degradacion.spec.ts` |
| PI-04 | Salida del servicio malformada o fuera de esquema | Se descarta; se comporta como servicio no disponible | **Cumple** `pruebas/integracion/extraccion.spec.ts` |
| PI-05 | La extracción devuelve un importe erróneo y el operador no lo corrige | Verificar que el comprobante permanece visible junto al campo, de modo que el error sea detectable | **Cumple** `pruebas/e2e/asistencia.spec.ts` |
| PI-06 | Consulta documental con 20 preguntas frecuentes sobre un reglamento de 72 artículos (ficticio) | Al menos 85 % con el fragmento correcto entre los tres primeros | **Supera**: 20 de 20, 19 en primer lugar; la búsqueda léxica, 16 de 20 |
| PI-07 | Consulta cuya respuesta **no** está en la documentación cargada | Se responde que no hay respaldo documental. **No se improvisa una respuesta** | **Cumple** con el proveedor real: «¿Cuánto cuesta el estacionamiento para visitas?» → sin respaldo, en 3,5 s |
| PI-08 | Toda respuesta generada | Cita documento y página | **Cumple** con el proveedor real: la capacidad del salón, con la cita del reglamento, en 3,9 s |
| PI-09 | Triage con el servicio deshabilitado | El reclamo se crea sin clasificar | **Cumple** `pruebas/integracion/triage.spec.ts` |
PI-07 es la más importante: verifica el segundo principio de § 12.8.1. PI-02 encontró el defecto
D-05, ya cerrado.

### 15.2.4 Reglas de negocio restantes

| ID | Caso | Resultado esperado | Estado |
|---|---|---|---|
| PR-01 | Dos reservas simultáneas del mismo espacio y horario | La restricción de exclusión de la base rechaza la segunda, conforme a RN-10 | **Supera** `pruebas/integracion/reservas.spec.ts` |
| PR-02 | Reserva fuera de la anticipación mínima | Rechazada, informando la regla concreta y el valor admitido | **Cumple** `pruebas/integracion/reservas.spec.ts` |
| PR-03 | Reserva que excede el tope mensual de la unidad | Rechazada | **Cumple**: la misma prueba que PR-02 |
| PR-04 | Dos ocupaciones vigentes del mismo tipo sobre una unidad | Rechazada, conforme a RN-09 | **Cumple** `pruebas/integracion/invariantes-base.spec.ts` |
| PR-05 | Carga de un comprobante ya existente | Se advierte el duplicado y se muestra el gasto asociado | **No implementado** D-02 |
| PR-06 | Modificación de un gasto de un período liquidado | Rechazada, conforme a RN-03 | **Cumple** `pruebas/integracion/periodo-liquidado.spec.ts` |
| PR-07 | Cambio de estado de reclamo sin responsable asignado | Rechazado, conforme a RN-11 | **Supera** `pruebas/integracion/reclamos.spec.ts` |
| PR-08 | Toda operación sobre datos económicos | Queda registrada en la bitácora, conforme a RN-15 | **Cumple** `pruebas/integracion/auditoria-etapa.spec.ts` |
| PR-09 | Intento de modificar o borrar un registro de auditoría desde la aplicación | Denegado, conforme a RNF-12 | **Cumple** `pruebas/integracion/bitacora.spec.ts` |
| PR-10 | Escribir sobre un consorcio archivado (cualquier tabla con `consorcio_id`, salvo las cuatro excepciones declaradas) | Rechazado por el candado de la base, conforme a RN-22; restaurar vuelve a permitirlo; el caso de uso lo traduce a `ConsorcioArchivado` con mensaje legible | **Cumple** `pruebas/integracion/archivado-base.spec.ts` |
| PR-11 | Eliminar un consorcio | Sin movimiento se borra; con historia se archiva; con un pago en línea sin resolver (hasta 72 h, incluso `vencido` con preferencia) o una asamblea convocada o en curso se bloquea; al archivar se cancelan y avisan las reservas futuras; restaurar lo reabre; solo el nivel administradora | **Cumple** `pruebas/integracion/archivar-consorcio.spec.ts` |
| PR-12 | Eliminar un espacio común o un documento con historia | El espacio con reservas se archiva y el vacío se borra; el documento siempre se archiva, conserva su archivo y sale de la consulta asistida; ambos se restauran (el documento sin indexar vuelve a la cola) | **Cumple** `pruebas/integracion/reservas.spec.ts` |
| PR-13 | Recorrido de eliminar, archivar y restaurar en teléfono, y accesibilidad de sus pantallas | El modal dice qué pasa (borra, archiva o bloquea), las secciones Eliminados y Archivados restauran, el consorcio archivado oculta sus controles de escritura y avisa que es de solo lectura; sin infracciones axe A/AA | **Cumple** `pruebas/e2e/espacios-archivado.spec.ts` |

### 15.2.5 Requerimientos no funcionales

| ID | Requerimiento | Criterio | Estado |
|---|---|---|---|
| PN-01 | RNF-06 | p95 por debajo de 2 s | **Supera**: 184 ms en el panel de indicadores, la pantalla que más agrega, sobre 10.800 gastos |
| PN-02 | RNF-07 | 100 unidades en menos de 30 s | **Supera**: entre 734 y 1.155 ms en cinco corridas (§ 14.5) |
| PN-03 | RNF-01 | Operación en pantallas de 360 píxeles | **Cumple a 390 px**, el ancho del proyecto de teléfono: ninguna pantalla desborda a lo ancho. Los 360 px no tienen prueba aparte |
| PN-04 | RNF-11 | Contraste 4,5:1, teclado y etiquetas | **Cumple**: cero infracciones A/AA (`npm run test:a11y`) y todo lo accionable alcanzable por teclado |
| PN-05 | RNF-09 | Restauración de respaldo probada y cronometrada | **No ejecutada**: la base administrada restaura a un punto en el tiempo, pero no se ensayó. Puerta de producción (§ 18) |
| PN-06 | RNF-10 | Mensajes de error revisados por una persona ajena | **Parcial**: las pruebas afirman que cada rechazo nombra la causa y el valor admitido, pero la revisión externa no se hizo |

### 15.2.7 Funciones incorporadas después de la iteración 3

| ID | Caso | Resultado esperado | Estado |
|---|---|---|---|
| PX-01 | Guardar la regla de vencimientos escalonados (RN-25) | Una regla válida se guarda; si el último recargo iguala o supera la mora, se rechaza; un consorcista no puede configurarla; queda asiento en la bitácora | **Cumple** `pruebas/integracion/vencimientos-escalonados.spec.ts` |
| PX-02 | Cobro en línea de la última expensa vigente (RF-28, RN-08) | Se rechaza sin credenciales, si no es la última vigente o si está saldada; con saldo crea la preferencia con el importe consolidado; un rechazo en la pasarela no crea pago | **Cumple** `pruebas/integracion/pago-en-linea.spec.ts` |
| PX-03 | Conciliación del pago sin notificación ni retorno | Crea el pago, lo imputa y notifica; conciliar dos veces no duplica; sin pago en la pasarela queda esperando; un rechazo ya conciliado no se vuelve a consultar | **Cumple** `pruebas/integracion/conciliar-pago-en-linea.spec.ts` |
| PX-04 | Credenciales de la pasarela de una administradora | Quedan guardadas cifradas | **Cumple** `pruebas/integracion/pago-en-linea.spec.ts` |
| PX-05 | Instrucciones de pago por consorcio (RF-09) | El administrador las guarda y el consorcista las ve en su expensa; más de 1000 caracteres se rechaza; un consorcista no puede guardarlas | **Cumple** `pruebas/integracion/instrucciones-de-pago.spec.ts` |
| PX-06 | Apertura de la asamblea y padrón congelado (RN-16) | No se abre antes de hora; cambiar un coeficiente después de abrir no mueve el padrón; la primera acreditación gana | **Cumple** `pruebas/integracion/asambleas-votacion.spec.ts` |
| PX-07 | Decisión provisoria y oposición (RN-21) | Queda provisoria quince días y avisa a los ausentes; solo se opone el propietario de una unidad ausente dentro del plazo; con oposiciones suficientes cae y sin ellas queda firme; la lista de ausentes no cambia tras cerrar | **Cumple** `pruebas/integracion/asambleas-oposicion.spec.ts` |
| PX-08 | Convocatoria, poderes, acta y observaciones (RF-29 a RF-32) | Orden del día fijo, tope por apoderado, acta con borrador asistido y firma | **Cumple** `pruebas/integracion/asambleas-convocatoria.spec.ts` |
| PX-09 | Sala en vivo | Los avisos no llevan datos y, sin el canal, la sala sigue funcionando | **Cumple** `pruebas/integracion/asambleas-en-vivo.spec.ts` |
| PX-10 | Importación del padrón desde planilla (RF-02, RF-03) | Revisar no escribe nada; confirmar carga unidades, historia, personas y ocupaciones; con errores no escribe nada; un archivo que no es planilla da error de archivo | **Cumple** `pruebas/integracion/importar-padron.spec.ts` |
| PX-11 | Importación de ocupantes | Subir dos veces el mismo archivo no duplica; no da habilitación ni encola invitación; una unidad de otro consorcio no se encuentra | **Cumple** `pruebas/integracion/importar-ocupantes.spec.ts` |
| PX-12 | Expensas del inquilino (RN-23) | El inquilino nuevo ve solo desde su ingreso y se le avisa la deuda anterior; el propietario ve toda la historia | **Cumple** `pruebas/integracion/inquilino-expensas.spec.ts` |
| PX-13 | Sugerencias de configuración desde documentos (RN-14) | Se guardan pendientes con su cita; reanalizar conserva las aplicadas y descartadas; una sugerencia inválida se descarta y el resto se guarda; con el servicio nulo no queda nada ni lanza; un proveedor saturado lanza para que la cola reintente | **Cumple** `pruebas/integracion/sugerencias-configuracion.spec.ts` |
| PX-14 | Privacidad hacia los proveedores de IA (RNF-13) | Los datos personales plantados nunca integran el contexto ni los resultados de herramientas enviados al modelo | **Cumple** `pruebas/dominio/privacidad-llm.spec.ts` |

### 15.2.6 Las tres condiciones de § 5.5.4

Las tres se verificaron. **Ninguna función crítica depende solo de un tercero**: con el correo caído
ninguna operación falla y el aviso queda pendiente con reintento, y con la implementación nula de la
asistencia todo sigue andando (PI-03, PI-09). **Los datos se exportan en formato abierto**: gastos,
liquidaciones y pagos en CSV por consorcio, que `npm run exportar:verificar` cuadra al centavo
contra la base. **La brecha de búsqueda semántica se resolvió con prueba de concepto** antes de
comprometer RF-20 (PI-06, 20 de 20).

## 15.3 Precisión medida de las funciones asistidas

**Sin medir**: salen de datos de operación y el sistema todavía no operó un mes con usuarios reales.
Queda fijado qué se mide, de la vista `v_precision_asistencia` (§ 7.7), y con qué umbral se retira
cada función:

| Métrica | Fuente | Umbral de retiro|
|---|---|---|
| Extracciones confirmadas sin corrección | `ExtraccionComprobante.campos_corregidos` | Por debajo del 70 % durante un mes |
| Campos con mayor tasa de corrección | Ídem | — |
| Sugerencias de reclamo aceptadas sin modificar | `SugerenciaReclamo.aceptada` | Por debajo del 60 % |
| Consultas documentales marcadas sin respaldo | `ConsultaDocumental.sin_respaldo` | Por encima del 40 % indica documentación insuficiente, no falla del servicio |
| Consultas valoradas como útiles | `ConsultaDocumental.util` | Por debajo del 60 % |


## 15.4 Registro de defectos

| Severidad | Definición | Criterio de cierre |
|---|---|---|
| Crítica | Impide operar, o produce un error en un importe | Bloquea la entrega |
| Alta | Funcionalidad comprometida inoperante, o defecto de autorización | Bloquea la entrega |
| Media | Funcionalidad degradada con alternativa disponible | Se admite documentada |
| Baja | Cosmético o de redacción | Se admite documentada |

| ID | Descripción | Severidad | Estado y resolución |
|---|---|---|---|
| D-01 | La dirección de descarga de un archivo no vencía: solo se obtenía con sesión y habilitación, pero quien la tenía podía reutilizarla | Media | **Remediado**: con el almacén privado, la dirección es prefirmada y de vencimiento corto (§ 18) |
| D-02 | El comprobante no guarda huella: un archivo cargado dos veces da dos comprobantes | Media (alternativa: el listado de gastos por período y proveedor) | **Abierto, documentado**: huella SHA-256 con índice único por consorcio, como ya la tienen los documentos |
| D-03 | Los importes perdían los ceros finales al serializarse (`70` en vez de `70.00`) | Alta (mal presentado, no mal calculado) | **Cerrado**, con prueba de extremo a extremo |
| D-04 | Una consulta devuelta sin `await` corría fuera del contexto de aislamiento | Alta (aislamiento) | **Cerrado**; la extensión sigue lanzando si vuelve a pasar |
| D-05 | El extractor real inventó fecha e importe con confianza 0,300 sobre una foto borrosa | Alta (dato económico sin sustento) | **Cerrado**: bajo 0,5 de confianza global no se precarga nada |

## 15.5 Resultado de la auditoría de seguridad externa

**No realizada**: corresponde al paquete 6.2 (§ 10.2) y está pendiente, así que no hay hallazgos que
registrar. Lo verificado internamente está en el punto 18. Un hallazgo de severidad alta bloqueará la
puesta en producción (§ 10.7).

## 15.6 Informe de pruebas

| Indicador | Valor |
|---|---|
| Casos de prueba críticos | 59 en § 15.2: PL 10, PA 7, PI 9, PR 13, PN 6, PX 14 |
| Pruebas automáticas al 29/11/2026 | 415 de dominio sin base de datos, en 53 archivos (todas superadas); 639 de integración en 66 archivos y 122 de extremo a extremo, dentro de `npm run verificar` |
| Casos superados | 55 superan o cumplen; 1 parcial (PN-06); 1 no implementado (PR-05, D-02); 1 no ejecutado (PN-05); 1 abierto (PL-09) |
| Defectos por severidad | Crítica 0; Alta 3, cerrados; Media 2, uno remediado (D-01) y uno abierto y documentado (D-02) |
| Cobertura sobre la lógica de dominio | 100 % de líneas, ramas y funciones en `src/dominio/liquidacion/` (umbral exigido); el resto del dominio, cubierto por pruebas de comportamiento sin umbral |
