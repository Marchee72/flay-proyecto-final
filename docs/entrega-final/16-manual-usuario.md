# 16. Elaboración de los manuales de usuario

> **Requisito de la cátedra (Última entrega, punto 16):** *"Elaboración de los manuales de usuario."*

Hay un manual por rol, escrito como tareas: qué se quiere hacer, dónde y qué se ve al terminar. Los
nombres en **negrita** son los de las pantallas y los botones. El administrador gestiona; el consejo
de propietarios carga, cobra y atiende; el consorcista consulta, paga, reclama y vota. El sistema no
tiene un rol «operador»: lo cumple un administrador acotado a un consorcio. Cierra el punto una guía
rápida para la cartelera del edificio.

## 16.2 Manual del Administrador

### 16.2.1 Ingreso al sistema, sesión y cambio de contraseña inicial

1. Abra la dirección del sistema (§ 13.5) e ingrese su **correo** y su **contraseña**. La primera
   cuenta la crea la instalación con una clave provisoria; el sistema pide cambiarla en el primer
   ingreso. Cada persona que se suma después elige la suya desde un enlace de invitación.
2. La contraseña tiene al menos **12 caracteres**. Nadie más la conoce: el sistema guarda solo una
   derivación irreversible.
3. Varios intentos fallidos bloquean el ingreso un tiempo. Si la olvidó, use **¿Olvidaste tu
   contraseña?**: llega un enlace de un solo uso.
4. Al terminar, sobre todo en una computadora compartida, use **Cerrar sesión**.

#### Cómo se recorre el sistema: primero el consorcio

Todo se hace **parado en un consorcio**. Con un solo edificio, el sistema abre su **Resumen**; con
varios, la lista **Consorcios**, con el último período liquidado, la morosidad, los reclamos y los
desvíos de cada uno. El **Resumen** muestra el período abierto y su vencimiento, gastos, morosidad,
reclamos, últimos movimientos y contactos, con los atajos **Cargar gasto**, **Registrar pago** y
**Liquidar**. El menú lateral agrupa las secciones en **Dinero**, **Convivencia**, **Análisis** y
**Administración**, y **Cambiar de consorcio** salta a otro edificio sin perder la sección. La
**Bandeja** de la barra superior junta lo pendiente de todos: reclamos sin resolver, períodos sin
liquidar, documentos y avisos sin enviar.

El **asistente** responde preguntas y hace tareas en lenguaje natural («¿quién debe más de dos
expensas?», «registrá un pago de la 3B»), dentro de lo que su rol ya permite. Antes de escribir algo
muestra qué va a hacer y espera su confirmación. En la vista de todos los consorcios lee de todos y
escribe solo en el consorcio que usted nombre.

### 16.2.2 Alta y administración del consorcio: datos, unidades y coeficientes

1. En **Consorcios**, presione **Nuevo consorcio** y cargue la administradora, el nombre, la
   dirección, la localidad y el CUIT.
2. Cargue el **padrón** completo de una vez: designación, tipo (departamento, cochera, local o
   baulera) y coeficiente con hasta ocho decimales. Puede pegarlo desde una planilla o generarlo por
   pisos y letras. **Los coeficientes tienen que sumar exactamente 100 %** (RN-01): mientras no
   cierren, la pantalla muestra la diferencia exacta y no deja seguir. Si sobra o falta un residuo
   chico, la pantalla ofrece cerrarlo en la unidad de mayor coeficiente.
3. Revise el resumen y confirme: el consorcio y su padrón nacen juntos o no nacen.

**Importar el padrón desde una planilla.** Mientras el consorcio no tenga unidades, en **Unidades**
→ **Importar desde archivo**: baje la plantilla, complete una unidad por fila (y, si quiere, su
propietario), presione **Revisar** para ver la vista previa y después **Confirmar**. Es **todo o
nada**: con un solo error no se carga ninguna fila, y la pantalla los lista todos con su número de
fila. Importar registra a los propietarios, pero **no les da acceso ni les manda correo**.

