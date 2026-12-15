# 12. Diseño

> **Requisito de la cátedra (3° Entrega, punto 12):** *"Diseño."*

## 1. Arquitectura de la solución

### 1.1 Estilo arquitectónico

Se adopta una **arquitectura en capas dentro de un despliegue único** (Fowler, 2002), sobre el
entorno de la alternativa A del punto 4.2. No distribuir el sistema en servicios es deliberado
(§ 5.5): dos personas sin capacidad de operar infraestructura no deben multiplicar lo que se despliega
y monitorea. La separación que importa, la lógica de negocio aislada de la interfaz y del acceso a
datos, se logra por capas, no por procesos.

```mermaid
flowchart TD
    subgraph CLIENTE["Navegador"]
        UI["Interfaz de usuario<br/>Componentes de presentacion"]
    end

    subgraph SERVIDOR["Aplicacion desplegada"]
        direction TB
        PRES["<b>Capa de presentacion</b><br/>Vistas renderizadas en servidor<br/>Manejo de formularios y validacion de entrada"]
        APP["<b>Capa de aplicacion</b><br/>Casos de uso · Orquestacion<br/>Autorizacion por rol y consorcio · Transacciones"]
        DOM["<b>Capa de dominio</b><br/>Reglas de negocio RN-01 a RN-22<br/>Liquidacion · Prorrateo · Intereses · Imputacion"]
        INFRA["<b>Capa de infraestructura</b><br/>Repositorios · Mapeador objeto-relacional<br/>Adaptadores de servicios externos"]
        PRES --> APP --> DOM
        APP --> INFRA
        DOM -.->|"interfaces"| INFRA
    end

    subgraph EXTERNOS["Servicios externos"]
        DB[("Base de datos<br/>relacional")]
        BLOB[("Almacenamiento<br/>de objetos")]
        MAIL["Correo<br/>transaccional"]
        IA["Servicios de<br/>procesamiento<br/>automatico"]
    end

    UI <--> PRES
    INFRA --> DB
    INFRA --> BLOB
    INFRA --> MAIL
    INFRA --> IA

    CRON["Tareas programadas<br/>de la plataforma"] --> APP
```

*Ilustración 11 — Arquitectura de la solución.*

### 1.2 Responsabilidad de cada capa

| Capa | Responsabilidad | Lo que **no** hace |
|---|---|---|
| Presentación | Renderizar vistas, recibir formularios, validar formato de entrada, presentar errores comprensibles | No contiene reglas de negocio ni consulta la base directamente |
| Aplicación | Orquestar casos de uso, **verificar autorización por rol y por consorcio**, abrir y cerrar transacciones, registrar auditoría | No implementa cálculos de negocio |
| Dominio | Reglas RN-01 a RN-26, cálculo de prorrateo, intereses e imputación. **No conoce la base de datos ni el entorno web** | No accede a infraestructura: depende de interfaces que la infraestructura implementa |
| Infraestructura | Persistencia, almacenamiento de archivos, envío de correo, invocación de servicios externos | No decide nada del negocio |

La regla de dependencia apunta al dominio (Martin, 2017): el dominio define las interfaces que
necesita y la infraestructura las implementa. Eso hace verificable RNF-15 (el proveedor de servicios
automáticos es reemplazable) y permite probar la liquidación sin base de datos, como exige el
desarrollo guiado por pruebas de § 8.3.3.

### 1.3 Decisiones de arquitectura registradas

1. **Despliegue único en capas**, no servicios independientes (§ 5.5).
2. **Instancia única multiempresa** con aislamiento por `Habilitacion`, no una base por
   administradora: el modelo comercial de § 6.2 amortiza entre clientes.
3. **El aislamiento por consorcio vive en la capa de acceso a datos**, no en cada consulta: un filtro
   olvidado expone datos ajenos (RT-04), y en un solo lugar el olvido es imposible.
4. **Los servicios externos se consumen por interfaces del dominio**, para reemplazarlos y degradar
   (RNF-14, RNF-15).
5. **Los documentos de liquidación se generan en diferido**: 96 documentos no salen en 30 segundos de
   forma sincrónica (RNF-07).
6. **Los indicadores se calculan en vistas de la base**, donde están los datos (§ 7.7).
7. **Las invariantes sin excepción viven en la base**: auditoría, voto inmutable, orden del día fijo,
   superposición de reservas y solo lectura del consorcio archivado (RN-15, RN-17, RN-18, RN-10,
   RN-22). Ninguna ruta de código, ni una futura, puede saltearlas.
8. **Todo trabajo diferido pasa por una única cola persistente** con reintentos y espera creciente
   (§ 7): una demora o caída de un servicio externo no bloquea la pantalla ni pierde el trabajo
   (RNF-14), y es lo más simple que opera un equipo de dos.
9. **La sala de asamblea recibe avisos sin datos** por un canal de tiempo real y cada pantalla relee
   con sus permisos: nada de la asamblea pasa por un tercero, y si el canal cae la sala vuelve a
   consultar cada pocos segundos.
10. **Ningún dato personal identificatorio sale hacia los proveedores de IA**: toda lectura del
    asistente pasa por una proyección explícita y una sanitización, y las nóminas de personas quedan
    fuera del chat (RNF-13, Ley 25.326). Lo verifican pruebas con datos personales plantados.

## 2. Modelo de despliegue

Los usuarios —la administración desde el escritorio, los consorcistas desde el teléfono— acceden por
HTTPS a la aplicación, alojada en una plataforma en la nube gestionada, en la región más próxima
disponible. La aplicación usa una base relacional administrada con índice vectorial, un
almacenamiento de objetos para comprobantes y documentos, un servicio de correo transaccional y el
servicio de procesamiento automático. Base y almacenamiento tienen copias de respaldo diarias con
retención de 30 días. Un planificador de la plataforma dispara las tareas programadas: el recálculo
de las vistas de indicadores de madrugada (RF-21 a RF-25) y la verificación diaria de la copia de
respaldo (RNF-09); la generación de documentos (RNF-07) y la indexación de documentos (RF-20) van por
la cola de § 7.