**Cambiar el padrón.** En **Unidades**, edite coeficientes, agregue unidades o déles de baja, con la
fecha desde la que rige; la suma tiene que seguir dando 100 %. Una unidad dada de baja conserva su
historia. Las liquidaciones ya emitidas conservan los coeficientes con
los que salieron (RN-02).

#### Eliminar, archivar y restaurar un consorcio (RN-22)

**Eliminar**, en el resumen, avisa antes de actuar qué va a pasar: sin ningún movimiento, el consorcio
se **borra**; con historia, se **archiva**, se cancelan y avisan sus reservas futuras y queda **en solo
lectura** para todos. No se puede archivar con un pago en línea sin resolver, una asamblea convocada o
en curso, o un acta esperando firmas. Los archivados aparecen en **Archivados** al pie de
**Consorcios**, desde donde se **restauran**.

### 16.2.3 Gestión de personas y otorgamiento de accesos

Una **persona** es alguien con nombre y contacto; una **ocupación**, su vínculo de propietario o
inquilino con una unidad; un **usuario**, su acceso al sistema.

- **Alquileres.** En **Unidades** (o el propietario, en **Mis unidades**): **Asignar inquilino** con
  nombre, correo y fechas; **Terminar alquiler** con el último día. Dos inquilinos no pueden
  superponerse en una unidad (RN-09). El acceso del consorcista sigue a sus ocupaciones y se cierra
  cuando termina la última (RN-24); el inquilino ve las expensas desde su ingreso (RN-23).
- **Importar ocupantes.** En **Usuarios** → **Importar ocupantes**, con la misma mecánica que el
  padrón: plantilla, **Revisar**, **Confirmar**, todo o nada. Subir dos veces el mismo archivo no
  duplica. Tampoco da acceso.
- **Invitar.** En **Usuarios** → **Invitar persona**: nombre, correo y rol (**Consorcista**,
  **Consejo** o **Administrador**). La persona recibe un enlace para elegir su contraseña; usted nunca
  la elige. Si el enlace vence, **Reenviar**. Debajo, **Registrados sin acceso** lista a quienes
  vinieron de una importación: **Invitar** de a uno o **Invitar a todos los que tienen correo**. Con
  muchos, el lote avanza por tandas: si quedan personas, el aviso pide volver a presionar.

### 16.2.4 Administración de rubros y proveedores

Los **rubros** vienen cargados (servicios públicos, abonos, mantenimiento, gastos bancarios, seguros,
sueldos y honorarios) y cada uno dice si su gasto es ordinario o extraordinario. Los **proveedores**
se dan de alta en **Proveedores** con razón social, CUIT, rubro habitual y contacto, o al confirmar una
factura de alguien que todavía no está cargado.

### 16.2.5 Proceso exhaustivo de liquidación mensual de expensas

1. **El período se abre solo** con el primer gasto que se le imputa. Mientras está abierto, revise en
   **Gastos** que esté todo; el sistema advierte si falta un rubro que se paga todos los meses.
2. En **Períodos**, **Cerrar período**. Desde ahí no se pueden agregar ni cambiar gastos de ese mes
   (RN-03).
3. **Liquidar expensas**: la pantalla muestra los gastos y el total; al confirmar, el sistema reparte
   ordinarios y extraordinarios por coeficiente, suma la deuda anterior con sus recargos y mora, y
   verifica que la suma de las unidades dé exactamente el total. La diferencia de redondeo va a la
   unidad de mayor coeficiente, a la vista. Si algo no cierra, **no se emite nada** y la pantalla dice
   qué revisar.
4. Las expensas de cada unidad se generan en segundo plano, con una barra de progreso que avanza sola
   mientras la pantalla está abierta. Si alguna falla, la **Bandeja** permite reintentarla; la
   liquidación ya emitida no se afecta. Los consorcistas reciben el aviso.
5. **Si hubo un error**, **Anular liquidación** sobre la **última** vigente: queda registrada como
   anulada, el período se reabre para corregir y se vuelve a liquidar (RN-06). Un error en un mes
   anterior se corrige con un ajuste en el período siguiente.

### 16.2.6 Registro de cobranzas e imputación automática de pagos

1. En **Pagos** → **Registrar un pago**: unidad, importe, fecha, medio (transferencia, depósito,
   cheque o efectivo) y referencia.
2. El sistema imputa el pago **a lo más viejo primero** y, en cada liquidación, primero el recargo y
   la mora y después el capital (RN-08). Un excedente queda como **saldo a favor** para la próxima
   expensa.
3. Pasado el vencimiento en firme no se acepta ningún pago hasta la liquidación siguiente (RN-26).

**Pago en línea.** En **Pagos** → **Configurar pasarela**, cargue las credenciales de la pasarela de
la administradora. Se guardan cifradas y la pantalla muestra solo sus últimos cuatro caracteres.

### 16.2.7 Gestión de reclamos y asignación a proveedores de mantenimiento

En **Reclamos**, filtre por estado o urgencia y abra uno. Si el sistema lo clasificó, la tarjeta
**Sugerencia automática** propone rubro, urgencia y proveedor: **Aplicar** la usa, y nada cambia hasta
que usted decide. Para pasar a **Asignado** hace falta un responsable (RN-11); después, **En curso**,
**Resuelto** y **Cerrado**, cada paso con su comentario. El vecino recibe un aviso en cada cambio y ve
el historial completo.

### 16.2.8 Administración de espacios comunes y reservas

1. En **Espacios comunes** → **Nuevo espacio común**: nombre, capacidad, anticipación mínima y máxima,
   duración máxima, reservas por mes y unidad y, si corresponde, horario de uso y si la deuda impide
   reservar.
2. El sistema rechaza solo, diciendo qué regla falla, cualquier reserva que no cumpla, y la base de
   datos impide que dos se superpongan (RN-10).
3. **Eliminar** un espacio sin reservas lo borra; con reservas, lo archiva y cancela las futuras. Se
   restaura desde **Eliminados**.

### 16.2.9 Publicación de novedades y archivo documental

- **Novedades** → **Nueva novedad**: título, texto y, si debe quedar arriba, **Fijar**. Al publicarla
  avisa a los consorcistas.
- **Documentación** → **Cargar documento**: el archivo, su tipo (reglamento, acta, contrato, póliza…)
  y su visibilidad (para todos o solo administración y consejo). Al subirlo se prepara en segundo
  plano para la consulta en lenguaje natural. **Eliminar** un documento siempre lo archiva y conserva
  el archivo; se restaura desde **Eliminados**. El acta firmada de una asamblea no se elimina.
- **Buscar configuración**, en un reglamento, acta o contrato, lee lo que el documento fija sobre la
  configuración del consorcio, por ejemplo los espacios comunes y sus horarios. Las propuestas se
  revisan juntas en **Documentación** → **Sugerencias**: **Aplicar** o **Descartar** cada una. Nada
  cambia hasta que usted aplica (RN-14).

### 16.2.10 Panel de indicadores de gestión y analítica de cartera

**Indicadores** muestra, del consorcio seleccionado, los seis indicadores de § 12.9: morosidad contra
la meta del 12 %, gasto por rubro con sus desvíos, desempeño de proveedores, tiempo de resolución de
reclamos contra 72 h, carga administrativa de la liquidación y el tablero del consorcio. Cada gráfico
lleva debajo la tabla con sus números. Las alertas (morosidad sobre el 15 %, desvío de gasto sobre el
30 %) aparecen también en el resumen y en la lista de consorcios. Solo la administración y el consejo
ven qué unidades deben (RN-13).

### 16.2.11 Exportación de datos en formato abierto CSV