## 3. Modelo físico de datos

El modelo del punto 7 se materializa con identificadores universalmente únicos (no exponen volumen en
las direcciones web); importes en decimal de precisión fija, nunca en punto flotante; coeficientes con
ocho decimales, para que la suma dé exactamente 100 % sobre hasta 96 unidades; restricciones de
exclusión en la base para RN-09 y RN-10; una tabla propia de imputación de pagos (RN-08: un pago cubre
varios períodos y un período recibe varios pagos); una bitácora de auditoría poblada por disparadores
y sin permisos de modificación ni borrado para el usuario de la aplicación (RNF-12); un índice
vectorial sobre los fragmentos de documento (RF-20); y vistas materializadas para los indicadores,
refrescadas de madrugada (RNF-06). Los índices figuran en § 7.6 y las vistas en § 7.7.

## 4. Casos de uso

### 4.1 Diagrama de casos de uso

Veintiséis casos de uso y cuatro actores. Se detallan completos los tres centrales —liquidar
(CU-03), pagar en línea (CU-17) y conducir la asamblea (CU-20)— y los demás en síntesis.

```mermaid
flowchart TB
    subgraph ACT[" "]
        direction TB
        ADM(["Administrador"])
        OPE(["Operador"])
        CON(["Consorcista"])
        SIS(["Sistema"])
    end

    subgraph SISTEMA["Flay"]
        direction TB
        CU01["CU-01 Administrar<br/>consorcios y unidades"]
        CU02["CU-02 Registrar gasto<br/>con comprobante"]
        CU03["CU-03 Liquidar<br/>expensas del periodo"]
        CU04["CU-04 Registrar pago<br/>e imputar"]
        CU05["CU-05 Consultar gastos<br/>y comprobantes"]
        CU06["CU-06 Descargar<br/>expensa propia"]
        CU07["CU-07 Crear reclamo<br/>y seguirlo"]
        CU08["CU-08 Gestionar<br/>reclamo"]
        CU09["CU-09 Reservar<br/>espacio comun"]
        CU10["CU-10 Consultar<br/>documentacion"]
        CU11["CU-11 Consultar panel<br/>de indicadores"]
        CU12["CU-12 Publicar<br/>novedad"]
        CU13["CU-13 Extraer datos<br/>del comprobante"]
        CU14["CU-14 Clasificar<br/>reclamo"]
        CU15["CU-15 Notificar<br/>por correo"]
        CU16["CU-16 Consultar y operar<br/>con el asistente"]
        CU17["CU-17 Pagar expensa<br/>en linea"]
        CU18["CU-18 Convocar<br/>asamblea"]
        CU19["CU-19 Otorgar<br/>poder"]
        CU20["CU-20 Conducir asamblea<br/>y votar"]
        CU21["CU-21 Firmar<br/>acta"]
        CU22["CU-22 Oponerse a una<br/>decision provisoria"]
        CU23["CU-23 Configurar vencimientos<br/>y recargos"]
        CU24["CU-24 Aplicar sugerencias<br/>de configuracion"]
        CU25["CU-25 Importar padron<br/>y ocupantes"]
        CU26["CU-26 Archivar y<br/>restaurar"]
    end

    ADM --> CU01
    ADM --> CU03
    ADM --> CU11
    ADM --> CU08
    OPE --> CU02
    OPE --> CU04
    OPE --> CU08
    OPE --> CU12
    CON --> CU05
    CON --> CU06
    CON --> CU07
    CON --> CU09
    CON --> CU10
    CON --> CU17
    OPE --> CU18
    ADM --> CU18
    OPE --> CU20
    CON --> CU19
    CON --> CU20
    CON --> CU21
    CON --> CU22
    CON --> CU16
    ADM --> CU23
    ADM --> CU24
    ADM --> CU25
    ADM --> CU26
    SIS --> CU13
    SIS --> CU14
    SIS --> CU15

    CU02 -.->|include| CU13
    CU07 -.->|include| CU14
    CU03 -.->|include| CU15
    CU08 -.->|include| CU15
    CU18 -.->|include| CU15
    CU20 -.->|include| CU15
```

*Ilustración 12 — Diagrama de casos de uso.*

### 4.2 CU-03 — Liquidar expensas del período

Es el caso de uso central del sistema y el de mayor riesgo según el punto 11.

- **Actor principal:** Administrador
- **Objetivo:** Distribuir los gastos del período entre las unidades y emitir la liquidación
- **Requerimientos:** RF-07, RF-08
- **Objetivos que satisface:** OBJ-1, OBJ-1.2, OBJ-1.3
- **Precondiciones:** El período está en estado cerrado. Los coeficientes suman exactamente 100 %. Todos los gastos tienen rubro asignado. El usuario tiene habilitación de administrador sobre el consorcio
- **Postcondición de éxito:** Existe una liquidación en estado vigente con un detalle por unidad; el período pasa a estado liquidado; se encolan los documentos y los avisos por correo
- **Postcondición de fracaso:** Ningún dato se modifica: la operación es transaccional

**Flujo principal**

1. El administrador selecciona el consorcio y el período cerrado.
2. El sistema presenta el resumen de gastos del período, discriminando ordinarios de extraordinarios,
   y señala los rubros recurrentes sin gasto cargado.
3. El administrador confirma la ejecución.
4. El sistema verifica que los coeficientes vigentes sumen 100,000000 % (RN-01).
5. El sistema calcula el total ordinario y el total extraordinario.
6. Por cada unidad activa, el sistema calcula el importe ordinario y el extraordinario aplicando el
   coeficiente vigente a la fecha de emisión, y almacena ese coeficiente en el detalle (RN-02).