En **Gastos**, **Períodos** o **Pagos**, el enlace de exportación descarga gastos, liquidaciones o pagos del
consorcio en un archivo que abre cualquier planilla, con los importes exactos. Es la garantía de que
los datos del consorcio nunca quedan cautivos (§ 5.5.4).

### 16.2.12 Configuración de vencimientos escalonados, mora e instrucciones de pago

1. En **Vencimientos**, cargue hasta dos vencimientos con recargo: el **día del mes** y el **recargo**
   que rige después de ese día.
2. Cargue el día del **vencimiento en firme**, después del cual la expensa vence, y la **tasa de mora
   mensual**, que tiene que ser mayor que el recargo más alto.
3. **Guardar**. Cada campo avisa su error mientras se escribe. La regla vale para las liquidaciones
   que se emitan desde entonces.

En la misma pantalla, las **instrucciones de pago** (alias, CBU, horario) que el consorcista ve en su
expensa.

### 16.2.13 Alta de administradoras

Solo el superadministrador de la plataforma ve **Administradoras**: allí da de alta una con su razón
social y su CUIT, que se valida por el dígito verificador, y queda disponible para crear consorcios.

## 16.3 Manual del Consejo de Propietarios

El consejo, y la administración cuando trabaja como operadora, carga los gastos, registra las
cobranzas, atiende los reclamos y conduce las asambleas.

### 16.3.1 Carga de gastos y digitalización de comprobantes

**Con asistencia.** En **Gastos** → **Carga asistida**, suba el PDF o la foto.
Puede seguir subiendo otros: cada uno pasa a **Para revisar** cuando el sistema terminó de leerlo,
habitualmente en segundos. Al abrirlo, el comprobante aparece junto al formulario precargado (mes,
rubro, proveedor, importe, fecha), cada campo marcado **«Precargado: revisar antes de confirmar»**.
Corrija lo que haga falta y presione **Registrar gasto**: **el gasto existe recién ahí** (RN-14).

**A mano.** Si el servicio no está o la imagen es mala, la pantalla lo dice, el comprobante queda
guardado y el formulario aparece vacío para completarlo mirándolo. También se puede cargar un gasto
directamente en **Gastos** → **Nuevo gasto**, eligiendo el mes.

**Ordinario o extraordinario.** El rubro lo sugiere, pero se puede cambiar en el gasto: ordinario es
el funcionamiento corriente del edificio, a cargo de quien lo ocupa; extraordinario, lo que mejora o
preserva el inmueble, a cargo del propietario (RN-04, RN-05).

Un gasto de un período abierto se puede editar o dar de baja; uno de un período cerrado o liquidado,
no.

### 16.3.2 Registro de cobranzas y emisión de recibos digitales

Con el comprobante de la transferencia a la vista, **Pagos** → **Registrar un pago**, como en
§ 16.2.6. El estado de cuenta de la unidad se actualiza en el momento.

### 16.3.3 Triage y atención de reclamos con asistencia de IA

Como en § 16.2.7: la sugerencia propone rubro, urgencia, proveedor y horas estimadas; **Aplicar** la
usa y **Descartar** la ignora. Lo que usted decide queda registrado, y eso mide qué tan buena es la
sugerencia.

### 16.3.4 Aprobación y seguimiento de reservas de espacios comunes

**Reservas** muestra la agenda de los próximos días con la unidad de cada turno, sin nombres. Si un
vecino lo pide, **Cancelar** libera el turno y le avisa. Las reservas con depósito quedan
pendientes hasta que la administración confirma que lo recibió.

### 16.3.5 Publicación de avisos y novedades cotidianas

**Novedades** → **Nueva novedad**, con un aviso breve y claro, por ejemplo: «Fumigación de espacios
comunes el jueves a las 10. Por favor, no dejen mascotas en los pasillos».

### 16.3.6 Convocar y conducir una asamblea de propietarios

La asamblea es presencial y el sistema acompaña desde el teléfono de cada presente.