7. El sistema obtiene el saldo impago de períodos anteriores y calcula el interés por mora con la
   tasa del consorcio.
8. El sistema verifica la cuadratura: la suma de los detalles debe igualar el total (RN-07). La
   diferencia de redondeo se asigna a la unidad de mayor coeficiente y se registra en el campo
   correspondiente.
9. El sistema persiste la liquidación y sus detalles en una única transacción, cambia el estado del
   período a liquidado y registra la operación en la bitácora de auditoría (RN-15).
10. El sistema encola la generación diferida de los documentos por unidad y el envío de avisos.
11. El sistema informa el resultado con el total liquidado y la cantidad de unidades alcanzadas.

**Flujos alternativos**

| # | Condición | Comportamiento |
|---|---|---|
| 4a | Los coeficientes no suman 100 % | Se aborta y se informa qué unidades revisar, con la diferencia exacta. No se emite nada |
| 2a | Falta un gasto de un rubro recurrente | Se advierte antes de confirmar; el administrador puede continuar bajo su responsabilidad o volver a cargar el gasto |
| 8a | La cuadratura falla por un importe mayor a un centavo por unidad | Se aborta y se registra el incidente: indica un defecto de cálculo, no un redondeo |
| 3a | El período ya fue liquidado | Se rechaza la operación (RN-06). Para corregir se debe anular la liquidación vigente |
| 6a | El consorcio no tiene unidades activas | Se aborta y se informa |
| 9a | Falla la persistencia | La transacción revierte por completo; el período permanece cerrado |

**Reglas aplicadas:** RN-01, RN-02, RN-03, RN-04, RN-05, RN-06, RN-07, RN-15.

### 4.3 CU-02 — Registrar gasto con comprobante

El operador adjunta el comprobante a un período abierto (RF-04, RF-05, RF-06). El sistema valida
tipo, tamaño y huella —un duplicado se advierte con el gasto asociado— y el servicio de extracción
deja sus valores en una `ExtraccionComprobante`, **sin crear el gasto** (RN-14). El operador ve el
comprobante junto al formulario precargado, con los campos dudosos destacados, corrige y confirma:
recién ahí nacen el gasto y su comprobante, con los campos corregidos registrados. Si el servicio
falla, el formulario queda vacío para la carga manual (RNF-14); si la confianza global es baja, no se
precarga nada, porque una precarga poco confiable induce a confirmar sin mirar.

### 4.4 CU-07 — Crear reclamo y seguirlo

El consorcista describe el problema (RF-11 a RF-13). El servicio de clasificación sugiere rubro,
urgencia, proveedor y plazo, que quedan en `SugerenciaReclamo`; el reclamo nace abierto, se avisa a
la administración y el consorcista sigue estado e historial (RN-11, RN-15). Sin servicio, nace sin
clasificar y la asigna el operador; si este cambia la sugerencia, se registra para medir la precisión.

### 4.5 CU-09 — Reservar espacio común

El consorcista elige espacio, fecha, horario y cantidad de personas (RF-16). El sistema valida
anticipación, duración, cupo, tope mensual por unidad y superposición (RN-10) y, si una regla falla,
dice **cuál** y qué valor admite. La superposición la rechaza la propia base aun ante pedidos
simultáneos; un espacio con depósito deja la reserva pendiente hasta que la administración lo confirma.

### 4.6 CU-10 — Consultar documentación del consorcio

El consorcista pregunta en lenguaje natural (RF-20, OBJ-5.3). El sistema recupera fragmentos **solo
de su consorcio** y de documentos visibles para consorcistas, y responde citando documento y página.
Si los fragmentos no sustentan una respuesta, dice que no la encontró en la documentación cargada
(`sin_respaldo`): **no responde sin fundamento**. Sin servicio, ofrece la búsqueda por texto y la
descarga de los documentos (RNF-14).

### 4.7 CU-17 — Pagar expensa en línea

Permite a los consorcistas abonar de forma inmediata el saldo exigible consolidado de su última expensa mediante pasarela de pagos externa con redirección, imputando el cobro en el sistema sin intermediación manual.

- **Actor principal:** Consorcista / Administrador
- **Requerimientos:** RF-28, RN-08
- **Objetivo que satisface:** OBJ-4.1
- **Precondiciones:** La expensa seleccionada es la última emitida vigente de la unidad funcional. Posee saldo exigible consolidado mayor a cero. La administradora del consorcio tiene credenciales de pasarela configuradas y activas
- **Postcondición de éxito:** El saldo exigible queda saldado e imputado sobre los períodos pendientes en orden de antigüedad; se crea el registro de pago asociado; el intento de pago pasa a estado aprobado; el estado de cuenta y morosidad de la unidad quedan actualizados
- **Postcondición de fracaso:** El intento de pago se marca como rechazado o vencido; ningún importe se imputa ni se modifica la deuda de la unidad

**Flujo principal**

1. El usuario visualiza la última expensa vigente y solicita el pago en línea.
2. El sistema valida las precondiciones, calcula el saldo exigible consolidado (saldo propio del período más deudas arrastradas pendientes de períodos anteriores sin doble cómputo), genera un intento de pago con vigencia de 24 horas y solicita a la pasarela de pagos externa la creación de una preferencia de cobro con URL de retorno y webhook de notificación.
3. El sistema redirige al usuario a la pasarela de pagos externa.
4. El usuario efectúa el pago en la pasarela externa.
5. La pasarela notifica el evento al webhook del sistema y/o redirige al usuario de vuelta a la URL de retorno del sistema con el identificador del cobro.
6. El sistema valida la firma criptográfica digital (HMAC-SHA256) de la notificación y consulta directamente a la API oficial de la pasarela con su credencial privada para constatar la aprobación e importe exacto acreditado.
7. En una transacción atómica y bajo aislamiento de consorcio, el sistema aprueba el intento de pago, genera el registro de pago y ejecuta la imputación automática cubriendo primero intereses de mora y capital por antigüedad (RN-08).
8. El usuario visualiza la confirmación y la expensa con su estado actualizado a pagada.