**Convocar.** **Asambleas** → **Nueva asamblea**: tipo, fecha y hora de la primera convocatoria (la
segunda es media hora después), lugar y el orden del día, punto por punto, cada uno con su forma de
votarse (por sí o por no con la mayoría que exige, o entre opciones). **Convocar** fija el orden del
día (RN-18) y avisa a los propietarios, con el enlace para agendarla. Un poder en papel se registra en
**Poderes**.

**El día de la reunión.**

1. **Abrir la asamblea** a la hora de la primera convocatoria. Cada presente toca **Estoy presente**
   en su teléfono; a quien no puede, lo acredita quien dirige.
2. Designar presidente y secretario y **Constituir**, que verifica el quórum: más de la mitad de los
   coeficientes en primera convocatoria; los presentes, media hora después.
3. Abrir cada punto en orden. Los presentes votan desde el teléfono y el conteo se ve en vivo, por
   unidades y por coeficientes; quien dirige carga el voto de quien no tiene teléfono. El voto se puede
   cambiar hasta cerrar el punto (RN-17).
4. Cerrar cada punto fija su resultado. Tratado todo, **Finalizar la asamblea**. Si quien dirige se
   desconecta, otro miembro del consejo usa **Tomar la dirección**.

**El acta.** El sistema propone un borrador con ayuda de IA, que el secretario revisa y corrige en
**Acta**; sin ese resumen guardado por una persona el acta no se envía. Quien dirigió elige a los dos
propietarios que firman con el presidente y el secretario y presiona **Enviar a firmar**: el texto
queda fijo. Cada firmante firma con su contraseña; con las cuatro firmas, el acta queda en
**Documentación**. A los diez días sin todas las firmas el sistema lo recuerda.

## 16.4 Manual del Consorcista

Flay es la plataforma de tu consorcio. Funciona en el navegador del teléfono o de la computadora, sin
instalar nada.

### 16.4.1 Cómo ingresar por primera vez y activar tu cuenta

1. La administración te manda una invitación por correo. Si no la ves, revisá la carpeta de correo no
   deseado.
2. Abrí el enlace del correo: es de un solo uso y vence a las 72 horas; si venció, pedile
   a la administración que te lo reenvíe.
3. Elegí una contraseña de al menos 12 caracteres (una frase que recuerdes sirve) y repetila. Nadie
   más la conoce, ni la administración.
4. Desde entonces entrás con tu correo y tu contraseña.

### 16.4.2 Cómo ver y descargar tu liquidación de expensas mensual

En **Expensas** están las liquidaciones de tu unidad, con su vencimiento y lo que hay que pagar hoy.
Al abrir una ves el detalle —ordinarias, extraordinarias, deuda anterior, recargo y mora— y
**Descargar la expensa** baja el PDF. Si sos inquilino, ves desde el mes en que entraste; el
propietario ve toda la historia.

### 16.4.3 Cómo auditar los comprobantes de gastos del edificio

En **Gastos** elegí el mes: aparece cada gasto con proveedor, rubro, fecha e importe. Abrí uno para
ver o descargar su factura. No hace falta ir a la administración a pedirla.

### 16.4.4 Cómo consultar tu estado de cuenta corriente

En **Pagos** ves lo que tenés que pagar, tu saldo a favor si pagaste de más y cada cargo y pago con su
fecha. Nadie ve tu deuda salvo la administración y el consejo, y vos no ves la de tus vecinos: del
edificio solo se muestra el total (RN-13).

### 16.4.5 Cómo pagar tus expensas en línea (Mercado Pago / Checkout Pro)

1. Abrí la **última** expensa de tu unidad. Pagarla cancela también lo que arrastra de meses
   anteriores. El importe lo calcula el sistema y no se puede editar.
2. Tocá **Pagar**, con el importe a la vista (aparece si la administración lo habilitó), y pagá en la pasarela
   con el medio que prefieras. Flay nunca ve los datos de tu tarjeta.
3. Al volver, el pago aparece acreditado e imputado. Si la pasarela demora, la pantalla dice
   «Estamos verificando tu pago…» y lo confirma sola apenas llega.