**Flujos alternativos**

| # | Condición | Comportamiento |
|---|---|---|
| 2a | La expensa no es la última vigente | Se rechaza la operación informando que solo se puede abonar la última expensa emitida, dado que la deuda de períodos previos se encuentra consolidada en ella |
| 2b | La expensa ya está saldada | Se informa que no posee saldo pendiente de pago |
| 2c | La pasarela no está configurada | Se informa que el cobro en línea no se encuentra habilitado para el consorcio y se sugiere contactar a la administración |
| 6a | Firma de notificación inválida | El webhook rechaza la solicitud con código 401 por seguridad |
| 6b | Pago rechazado o cancelado | El intento se marca como rechazado y se notifica al usuario sin alterar saldos |
| 6c | La notificación no llega, o el usuario cierra la pasarela sin volver | Un trabajo de conciliación en la cola consulta a la pasarela por la referencia del intento y confirma lo que corresponda; funciona aun sin dirección pública configurada |
| 7a | Pasado el vencimiento firme | No se acepta el pago hasta emitir la liquidación siguiente (RN-26) |

**Una confirmación, tres caminos.** La notificación de la pasarela, la vista de retorno y la conciliación
terminan en el mismo paso de confirmación, y solo ese paso escribe. Su transacción abre bloqueando la
fila del intento, y ese bloqueo, más el chequeo de la referencia del pago, es la barrera contra el doble
registro: la conciliación decide *qué* confirmar y nunca crea un pago por su cuenta. Un rechazo no corta el
seguimiento, porque en la pasarela la tarjeta se reintenta sobre la misma preferencia. Un intento
vencido se sigue mirando hasta 72 horas después de su vencimiento, y uno abandonado termina agotado en
la cola, a propósito.

**El monto sale de una sola cuenta.** El importe exigible lo calcula el servidor con la misma función que
usan la pantalla y el bloqueo. Un intento abierto se reutiliza solo si pide el mismo importe y vence a más
tardar al fin del día del tramo vigente, para que la preferencia nunca cobre un monto viejo.

### 4.8 CU-20 — Conducir la asamblea y votar

Es el caso de uso central de las asambleas: la reunión es presencial y el sistema acompaña la sala
desde el teléfono de cada presente. CU-18 (convocar), CU-19 (otorgar poder), CU-21 (firmar el acta)
y CU-22 (oponerse) lo rodean.

- **Actor principal:** Miembro del consejo o administración invitada (quien dirige); consorcistas presentes
- **Requerimientos:** RF-31, RN-16, RN-17, RN-19
- **Objetivo que satisface:** OBJ-5
- **Precondiciones:** La asamblea está convocada con su orden del día fijo (RN-18) y llegó la hora de la primera convocatoria
- **Postcondición de éxito:** Cada punto queda cerrado con su resultado y su conteo por unidades y por coeficientes; la asamblea queda finalizada y el acta nace en redacción
- **Postcondición de fracaso:** Sin quórum, la asamblea no se constituye y se puede cancelar; ningún voto se registra

**Flujo principal**

1. Quien dirige abre la asamblea. El sistema congela el padrón: una fila por unidad vigente, con su
   coeficiente y si está sin voto por mora (RN-19).
2. Cada presente se acredita por las unidades que representa, como propietario o apoderado (RN-20).
   Quien dirige acredita a quien no puede hacerlo solo.
3. Quien dirige designa presidente y secretario entre los presentes y constituye la asamblea. El
   sistema verifica el quórum: más de la mitad de los coeficientes en primera convocatoria; con los
   presentes, media hora después.
4. Quien dirige abre el primer punto: el debate ocurre con el punto abierto, y el secretario toma
   notas hasta que se cierra. Todos los presentes lo ven en su pantalla, que se actualiza sola, junto
   con el orden del día, el punto en curso y cuántos faltan.
5. Cada presente vota por cada unidad que representa. El conteo se ve en vivo, por unidades y por
   coeficientes; el voto se puede cambiar hasta que se cierra el punto (RN-17).
6. Quien dirige carga el voto de quien no tiene teléfono y cierra el punto. El sistema calcula el
   resultado por doble mayoría sobre la base que fija el consorcio (RN-16) y lo fija.
7. Se repiten los pasos 4 a 6 por cada punto, en el orden del día. Tratado todo, cada presente puede
   dejar una observación para el acta, que solo leen quienes intervienen en su redacción. Quien dirige
   finaliza la asamblea.

**Flujos alternativos**

| # | Condición | Comportamiento |
|---|---|---|
| 3a | No hay quórum de primera convocatoria | Se informa el porcentaje presente y desde qué hora se puede constituir en segunda |
| 5a | La unidad no tiene voto, o quien dirige intenta pisar el voto que emitió por sí misma | Se rechaza el voto con el motivo; el conteo no cambia |
| 6a | Con la regla de la totalidad, lo aprueban los presentes pero no el total | El punto queda provisorio, se notifica a los ausentes y corre el plazo de oposición (RN-21, CU-22) |
| 6b | Opción múltiple sin una opción ganadora en los dos cómputos, o con empate | El punto queda sin decisión |
| 7a | Quien dirige se desconecta | Otro miembro del consejo, o la administración invitada, toma la dirección; los votos no se pierden |

### 4.9 CU-23 — Configurar vencimientos y recargos

El administrador fija de uno a tres vencimientos con su día y recargo, y la tasa de mora (RF-08,
RN-25, RN-26). El formulario valida cada campo al tipear y el servidor vuelve a validar al guardar,
sumando las reglas que cruzan campos (días crecientes, mora mayor que el recargo más alto); la
validación se escribe una vez en el dominio. La regla rige para las liquidaciones siguientes: las
emitidas conservan los vencimientos que congelaron.

### 4.10 CU-24 — Aplicar sugerencias de configuración desde los documentos

El administrador pide buscar configuración en un reglamento, acta o contrato (RF-15, RF-19). El
análisis va por la cola y devuelve propuestas —por ejemplo, un espacio común con su horario— que se
revisan juntas, agrupadas por documento. **Nada se escribe hasta aplicar** (RN-14), y aplicar ejecuta
el mismo caso de uso de configuración que usaría una persona. Si el proveedor está saturado o caído,
la cola reintenta con espera creciente y la pantalla lo dice.

### 4.11 CU-25 — Importar padrón y ocupantes

El administrador sube una planilla con el padrón o con los ocupantes (RF-02, RF-03). El sistema
reconoce las columnas por su encabezado, valida cada fila y la suma exacta de coeficientes (RN-01), y
carga **todo o nada** en una transacción, informando cada error con su fila. **La importación
registra, no invita**: crea personas y ocupaciones pero no usuarios ni correos; las invitaciones
salen después, a propósito, para que una celda mal no dispare cientos de avisos.

### 4.12 CU-26 — Archivar y restaurar

El administrador elimina un consorcio, espacio o documento y el sistema decide: con historia lo
archiva, sin movimiento lo borra (RN-22); un documento siempre se archiva. Lo archivado se restaura
desde la sección de eliminados. Un consorcio archivado queda en solo lectura por un candado de la
base, y no se archiva con pagos en línea por confirmar, asambleas convocadas o en curso ni actas
esperando firmas.

## 5. Diseño de la interfaz

### 5.1 Principios

Diseño desde el teléfono para el consorcista (RNF-01); una acción principal por pantalla; errores que
dicen qué pasó y qué hacer, sin vocabulario técnico (RNF-10); contraste mínimo de 4,5:1, áreas
táctiles de 44 píxeles y navegación completa por teclado (RNF-11); las dos últimas versiones de los
navegadores mayoritarios (RNF-02); y **todo importe enlaza al comprobante o al detalle que lo
origina** (OBJ-2). Este último no es estético: un importe sin respaldo reproduce la opacidad del
punto 2 que el sistema viene a resolver.

### 5.2 Mapa de navegación

Tras el ingreso, el rol decide la entrada. La administración llega a un panel con consorcios y
unidades, gastos y comprobantes, liquidación, cobranzas, reclamos, reservas, proveedores,
comunicación e indicadores; el consorcista, a su estado de cuenta, expensas y comprobantes, reclamos,
reservas, novedades y documentación.

### 5.3 Pantallas prototipadas

Las seis pantallas del paquete 2.5 (§ 10.2) se validaron con el cliente: el panel de administración y
el de indicadores, con el socio gerente; la carga de gasto (comprobante junto al formulario
precargado) y la ejecución de la liquidación (resumen por rubro, rubros recurrentes faltantes,
verificación de coeficientes y confirmación en dos pasos, porque no se deshace sin rastro, RN-06),
con la responsable de liquidaciones; y el estado de cuenta y el reclamo, con consorcistas.

## 6. Diseño de la lógica de liquidación

Es el componente de mayor riesgo (RT-01). Su flujo es el de CU-03 (§ 4.2): verificar coeficientes y
estado del período; sumar ordinarios y extraordinarios; por cada unidad activa, aplicar el coeficiente
vigente, traer el saldo impago y calcular la mora; verificar la cuadratura; y persistir, auditar y
encolar los documentos en una sola transacción.

### Vencimientos escalonados y cargos por arrastre

Un consorcio puede fijar hasta tres vencimientos con recargo (RN-25). Al emitir, la liquidación los
**congela** y el último pasa a ser el firme. El recargo no se guarda: se **deriva de la fecha**, en
hora argentina, con **una sola cuenta** del monto exigible para la pantalla, el pago en línea y la
imputación.

```mermaid
flowchart LR
    A["Emision"] --> B["Vencimiento 1<br/>base sin recargo"]
    B --> C["Vencimiento 2<br/>base mas recargo"]
    C --> D["Vencimiento firme<br/>base mas recargo mayor"]
    D --> E{"Paso el firme"}
    E -->|Si| F["No se acepta<br/>ningun pago"]
    F --> G["Liquidacion siguiente<br/>arrastra base"]
    G --> H["Suma recargo mayor<br/>una sola vez y mora<br/>una vez por liquidacion"]
```

*Ilustración 13 — Vida de una expensa frente a sus vencimientos.*

Pasado el firme no se acepta ningún pago hasta la liquidación siguiente (RN-26), que arrastra el
saldo base y le suma, desglosados en `InteresLiquidado`, el recargo más alto una sola vez y la mora
una vez por liquidación impaga (la regla de meses acumulados cobraba dos veces el mismo mes). Una
liquidación anterior al escalonado se trata como un solo vencimiento sin recargo. La boleta y la
pantalla de configuración leen la regla corrida un lugar —en la boleta el recargo es del vencimiento
*hasta el cual* se paga; en la configuración, del vencimiento *después del cual* rige— y la
conversión vive en un solo módulo del dominio.

### Decisiones de cálculo

- Aritmética decimal de precisión fija en todo el cálculo: el punto flotante es inaceptable en dinero
  de terceros.
- Redondeo a dos decimales solo al final de cada importe unitario: redondear antes amplifica la
  diferencia.
- La diferencia de redondeo va a la unidad de mayor coeficiente, en un campo propio, auditable y
  explicable.