Pasado el último vencimiento la expensa ya no se puede pagar, ni en línea ni en la administración: se
paga con la liquidación siguiente, que suma el recargo y la mora. Para pagar por otro medio, la
expensa muestra las instrucciones de la administración.

### 16.4.6 Cómo hacer un reclamo y seguir su estado en tiempo real

En **Reclamos** → **Nuevo reclamo**, contá qué pasa, dónde (tu unidad o un área común) y desde cuándo,
y tocá **Enviar reclamo**. Después ves su estado (abierto, asignado, en curso, resuelto, cerrado) y
el historial con cada avance, y te llega un aviso en cada cambio.

### 16.4.7 Cómo reservar un espacio común (SUM, quincho, parrilla)

En **Reservas**, elegí el espacio, mirá la agenda y tocá **Reservar**: fecha, horario y cantidad de
personas. Si algo no cumple el reglamento, la pantalla te dice qué regla y qué valor se admite. Si el
consorcio lo exige, una unidad con deuda vencida no puede reservar. Podés cancelar tu reserva desde la
misma pantalla.

### 16.4.8 Cómo consultar el reglamento del edificio con inteligencia artificial

En **Documentación** → **Preguntarle a la documentación**, escribí tu pregunta con tus palabras
(«¿hasta qué hora se puede usar el SUM?»). La respuesta cita el documento y el fragmento de donde sale,
para que lo puedas verificar. Si no está en la documentación, te lo dice: «No lo encontramos en la
documentación cargada». Nunca inventa.

### 16.4.9 Gestión de datos personales y preferencias de notificación

Si olvidaste la contraseña, usá **¿Olvidaste tu contraseña?** en la pantalla de ingreso y te llega un
enlace de un solo uso. Para corregir tus datos de contacto, pedíselo a la administración. Tus datos
personales no se comparten con los servicios de inteligencia artificial del sistema (RNF-13).

### 16.4.10 Cómo participar de una asamblea

1. **La convocatoria** te llega con fecha, lugar y orden del día, y con un botón para agendarla.
2. **Si no podés ir**, en la asamblea tocá **Poderes** y elegí quién vota por tu unidad. Vale solo
   para esa asamblea y lo podés revocar hasta que empiece.
3. **En la reunión**, tocá **Estoy presente**. Cuando se abre un punto aparece en tu pantalla: votá por
   cada unidad que representás. Podés cambiar el voto hasta que se cierre el punto. Si tu unidad debe
   más expensas de las que admite el consorcio, figura sin voto.
4. **Si te toca firmar el acta**, te llega el aviso: revisala y firmala con tu contraseña.
5. **Si estuviste ausente** y una decisión quedó *provisoria*, tenés quince días para **Oponerte**
   desde la asamblea; si no, queda firme.

## 16.5 Guía Rápida de una carilla (Formato cartelera física)

Para imprimir en A4 y colgar en el hall de cada edificio:

> **Tu consorcio, en Flay**
>
> **Entrar.** Desde el navegador del teléfono o la computadora, con tu correo y tu contraseña. El
> primer acceso llega por invitación de la administración; si la perdiste, pedila de nuevo.
>
> **Expensas y pagos.** En **Expensas**, tu liquidación en PDF; en **Pagos**, tu estado de cuenta.
> Podés pagar en línea la última expensa antes del vencimiento.
>
> **Transparencia.** En **Gastos**, todas las facturas del edificio, mes por mes.
>
> **Reclamos y reservas.** En **Reclamos**, informá un desperfecto y seguí su arreglo. En
> **Reservas**, pedí el SUM o la parrilla; el sistema te dice si algo no cumple el reglamento.
>
> **El reglamento, a una pregunta.** En **Documentación**, preguntá con tus palabras y la respuesta
> cita el artículo.
>
> **Administración:** Grupo Delta S.R.L. — los teléfonos y el horario de atención, en la sección
> Novedades.