- El coeficiente aplicado se copia al detalle (RN-02), para reconstruir una liquidación pasada.
- Una diferencia mayor a un centavo por unidad **aborta**: no es redondeo, es un defecto.
- Todo en una transacción, con las filas escritas por lote: la transacción tiene un tope de 5
  segundos y cien altas de a una contra una base remota son cien viajes de red.
- El recargo es derivado, no persistido: un valor guardado quedaría desactualizado con un pago o una
  fecha.

## 7. Diseño de notificaciones y procesos programados

Los avisos acompañan cada hecho que le importa a alguien: liquidación publicada, cambio de estado de
un reclamo, reserva confirmada o rechazada, novedad (RF-14, RF-18); asamblea convocada o cancelada,
poder otorgado o revocado, decisión provisoria a los ausentes y acta a firmar, su recordatorio a los
diez días y el acta firmada (RF-29, RF-30, RF-32, RF-33). Llegan dentro del sistema y por correo, este
último también a propietarios sin cuenta en el caso de la convocatoria.

Ningún envío ni servicio externo corre en el pedido del usuario. **Todo trabajo diferido entra en una
única cola persistente** con reintentos y espera creciente: los avisos por correo, la generación de
los documentos de liquidación, la extracción de comprobantes, la clasificación de reclamos, la
indexación de documentos, la lectura de configuración desde documentos, la redacción del borrador del
acta y la conciliación de pagos en línea. La cola se drena con la navegación y con las tareas
programadas; una falla del correo nunca hace fallar la liquidación, que es lo que importa.

## 8. Diseño del módulo de asistencia automática

### 8.1 Principios de diseño de esta capa

Cuatro restricciones, verificables en las pruebas del punto 15:

1. **Ninguna salida automática impacta en un dato económico sin confirmación humana** (RN-14): el
   gasto solo nace de la confirmación del operador.
2. **Toda respuesta sobre documentación cita su fuente**; sin fuente no hay respuesta. Se prueba con
   preguntas cuya respuesta no está en la documentación.
3. **Degradación elegante**: sin el servicio, ninguna función del negocio se bloquea (RNF-14).
4. **Proveedor reemplazable** sin tocar el negocio (RNF-15). Además, toda salida se valida contra un
   esquema estricto; una malformada equivale a la indisponibilidad del servicio.

### 8.2 Estructura

El dominio define siete interfaces —`ExtractorDocumental`, `ClasificadorTexto`,
`GeneradorVectores`, `GeneradorRespuesta`, `AgenteConversacional`, `RedactorActa` y
`LectorDeConfiguracion`— y la infraestructura implementa **tres por cada una**: la del proveedor
elegido en el punto 14, una determinística para pruebas y una nula para degradación. Esas tres
implementaciones son las que hacen de RNF-14 y RNF-15 propiedades del diseño y no promesas.

### 8.3 Función 1 — Extracción asistida de comprobantes

Recibe la imagen o el PDF, sin datos personales de consorcistas, y devuelve proveedor, CUIT, fecha,
importe, rubro sugerido y confianza por campo (flujo en CU-02, § 4.3). Bajo el umbral de confianza no
se precarga nada. `campos_corregidos` mide la precisión real en producción: si cae por debajo del
70 % durante un mes, la función se desactiva por configuración.

### 8.4 Función 2 — Triage asistido de reclamos

Recibe título y descripción del reclamo con los rubros y proveedores del consorcio, y devuelve rubro,
urgencia, proveedor y horas estimadas. Es **sugerencia, no decisión**: el operador la cambia y el
cambio se registra. Solo sugiere proveedores registrados en el consorcio; sin servicio, el reclamo
nace sin clasificar.

### 8.5 Función 3 — Consulta sobre la documentación del consorcio

```mermaid
flowchart TD
    subgraph IDX["Indexacion, al cargar el documento"]
        D1["Documento cargado"] --> D2["Extraer texto<br/>y numero de pagina"]
        D2 --> D3["Fragmentar con<br/>solapamiento"]
        D3 --> D4["Generar vector<br/>por fragmento"]
        D4 --> D5[("Almacenar en indice<br/>vectorial con el<br/>consorcio de origen")]
    end

    subgraph CON["Consulta"]
        Q1["Pregunta del<br/>consorcista"] --> Q2["Generar vector<br/>de la pregunta"]
        Q2 --> Q3["Recuperar fragmentos<br/>filtrando por consorcio<br/>y por visibilidad"]
        Q3 --> Q4{"Los fragmentos<br/>respaldan una<br/>respuesta"}
        Q4 -->|No| Q5["Responder que no hay<br/>respaldo documental"]
        Q4 -->|Si| Q6["Generar respuesta<br/>fundada en los fragmentos"]
        Q6 --> Q7["Presentar con cita<br/>de documento y pagina"]
    end

    D5 -.-> Q3
```

Se indexan reglamentos, actas y contratos, **nunca datos personales ni de deuda**. El filtro por
consorcio y visibilidad se aplica **en la recuperación, antes de generar**: un consorcista no puede
obtener el reglamento de otro consorcio. Si los fragmentos no sustentan una respuesta, la abstención
la decide el generador, no un corte de similitud, y se registra en `sin_respaldo`; toda respuesta
cita documento y página para que se pueda verificar. Sin servicio, quedan la búsqueda por texto y la
descarga. Es la decisión más importante de la función: sobre obligaciones económicas, una afirmación
sin respaldo es un daño, no una comodidad.

## 9. Módulo de indicadores para la toma de decisiones

> Satisface el **requisito obligatorio** de la cátedra: *"herramientas de análisis de la información
> que asistan a gerentes/administradores en la toma de decisiones (…) un conjunto de indicadores,
> gráficos y/o reportes (…) basadas en datos del sistema"*.

### 9.1 Enfoque

Los indicadores usan **solo datos de la operación del sistema**, sin carga manual ni fuentes externas,
en vistas agregadas refrescadas de madrugada y con gráficos en la aplicación. Una herramienta externa
de inteligencia de negocios no se justifica con menos de 600.000 registros a cinco años (§ 7.5) y
sería un servicio más que operar (§ 5.5). **Cada indicador responde a una decisión**: el que no cambia
ninguna, no se incluye.

### 9.2 Los seis indicadores

| Indicador | Decisión que soporta | Cálculo y alerta |
|---|---|---|
| **I-1** Morosidad por consorcio (RF-22, OBJ-4.1) | Dónde y cuándo gestionar la cobranza | Deuda vencida sobre masa liquidada, en serie mensual contra la meta del 12 %; alerta sobre el 15 % o con 3 puntos de suba en dos meses. La nómina de unidades en mora solo la ven administración y consejo (RN-13) |
| **I-2** Gasto por rubro y desvíos (RF-23, OBJ-4.2) | Qué rubro auditar o renegociar antes de cerrar | Desvío contra el promedio móvil de los doce períodos anteriores del propio consorcio —un valor fijo confundiría inflación con desvío (amenaza A2)—; alerta sobre el 30 % o ante un rubro recurrente sin gasto |
| **I-3** Desempeño por proveedor (RF-24, OBJ-4.3) | A quién contratar para cada trabajo | Costo acumulado, contrataciones, costo promedio y tiempo de resolución; hace medible OS-7 |
| **I-4** Resolución de reclamos (RF-25, OBJ-4.4) | Dónde reforzar el mantenimiento | Mediana y percentil 90 por rubro y urgencia, contra la meta de 72 h —un promedio lo distorsionan pocos casos largos—; hace medible OS-6 |
| **I-5** Carga de la liquidación (OBJ-1) | Si la capacidad liberada se materializa (riesgo RN-01) | Tiempo de apertura a liquidación y gastos cargados con asistencia sin corrección, contra la base de 38 h mensuales (§ 2.7) |
| **I-6** Panel de la cartera (RF-21) | Dónde poner la atención hoy | Liquidación del mes, morosidad contra la meta, reclamos abiertos por urgencia, alertas de gasto y unidades incorporadas en doce meses |

### 9.3 Trazabilidad de los indicadores

| Indicador | Objetivo del punto 3 | Objetivo de la organización del punto 1.2 | Causa del punto 2 que revierte |
|---|---|---|---|
| I-1 Morosidad | OBJ-4.1 | OS-2 | C4.2 |
| I-2 Gasto por rubro | OBJ-4.2 | OS-5 | C4.1 |
| I-3 Proveedores | OBJ-4.3 | **OS-7, antes sin indicador** | C4.3 |
| I-4 Reclamos | OBJ-4.4 | **OS-6, antes sin indicador** | C3, C4.1 |
| I-5 Carga administrativa | OBJ-1 | OS-1, OS-4 | C1 |
| I-6 Panel consolidado | OBJ-4 | Todos | C4 |

Con I-3 e I-4 la organización pasa de 5 a 7 objetivos secundarios medibles, la meta de OBJ-4.

## 10. Matriz de trazabilidad

Cada requerimiento tiene diseño y ningún objetivo queda sin cobertura:

| RF | Objetivo | Entidades principales | Caso de uso | Iteración |
|---|---|---|---|---|
| RF-01 | OBJ-1.2 | Consorcio | CU-01 | 1 |
| RF-02 | OBJ-1.2 | Unidad, CoeficienteHistorico | CU-01, CU-25 | 1 |
| RF-03 | OBJ-5, OBJ-1.3 | Persona, Usuario, Ocupacion, Habilitacion | CU-01, CU-25 | 1 |
| RF-04 | OBJ-1.1, OBJ-4.3 | Gasto, RubroGasto, Proveedor | CU-02 | 1 |
| RF-05 | OBJ-2.1 | Comprobante | CU-02 | 1 |
| RF-06 | OBJ-1.1 | ExtraccionComprobante | CU-13 | 3 |
| RF-07 | OBJ-1 | Periodo, Liquidacion, DetalleLiquidacion | CU-03 | 2 |
| RF-08 | OBJ-1, OBJ-2.2 | DetalleLiquidacion, TramoVencimiento, VencimientoLiquidacion, InteresLiquidado | CU-03, CU-06, CU-23 | 2 |
| RF-09 | OBJ-4.1 | Pago, PagoImputacion | CU-04 | 2 |
| RF-10 | OBJ-2.2 | Gasto, Comprobante | CU-05 | 1 |
| RF-11 | OBJ-3.1 | Reclamo | CU-07 | 3 |
| RF-12 | OBJ-3.2 | SugerenciaReclamo | CU-14 | 3 |
| RF-13 | OBJ-3.1 | ReclamoHistorial | CU-07, CU-08 | 3 |
| RF-14 | OBJ-3.3 | Notificacion | CU-15 | 3 |
| RF-15 | OBJ-5.2 | EspacioComun, SugerenciaConfiguracion | CU-01, CU-24, CU-26 | 3 |
| RF-16 | OBJ-5.2 | Reserva | CU-09 | 3 |
| RF-17 | OBJ-4.3 | Proveedor | CU-01 | 1 |
| RF-18 | OBJ-5.1 | Novedad | CU-12 | 3 |
| RF-19 | OBJ-5.1 | DocumentoConsorcio, SugerenciaConfiguracion | CU-12, CU-24, CU-26 | 3 |
| RF-20 | OBJ-5.3 | FragmentoDocumento, ConsultaDocumental | CU-10 | 3 |
| RF-21 | OBJ-4 | Vistas de indicadores | CU-11 | 3 |
| RF-22 | OBJ-4.1 | `v_morosidad_consorcio` | CU-11 | 3 |
| RF-23 | OBJ-4.2 | `v_gasto_rubro_periodo` | CU-11 | 3 |
| RF-24 | OBJ-4.3 | `v_desempeno_proveedor` | CU-11 | 3 |
| RF-25 | OBJ-4.4 | `v_resolucion_reclamos` | CU-11 | 3 |
| RF-26 | Seguridad | Auditoria | Transversal | 1 |
| RF-27 | OBJ-5.3 | ConversacionAsistente, MensajeAsistente | CU-16 | 3 |
| RF-28 | OBJ-4.1 | IntentoDePago, Pago, PagoImputacion, CredencialPagoAdministradora | CU-17 | 3 |
| RF-29 | OBJ-5 | Asamblea, PuntoAsamblea, OpcionPunto | CU-18 | 3 |
| RF-30 | OBJ-5 | Poder | CU-19 | 3 |
| RF-31 | OBJ-5 | UnidadEnAsamblea, VotoAsamblea | CU-20 | 3 |
| RF-32 | OBJ-5.1 | ActaAsamblea, FirmanteActa, DocumentoConsorcio | CU-21 | 3 |
| RF-33 | OBJ-5 | OposicionDecision | CU-22 | 3 |

### Cobertura de objetivos

Todos los objetivos del punto 3 tienen requerimiento: OBJ-1 (RF-07, RF-08), OBJ-1.1 (RF-04, RF-06),
OBJ-1.2 (RF-01, RF-02), OBJ-1.3 (RF-03, RF-07), OBJ-2.1 (RF-05), OBJ-2.2 (RF-10), OBJ-3.1 (RF-11,
RF-13), OBJ-3.2 (RF-12), OBJ-3.3 (RF-14), OBJ-4.1 (RF-09, RF-22, RF-28), OBJ-4.2 (RF-23), OBJ-4.3
(RF-17, RF-24), OBJ-4.4 (RF-25), OBJ-5 (RF-03, RF-29, RF-30, RF-31, RF-33), OBJ-5.1 (RF-18, RF-19,
RF-32), OBJ-5.2 (RF-15, RF-16) y OBJ-5.3 (RF-20). **Ningún requerimiento del punto 4 quedó sin
diseño.**

## 11. Seguridad del diseño

> Satisface, en su dimensión de diseño, el segundo **requisito obligatorio** de la cátedra sobre
> buenas prácticas de seguridad. Cada control se verifica, con su evidencia, en § 18.3.

### 11.1 Autenticación

Contraseñas derivadas con una función de costo configurable, nunca en texto plano ni con hash simple
(RNF-04); mínimo de 12 caracteres y cotejo contra listas filtradas, sin reglas de composición
arbitrarias; bloqueo temporal progresivo por intentos fallidos; sesión en cookies de solo servidor,
seguras y de misma procedencia, que expira por inactividad y renueva el identificador al ingresar; y
restablecimiento por enlace de un solo uso y vencimiento breve, con un mensaje que no revela si el
correo existe.

### 11.2 Autorización — el control central del sistema

Es RT-04 y el lugar donde el sistema puede fallar peor. El acceso lo da `Habilitacion` (usuario,
consorcio, rol y vigencia, RN-12); **el filtro por consorcio se aplica en la capa de acceso a datos**,
no en cada consulta; la capa de aplicación verifica el rol antes de cada caso de uso, sin importar lo
que muestre la interfaz; la nómina de deudores es solo de administración y consejo (RN-13); en la
consulta documental el filtro va **antes** de generar; y cada entidad expuesta tiene pruebas de acceso
cruzado, parte de la definición de terminado (§ 8.3.4).

### 11.3 Validación de entrada y protección de datos

Consultas parametrizadas exclusivamente; escapado por defecto y política de seguridad de contenido
restrictiva; testigo por formulario y cookies de misma procedencia contra la falsificación de
peticiones; archivos validados por contenido y no por extensión, con límite de tamaño, fuera del
alcance de ejecución y entregados por enlaces firmados de vencimiento corto; verificación de
pertenencia al consorcio en cada acceso a un objeto; esquemas de validación en el límite de
confianza, donde la validación del cliente es comodidad y la del servidor la que cuenta; y salidas de
servicios externos validadas contra esquema.

### 11.4 Protección de la información

Cifrado en tránsito obligatorio, con transporte estricto (RNF-05), y en reposo, provisto por la
plataforma. A los servicios externos solo van el comprobante, el texto del reclamo, la documentación
reglamentaria, agregados de asambleas y lecturas del asistente proyectadas y saneadas (unidades,
estados, fechas e importes): **nunca nombres de personas físicas, correos, teléfonos, documentos,
nóminas de usuarios ni enlaces firmados**. Respaldos diarios con 30 días de retención y restauración
probada; datos económicos, documentación y bitácora conservados diez años (CCyC art. 328, RN-22), con
la dirección IP anonimizada a los 24 meses (Ley 25.326, RNF-13); y exportación completa en formato
abierto (§ 6.4.5).

### 11.5 Auditoría

Toda operación sobre un dato económico, los accesos a datos sensibles (RN-15) y las altas, bajas,
archivados y restauraciones de consorcios, espacios y documentos (RN-22) se registran —usuario,
acción, entidad, estado anterior y posterior, origen y momento— por disparadores de base de datos, en
una tabla de solo agregado sin permisos de modificación ni borrado para la aplicación (RNF-12).

### 11.6 Verificación externa

La auditoría de seguridad de § 6.1.2 cubre, en este orden, el aislamiento entre consorcios y entre
administradoras, la autenticación y las sesiones, los archivos cargados, la autorización en cada caso
de uso —sobre todo los datos de deuda— y las diez categorías de riesgo más frecuentes en aplicaciones
web (OWASP Foundation, 2021b). Un hallazgo de severidad alta bloquea la puesta en producción (§ 10.7).
