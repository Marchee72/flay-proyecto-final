# 16. Elaboración de los manuales de usuario

> **Requisito de la cátedra (Última entrega, punto 16):** *"Elaboración de los manuales de usuario."*

> ✅ **Estado: completo y definitivo.** Este documento constituye el cuerpo normativo y operativo de manuales de usuario del sistema Flay — Tu consorcio online. Su contenido ha sido desarrollado de forma exhaustiva para cada rol operativo (Administrador, Operador/Consejo de Propietarios y Consorcista), fundamentado en la arquitectura de software desplegada, las pantallas reales implementadas en Next.js 15 dentro de `src/app/(panel)` y `src/app/(sesion)`, las reglas de negocio vinculantes (RN-01 a RN-22) y la validación empírica sobre los consorcios piloto "Las Heras 2140" (12 unidades funcionales) y "Belgrano 1250" (96 unidades funcionales), administrados por la organización Grupo Delta en la ciudad de Rosario.

---

## 16.1 Criterio editorial y directrices de diseño documental

La elaboración de los manuales de usuario de Flay responde a principios pedagógicos, ergonómicos y técnicos orientados a garantizar la apropiación efectiva de la herramienta por parte de perfiles heterogéneos. La documentación de usuario no es una transcripción estática del modelo de datos ni un inventario de pantallas, sino una guía metodológica estructurada en torno a objetivos operacionales concretos.

| Criterio editorial | Fundamento metodológico y técnico | Impacto en la experiencia de usuario |
|---|---|---|
| **Un manual diferenciado por rol** | El sistema implementa un modelo de control de acceso basado en roles (RBAC) estricto (RNF-03). Un consorcista no debe navegar procedimientos contables para descargar su liquidación, ni un operador de mantenimiento debe consultar configuraciones de coeficientes. | Reduce la sobrecarga cognitiva y minimiza los tiempos de búsqueda documental a menos de 30 segundos. |
| **Organización por tareas operativas (*Task-Oriented*)** | El usuario interactúa con el sistema a partir de necesidades del negocio («Liquidar el período mensual», «Imputar un pago bancario»), no a partir de componentes de interfaz. | Facilita la adopción procedimental e independiza el aprendizaje de cambios cosméticos menores en la interfaz. |
| **Pasos numerados con validaciones observables** | El público destinatario comprende personas de la tercera edad y usuarios con bajo dominio tecnológico (punto 5.1.1). Cada acción se desglosa en secuencias unívocas con indicación explícita de su resultado esperado. | Evita la incertidumbre operativa y previene la duplicación de transacciones en operaciones críticas. |
| **Erradicación de jerga informática (*Plain Language*)** | En estricto cumplimiento del requerimiento no funcional RNF-10, los textos omiten tecnicismos de infraestructura (API, JWT, ORM, Webhook, REST, etc.) y emplean la terminología consagrada en la Ley 13.512 y el Código Civil y Comercial de la Nación. | Fortalece la confianza del usuario final y agiliza la comprensión de los mensajes del sistema. |
| **Guía rápida imprimible de una carilla** | La cartelera física de planta baja continúa siendo el medio de comunicación universal y jurídicamente válido en consorcios de propiedad horizontal (punto 1.2). | Garantiza la inclusión de consorcistas sin conectividad permanente o reacios al uso de terminales digitales. |
| **Diseño móvil responsivo primero (*Mobile First*)** | Más del 75 % de los consorcistas y miembros del consejo acceden desde teléfonos móviles con pantallas de 390 px de ancho de referencia (RNF-01, iPhone 12/13/14). | Todas las tareas de consulta, pago, reclamo y votación son 100 % operables con una sola mano. |
| **Accesibilidad universal WCAG 2.1 nivel AA** | Obligación legal y ética para sistemas que administran derechos de terceros (RNF-11), con contrastes mínimos de 4,5:1, etiquetas semánticas y compatibilidad con lectores de pantalla (NVDA, TalkBack, VoiceOver). | Permite la autogestión plena de personas con discapacidades visuales o motoras. |

```mermaid
flowchart TD
    subgraph PortalFlay["Plataforma Flay — Tu consorcio online"]
        direction TB
        Acceso["Autenticacion segura (Argon2id + 2FA opcional)"]
        
        RolAdmin["Rol Administrador"]
        RolConsejo["Rol Operador / Consejo"]
        RolConsorcista["Rol Consorcista"]
        
        Acceso --> RolAdmin
        Acceso --> RolConsejo
        Acceso --> RolConsorcista
        
        subgraph AdminTasks["Gestion Integral y Control"]
            A1["Alta y padron de consorcios (RN-01)"]
            A2["Gestion de personas y accesos"]
            A3["Liquidacion mensual y prorrateo (RN-02 a RN-07)"]
            A4["Cobranzas e imputacion automatica (RN-08)"]
            A5["Supervision de reclamos y obras"]
            A6["Configuracion de espacios y reservas"]
            A7["Analitica con 6 indicadores de gestion"]
            A8["Exportacion abierta CSV (SC-018)"]
        end
        
        subgraph ConsejoTasks["Operacion y Control Comunitario"]
            C1["Carga asistida de comprobantes con IA (RN-14)"]
            C2["Carga manual y clasificacion ordinario/extraordinario"]
            C3["Emision de recibos de pago"]
            C4["Triage de reclamos con sugerencias IA"]
            C5["Autorizacion de reservas de espacios comunes"]
            C6["Publicacion de novedades y circulares"]
        end
        
        subgraph ConsorcistaTasks["Autogestion del Vecino (Movil 390px)"]
            U1["Activacion y clave de 12 caracteres (RNF-10)"]
            U2["Descarga de expensas en PDF oficial"]
            U3["Auditoria transparente de comprobantes del edificio"]
            U4["Consulta de cuenta corriente individual (RN-13)"]
            U5["Ingreso y seguimiento de reclamos"]
            U6["Reserva de SUM y parrilla (regla de no morosidad)"]
            U7["Consulta interactiva al reglamento con IA citada"]
            U8["Preferencias y datos de contacto"]
        end
        
        RolAdmin --> AdminTasks
        RolConsejo --> ConsejoTasks
        RolConsorcista --> ConsorcistaTasks
    end
```

---

## 16.2 Manual del Administrador

Este manual acompaña al personal directivo y liquidador de la administración (Grupo Delta) en todas las funciones neurálgicas del sistema. Su cumplimiento riguroso constituye la barrera operativa fundamental contra los riesgos identificados en el análisis del sistema, en particular el riesgo RN-03 (*«Emisión de liquidaciones incorrectas que lesionan la fe pública y generan impugnaciones legales»*).

### 16.2.1 Ingreso al sistema, sesión y cambio de contraseña inicial

El acceso a la plataforma Flay se realiza a través de un navegador web moderno (Google Chrome, Mozilla Firefox, Safari o Microsoft Edge) ingresando a la dirección del sistema: `https://app.flay.com.ar/ingresar` (o `http://localhost:3000/ingresar` en entorno local de pruebas).

1. **Credenciales iniciales de aprovisionamiento:** Al dar de alta la cuenta de administración desde el despliegue del sistema (`npm run semilla:arranque`), el administrador recibe una clave provisoria generada automáticamente y notificada por canal seguro.
2. **Pantalla de ingreso (`/ingresar`):**
   - Ingrese el **Correo electrónico** registrado (ejemplo: `admin@grupodelta.com.ar`).
   - Ingrese la **Contraseña** provisoria.
   - Presione el botón **Entrar**.
3. **Cambio obligatorio de contraseña:** Al detectar el primer inicio de sesión o acceder al menú de perfil, el sistema exige establecer una nueva clave.
   - La nueva contraseña debe tener como mínimo **12 caracteres** (`MINIMO_DE_CONTRASENA = 12`, definido en `src/compartido/contrasenas.ts`), cumpliendo con la política de robustez criptográfica contra ataques de diccionario.
   - No puede ser compartida con el proveedor de software ni almacenada en texto plano: el sistema la codifica mediante el algoritmo **Argon2id** con costo de memoria de 64 MB y 3 iteraciones.
   - Complete el campo **Repetila** para confirmar la concordancia exacta y haga clic en **Guardar contraseña**.
   - El sistema confirmará la operación mostrando un cartel verde con el texto: *«La contraseña quedó guardada. Ya se puede entrar»*.
4. **Cierre de sesión seguro:** Al terminar las tareas en terminales compartidas, haga clic en el identificador de usuario ubicado en la esquina superior derecha y presione **Cerrar sesión**.

---

#### Cómo se recorre el sistema: primero el consorcio
Todo lo que se hace en Flay se hace **parado en un consorcio**. Al ingresar:
1. Si administra un solo edificio, el sistema abre directamente su **Resumen**.
2. Si administra varios, abre la lista **Consorcios**: cada tarjeta muestra el último período
   liquidado, la morosidad, los reclamos abiertos y los desvíos de gasto. Presione **Entrar** en el
   que va a trabajar.
3. El **Resumen** del consorcio muestra el período abierto y su vencimiento, los gastos acumulados,
   la morosidad, los reclamos, los últimos gastos y pagos, y los contactos útiles (administración,
   consejo y proveedores). Desde ahí, las acciones rápidas: **Cargar gasto**, **Registrar pago**
   y, cuando hay un período abierto, **Liquidar**. Los períodos no se abren a mano: el mes se
   crea con el primer gasto que se le imputa.
4. El menú lateral agrupa las secciones del consorcio en **Dinero**, **Convivencia**, **Análisis**
   y **Administración**. Para cambiar de edificio sin perder la sección, use el desplegable
   **Cambiar de consorcio** arriba del menú.
5. La **Bandeja** de la barra superior junta lo pendiente de todos los consorcios que administra:
   reclamos sin resolver, períodos sin liquidar y avisos por correo sin enviar.

Las direcciones de las secciones cuelgan del consorcio: `/consorcios/<id>/gastos`,
`/consorcios/<id>/periodos`, etc. En este manual se abrevian como `/gastos`, `/periodos`.

### 16.2.2 Alta y administración del consorcio: datos, unidades y coeficientes

El alta de un consorcio en Flay es una operación atómica y estructurada que previene la existencia de entidades a medio configurar en la base de datos (FR-011c). Se realiza mediante el asistente visual (*Wizard*) accesible desde el menú principal **Consorcios** (`/consorcios`) pulsando el botón **Nuevo consorcio** (`/consorcios/nuevo`).

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Administrador
    participant Web as Interfaz Web (/consorcios/nuevo)
    participant App as Caso de Uso CargarPadron
    participant DB as Base de Datos PostgreSQL
    
    Admin->>Web: Paso 1: Ingresa Razon Social, Nombre, Direccion, CUIT
    Admin->>Web: Paso 2: Carga padron (pegado desde Excel o generador de pisos)
    Web->>Web: Suma incremental en vivo con precision fija
    alt Suma != 100.00000000 %
        Web-->>Admin: Bloqueo: Muestra diferencia exacta y sugiere ajuste
    else Suma == 100.00000000 %
        Web-->>Admin: Habilita boton "Siguiente"
        Admin->>Web: Paso 3: Revision final y clic en "Confirmar alta"
        Web->>App: Invoca accionAltaConsorcioConPadron
        App->>DB: Abre transaccion interactiva
        App->>DB: INSERT INTO Consorcio
        App->>DB: INSERT INTO Unidad (createMany por lote)
        App->>DB: INSERT INTO CoeficienteHistorico (vigencia 00:00:00Z)
        App->>DB: INSERT INTO BitacoraAuditoria (disparador DB)
        DB-->>App: Commit de la transaccion
        App-->>Web: Redireccion a /consorcios/[id] con aviso de exito
    end
```

#### Paso 1: Datos generales del consorcio
En el primer paso del asistente, complete los campos institucionales y fiscales obligatorios:
- **Administradora:** Seleccione la razón social de la entidad administradora (ejemplo: *Grupo Delta S.R.L.*).
- **Nombre del consorcio:** Identificación pública y consuetudinaria (ejemplo: *Las Heras 2140* o *Belgrano 1250*).
- **Dirección:** Calle y numeración catastral (ejemplo: *Las Heras 2140*).
- **Localidad:** Ciudad y provincia de radicación (ejemplo: *Rosario, Santa Fe*).
- **CUIT del consorcio:** Clave Única de Identificación Tributaria fiscal ante AFIP/ARCA, con formato de 11 dígitos numéricos sin guiones (ejemplo: *30712345678*).
- Presione **Siguiente**.

#### Paso 2: Padrón de unidades funcionales y coeficientes porcentuales
En estricto cumplimiento de la regla de negocio **RN-01**, el padrón de un consorcio solo puede crearse de manera integral. La carga individual de unidades está prohibida porque durante los estados intermedios la suma de coeficientes no alcanzaría el 100 %, violando la integridad del dominio.

El sistema ofrece tres modalidades de ingreso en el editor:
1. **Pegado directo desde planilla de cálculo (*Clipboard*):**
   - Copie desde Microsoft Excel, Google Sheets o LibreOffice Calc una tabla de dos o tres columnas: `Designación`, `Coeficiente` y opcionalmente `Tipo`.
   - Haga clic en el primer casillero del formulario y presione `Ctrl + V`.
   - El sistema parsea automáticamente el texto separado por tabulaciones y rellena la grilla.
2. **Generador automático por pisos y letras:**
   - Para edificios homogéneos, ingrese la cantidad de **Pisos** (ejemplo: *12*) y la cantidad de **Unidades por piso** (ejemplo: *8*).
   - El sistema generará automáticamente las denominaciones correlativas (*Piso 1 Dpto A, Piso 1 Dpto B... Piso 12 Dpto H*) distribuyendo un coeficiente preliminar uniforme.
3. **Carga y ajuste manual:**
   - Puede agregar renglones manualmente seleccionando el tipo de unidad funcional entre las opciones admitidas: **Departamento**, **Cochera**, **Baulera** o **Local comercial**.
   - Ingrese el coeficiente de copropiedad con hasta 8 decimales (ejemplo: *8.33333333*).

> [!IMPORTANT]
> **Verificación en vivo de la regla RN-01:**
> Mientras carga las unidades, la barra inferior muestra la suma corriente en aritmética decimal de precisión fija.
> - Si la suma difiere de `100.00000000 %`, la pantalla muestra una alerta en color rojo con la diferencia exacta: *«Los coeficientes no cierran: la diferencia es +0.00000004 %»*.
> - El sistema ofrece el botón **Ajustar diferencia en la unidad mayor**: al presionarlo, Flay detecta la unidad funcional con mayor coeficiente y le asigna el residuo matemático exacto para alcanzar el 100,00000000 %, garantizando que ningún centavo quede huérfano.

#### Paso 3: Revisión y confirmación atómica
El asistente muestra el resumen consolidado: cantidad de unidades activas, suma exacta del 100,00000000 % y datos de cabecera. Al presionar **Confirmar y crear consorcio**, la aplicación ejecuta una transacción de base de datos única que crea el consorcio, el lote de unidades y la tabla `CoeficienteHistorico` con vigencia desde las 00:00:00 UTC del día de creación.

#### Importar el padrón desde un archivo Excel o CSV (RF-02)
Alternativa al pegado y a la carga manual para consorcios que ya tienen el padrón en una planilla. Solo está disponible mientras el consorcio **no tiene unidades**: en **Unidades** (`/consorcios/[id]/unidades`), la sección **Importar desde archivo** aparece encima de **Cargar a mano**.
1. Presione **Bajar plantilla**. El Excel trae la hoja **Padrón** (con una fila de ejemplo que se ignora) y una hoja **Instrucciones**. Las columnas se reconocen por su título (sin importar mayúsculas ni acentos): no las cambie ni agregue otras.
2. Complete una unidad por fila: **Designación** (única, obligatoria), **Tipo** (opcional; vacío es departamento), **Coeficiente** (obligatorio, mayor que cero, hasta 8 decimales, con coma o punto) y, opcionalmente, los datos del propietario (**Nombre**, **Apellido**, **DNI**, **Correo**, **Teléfono**; si carga cualquier dato de la persona, Nombre y Apellido son obligatorios). Se acepta `.xlsx` (se lee la primera hoja) o `.csv`, hasta **500 KB** y **2000 filas**.
3. Elija el archivo y presione **Revisar**. Nada se guarda todavía: el sistema muestra la **vista previa** («así se va a cargar») con la cantidad de unidades, la suma de coeficientes y la cantidad de dueños.
4. Si la vista previa es correcta, presione **Confirmar**; el archivo sigue elegido, no hace falta volver a seleccionarlo. Se crea el padrón completo en una única transacción y la pantalla avisa «Padrón importado».

> [!IMPORTANT]
> **Todo o nada.** Si una sola fila tiene un error, no se carga ninguna: el sistema lista **todos** los errores juntos, cada uno con su número de fila («Fila 7: …»), para corregirlos y volver a subir el archivo. Los coeficientes deben sumar **exactamente 100** (**RN-01**): si no cierran, el mensaje dice cuánto falta o sobra, y el sistema **nunca redondea** un coeficiente. Al confirmar se vuelve a validar contra el estado actual del consorcio, por si otra persona cargó el padrón mientras tanto.

Importar el padrón registra a los propietarios como personas del consorcio, pero **no crea usuarios, no les da acceso al portal ni envía correos**: la invitación es un paso aparte y explícito (ver más abajo). Si una persona de la planilla ya estaba registrada (mismo DNI o correo y mismo nombre), se reutiliza y el correo o DNI que traiga la fila no se modifica; por eso, al invitarla, puede que se pida el correo.

#### Modificación de coeficientes hacia el futuro (RN-02)
Si el consorcio sufre modificaciones reglamentarias (ejemplo: subdivisión o anexión de unidades):
1. Ingrese a **Consorcios** → Seleccione el edificio → **Ver unidades** (`/consorcios/[id]/unidades`).
2. Presione **Actualizar coeficientes**.
3. Ingrese la nueva tabla de coeficientes que sume exactamente 100,00000000 % e indique la fecha de vigencia.
4. Conforme a la regla **RN-02**, la vigencia anterior cerrará exactamente el día anterior a las 23:59:59 UTC de la nueva vigencia. Las liquidaciones ya emitidas en el pasado conservarán inalterados sus coeficientes históricos en `DetalleLiquidacion`.


#### Eliminar, archivar y restaurar un consorcio (RN-22):
1. Ingrese al resumen del consorcio y presione **Eliminar**. El cuadro de confirmación informa el resultado antes de actuar:
   - **Sin movimiento** (ningún período, gasto, liquidación, pago, reclamo, reserva, asamblea, documento ni novedad): se **borra definitivamente**, junto con sus unidades, espacios y proveedores.
   - **Con historia:** se **archiva**. Se cancelan y avisan las reservas futuras, y el consorcio pasa a **solo lectura** para todos.
   - **Bloqueado:** no se puede archivar mientras haya un pago en línea sin resolver (se mira hasta 72 horas después de su vencimiento), una asamblea convocada o en curso ni un acta de asamblea esperando firmas; el botón queda deshabilitado y el cuadro dice qué hay que resolver primero.
2. El consorcio archivado sale de la lista principal y del selector, y aparece en **Archivados (n)** al pie de `/consorcios`. Sigue pudiendo abrirse por enlace: muestra un aviso fijo con la fecha de archivado y oculta los botones que operan (registrar pago, liquidar, cargar gasto, nuevo espacio, invitar usuarios, etc.). Donde un botón siguiera visible, la acción responde «Este consorcio está archivado: se puede consultar, pero no operar» y no cambia nada. Los consorcistas conservan su historial, expensas y pagos para consultar.
3. **Restaurar** (en Archivados) lo devuelve al uso normal; solo lo hace quien pertenece al nivel de administradora del consorcio.

---

### 16.2.3 Gestión de personas y otorgamiento de accesos

Flay distingue conceptualmente entre una **Persona** (entidad humana con nombre, CUIT y contacto), una **Ocupación** (relación jurídica de propietario o inquilino sobre una unidad) y un **Usuario** (credencial digital de acceso al sistema).

#### Asignar y terminar un alquiler (RN-09, RN-23, RN-24)
Tanto la administración (desde la columna **Inquilino** en **Unidades**, `/unidades`) como cada propietario vigente (desde **Mis unidades**, `/mis-unidades`, en el bloque **Administración**) pueden administrar los inquilinos de cada unidad funcional (departamentos, cocheras, locales o bauleras):
1. En la fila de la unidad, presione **Asignar inquilino**.
2. Complete **Nombre**, **Apellido**, **Correo**, **Desde** y, si el contrato tiene vencimiento, **Hasta** (último día inclusive; vacío queda sin fecha de fin). Presione **Asignar**.
   - Si el correo no tenía cuenta en Flay, se crea un usuario invitado y se encola el correo con el enlace para elegir contraseña. Si ya tenía cuenta (en este u otro consorcio), se reutiliza sin enviar una nueva invitación.
   - El sistema rechaza la asignación si las fechas se superponen con otro inquilino de la misma unidad (**RN-09**).
3. Para finalizar un alquiler o modificar su fecha de cierre, presione **Terminar alquiler** junto al inquilino, indique el **Último día** y presione **Confirmar**.
4. **Acceso automático (RN-24):** el acceso de consorcista sigue a las ocupaciones de la persona en el edificio. Al asignar con fecha de fin o al terminar un alquiler, el acceso se cierra al día siguiente de la última ocupación, salvo que conserve otra unidad vigente (por ejemplo, una cochera u otro departamento) o un rol de administrador o consejo. La cuenta no se elimina: si vuelve a alquilar más adelante, el acceso se reabre con la misma clave.
5. **Qué ve el inquilino (RN-23):** en **Expensas** y en el **Estado de cuenta**, el inquilino accede únicamente a los períodos y movimientos desde el mes de su ingreso (el propietario sigue viendo toda la historia). Si la unidad arrastra deuda impaga de períodos anteriores a su ingreso, la pantalla de Expensas muestra un aviso informativo con el monto pendiente indicando que corresponde comunicarse con el propietario para saldarla; el aviso desaparece cuando esa deuda queda cancelada.

#### Importar propietarios e inquilinos desde un archivo (RF-03)
Para cargar de una vez los vínculos de las unidades ya existentes: en **Usuarios** (`/usuarios`, disponible si el consorcio tiene padrón), presione **Importar ocupantes**.
1. Presione **Bajar plantilla**: la hoja **Ocupantes** incluye una lista desplegable con las designaciones de las unidades del consorcio y otra con el vínculo.
2. Complete un vínculo por fila: **Unidad** (designación exacta), **Vínculo** (`propietario` o `inquilino`), **Nombre** y **Apellido** (obligatorios), **DNI**, **Correo** y **Teléfono** (opcionales), **Desde** (opcional; `AAAA-MM-DD` o día/mes/año; vacío es hoy) y **Hasta** (opcional, último día inclusive; vacío no tiene fin, y no puede ser anterior a **Desde**). Mismos límites que el padrón: `.xlsx` o `.csv`, 500 KB, 2000 filas.
3. Presione **Revisar**, controle la vista previa (cantidad de propietarios, de inquilinos y cuántos **ya estaban**) y presione **Confirmar**. El archivo sigue elegido entre ambos pasos.
4. **Todo o nada y errores por fila:** cualquier error (unidad inexistente, fechas que se superponen con otro inquilino de la misma unidad, **RN-09**, una persona que ya está registrada con otro nombre, etc.) impide cargar cualquier fila, y se informan todos juntos con su número de fila.
5. **Una persona se reconoce por su correo y, si no tiene, por su DNI.** Volver a subir el mismo archivo no duplica nada: lo ya cargado cuenta como «ya estaban», y eso no actualiza fechas: una fila repetida con otras fechas se ignora. Una fila sin correo ni DNI crea una persona nueva cada vez, y la vista previa lo advierte.

> [!NOTE]
> Importar ocupantes **no da acceso**: no crea usuarios ni habilitaciones ni envía correos. Las personas quedan **registradas sin acceso** hasta que se las invite.

#### Invitación de usuarios al portal web (`/usuarios`)
Para habilitar el ingreso digital de un propietario, inquilino o colega de administración:
1. Dentro del consorcio, diríjase a **Usuarios** (`/usuarios`) en el bloque **Administración** del menú lateral.
3. Presione el botón **Invitar persona** (se abre la ventana modal).
4. Complete los campos requeridos:
   - **Nombre:** Nombre de pila del consorcista (ejemplo: *Marcela*).
   - **Apellido:** Apellido de la persona (ejemplo: *Gómez*).
   - **Correo electrónico:** Dirección a la que se remitirá la invitación (ejemplo: *marcela.gomez@gmail.com*).
   - **Rol:** Seleccione entre **Consorcista** (acceso a expensas, pagos y reclamos propios), **Consejo** (acceso a comprobantes, triage de reclamos y estado general) o **Administrador** (acceso de gestión plena).
   - **Habilitado desde:** Fecha a partir de la cual el acceso entra en vigor (por omisión, la fecha de hoy).
5. Presione **Enviar invitación**.
6. **Mecanismo de seguridad (FR-006):**
   - El administrador **nunca elige la contraseña del usuario**.
   - El sistema genera un token seguro criptográfico y encola un correo con un enlace temporal que expira a las **72 horas**.
   - En la tabla de usuarios, el estado figurará como `Invitado` con la leyenda: *«Correo en cola»* o *«Correo enviado; todavía no la usó»*.
   - Si el enlace expira o el destinatario no lo encuentra, presione el botón **Reenviar** para emitir un nuevo token y reactivar la cola.

#### Invitar a los registrados sin acceso (RF-03)
Debajo de la tabla de usuarios, la sección **Registrados sin acceso** lista a las personas con unidad vigente en el consorcio (propietarios e inquilinos, por ejemplo los que vienen de una importación) que todavía no tienen acceso a este consorcio. La invitación es siempre un acto explícito de la administración:
1. **Individual:** presione **Invitar** en la fila de la persona. Si no tiene correo, la ventana lo pide (se valida mientras se escribe); si ya tiene cuenta en Flay, se le suma el acceso a este consorcio sin enviar otro correo.
2. **En lote:** presione **Invitar a todos los que tienen correo**. Quienes no tienen correo se omiten y quedan en la lista.
3. Cada invitación sigue el mecanismo de seguridad de **FR-006** (enlace temporal de 72 horas; la administración nunca elige la contraseña) y la persona pasa a la tabla como `Invitado`.
4. **El lote es reanudable.** Cada disparo trabaja hasta unos 20 segundos; si quedan personas, el aviso dice «Invitamos a N; quedan M: volvé a apretar para seguir». Basta con volver a presionar el botón. Si el correo de alguna persona ya pertenece a otra persona registrada o no es válido, el aviso cuenta cuántas **no se pudieron invitar** sin identificar a nadie, y el resto del lote sigue.

En un consorcio archivado la sección se ve en modo consulta, sin botones de invitar.

---

### 16.2.4 Administración de rubros y proveedores

La imputación presupuestaria y contable de los egresos del consorcio requiere clasificar los gastos por rubros estandarizados y asociar cada erogación a una persona jurídica o humana proveedora de servicios.

#### Catálogo de rubros de gasto
El sistema cuenta con un nomenclador predefinido conforme a las directrices de la Dirección General de Defensa y Protección al Consumidor y la práctica profesional:
1. Servicios públicos (Agua, Energía eléctrica, Gas natural).
2. Abonos de servicios y mantenimiento (Mantenimiento de ascensores, Limpieza, Seguridad y vigilancia).
3. Mantenimiento de partes comunes (Plomería, Electricidad, Cerrajería, Pintura, Albañilería).
4. Gastos bancarios e impositivos (Mantenimiento de cuenta corriente, Impuesto a los créditos y débitos bancarios).
5. Seguros obligatorios (Seguro integral de consorcio, Responsabilidad civil, ART de encargados).
6. Sueldos y cargas sociales (Remuneración de encargado y suplente, FCT, aportes previsionales SUTERH/FATERYH).
7. Honorarios profesionales (Administración, Asesoría legal, Auditoría contable).

#### Alta de proveedores (`/proveedores`)
1. Ingrese a la sección **Proveedores** (`/proveedores`).
2. En la tarjeta **Nuevo proveedor**, complete:
   - **Razón social:** Denominación legal o nombre comercial (ejemplo: *Ascensores Santa Fe S.R.L.* o *Limpieza Integral Rosario*).
   - **CUIT:** Clave tributaria de 11 dígitos sin guiones (ejemplo: *30654321098*).
   - **Rubro habitual:** Seleccione el rubro por defecto en el que opera el proveedor (ejemplo: *Abono de mantenimiento de ascensores*).
3. Presione **Guardar proveedor**. El proveedor quedará disponible de inmediato en los desplegables de carga de gastos y en el módulo de asignación de reclamos.

---

### 16.2.5 Proceso exhaustivo de liquidación mensual de expensas

La liquidación del período mensual es la operación más crítica de la administración. Un error en el prorrateo de gastos quebranta la fe pública, expone a la administración a impugnaciones en asamblea y puede derivar en la revocación del mandato (riesgo RN-03). Por ello, Flay implementa un protocolo cerrado de liquidación en 7 etapas sincronizadas con la máquina de estados del período.

```mermaid
stateDiagram-v2
    [*] --> Abierto: Creacion del periodo mensual
    
    state Abierto {
        [*] --> CargaGastos
        CargaGastos --> RevisionComprobantes
        RevisionComprobantes --> ConciliacionBancaria
    }
    
    Abierto --> Cerrado: Accion "Cerrar periodo" (Bloqueo de gastos RN-03)
    
    state Cerrado {
        [*] --> VerificacionCoeficientes
        VerificacionCoeficientes --> EjecucionMotorProrrateo: Coeficientes = 100.00000000 %
        EjecucionMotorProrrateo --> CalculoInteresesMora
        CalculoInteresesMora --> VerificacionCuadraturaCero: Ajuste al coeficiente mayor (RN-07)
    }
    
    Cerrado --> Liquidado: Transaccion confirmada (Commit atomico)
    
    state Liquidado {
        [*] --> EncolarDocumentosPDF
        EncolarDocumentosPDF --> NotificacionAvisosEmail
        NotificacionAvisosEmail --> PublicacionEnPortal
    }
    
    Liquidado --> Anulada: Accion "Anular liquidacion" (RN-06, indice unico parcial)
    Anulada --> Abierto: Periodo reabierto, correccion de gastos y reemision
```

#### Etapa 1: Apertura del período y verificación de gastos acumulados
1. Ingrese a **Períodos** (`/periodos`).
2. Verifique la existencia del período mensual. Si no está creado, presione **Abrir nuevo período**, seleccione el Año y Mes (ejemplo: *Agosto 2026*) y confirme.
3. El período se crea en estado `Abierto` (etiqueta en ámbar). Durante este estado:
   - Ingrese a **Gastos** (`/gastos`) y corrobore que todas las facturas y comprobantes del mes hayan sido ingresados, clasificados y respaldados por sus documentos PDF/imagen.
   - El sistema analiza la serie histórica de los últimos 12 meses y genera una advertencia si se detectan **rubros recurrentes sin gasto cargado** (por ejemplo: si el rubro *Abono de ascensores* o *Servicio de agua corriente* suele liquidarse todos los meses pero en el período abierto aún no registra comprobante). Esta alerta preventiva mitiga el olvido involuntario de facturas esenciales.

#### Etapa 2: Cierre del período (Candado de inmutabilidad RN-03)
1. En la grilla de `/periodos`, localice el período a liquidar.
2. En la columna *Acciones*, presione el botón **Cerrar período**.
3. **Efecto de negocio:** Conforme a la regla **RN-03**, a partir de este instante el período pasa a estado `Cerrado` (etiqueta gris). Ningún operador puede agregar, editar ni eliminar gastos asignados a este período. Si se descubre un gasto omitido, deberá ser cargado en el período siguiente o reabrir el período antes de emitir la liquidación.

#### Etapa 3: Ejecución del motor de prorrateo exacto
1. En la fila del período cerrado, haga clic en el botón **Liquidar expensas** (`BotonLiquidar`).
2. Se abrirá la pantalla de confirmación que detalla la cantidad de gastos cargados y el monto preliminar total.
3. Presione **Confirmar liquidación**. En ese microsegundo, el motor de dominio sin infraestructura (`src/dominio/liquidacion/motor.ts`) ejecuta la siguiente secuencia matemática en precisión decimal fija:
   - **Verificación de precondición RN-01:** Verifica que la suma de coeficientes de las unidades activas totalice `100.00000000 %`. Si difiere por un solo decimal, aborta la operación sin modificar la base de datos e informa qué unidades presentan inconsistencia.
   - **Segmentación ordinaria y extraordinaria:** Totaliza los importes brutos separando estrictamente los gastos ordinarios (a cargo del ocupante/inquilino) de los extraordinarios (a cargo del propietario, según Ley 27.551, RN-05).
   - **Prorrateo por unidad:** Multiplica el total de cada categoría por el coeficiente porcentual vigente de la unidad:
     $$\text{Importe Unitario} = \frac{\text{Gasto Total} \times \text{Coeficiente}}{100}$$
   - **Copia inmutable del coeficiente (RN-02):** Registra el valor exacto del coeficiente en la fila de `DetalleLiquidacion` de cada unidad para asegurar la reconstrucción histórica en caso de auditorías judiciales futuras.
   - **Liquidación de intereses punitorios desglosados:** Examina la cuenta corriente de la unidad. Si registra liquidaciones anteriores impagas vencidas en firme, le suma a cada una el **recargo más alto** de sus vencimientos escalonados (una sola vez) y la **tasa de mora** mensual del consorcio (una vez por cada liquidación que la arrastra; ejemplo: *3,5 %*). El cálculo no guarda un número cerrado, sino el desglose individual en la tabla `InteresLiquidado`, una línea por cargo: `Capital adeudado × Tasa`.

#### Etapa 4: Cuadratura matemática con tolerancia cero (RN-07)
Antes de confirmar la escritura en la base de datos, el motor suma todos los importes calculados en `DetalleLiquidacion` y los compara contra el importe total de `Liquidacion`:
- Debido a que las monedas de curso legal operan con dos decimales y los coeficientes poseen ocho decimales, pueden suscitarse centavos residuales de redondeo.
- **Regla RN-07:** El redondeo a 2 decimales se aplica exclusivamente al final del cálculo de cada unidad funcional. La diferencia de redondeo acumulada (que suele oscilar entre $-\$ 0,03$ y $+\$ 0,03$) se asigna de manera transparente y automática a la **unidad funcional de mayor coeficiente**, registrándose en la columna explícita `ajuste_redondeo`.
- **Condición de aborto estricta:** Si la diferencia de cuadratura superara **un centavo por unidad funcional** (por ejemplo, más de $\$ 0,96$ en el consorcio Belgrano 1250), la transacción se aborta inmediatamente, no se persiste ningún registro y se reporta una excepción crítica en el log del sistema: una divergencia de esa escala no es un error de redondeo, sino un defecto aritmético inaceptable en el manejo de dinero de terceros (Principio II de la Constitución).

#### Etapa 5: Persistencia atómica y generación de documentos en PDF
1. Toda la liquidación se persiste en una transacción única interactiva de PostgreSQL con generación de registros en lote (`createMany`), garantizando que jamás exista una liquidación a medio grabar.
2. El período pasa a estado `Liquidado` (etiqueta verde con icono de verificación).
3. **Generación asincrónica de documentos PDF:**
   - La pantalla redirige automáticamente al detalle de la liquidación emitida (`/liquidaciones/[id]`).
   - El sistema muestra una **barra de progreso en tiempo real** con la magnitud exacta: *«Generando documentos — 0 de 12»* (en Las Heras 2140) o *«Generando documentos — 0 de 96»* (en Belgrano 1250).
   - **No hay que apretar ningún botón ni volver a hacerlo:** la generación avanza sola en segundo plano mientras la pantalla está abierta. Cada refresco empuja un lote de la cola de trabajos (`TrabajoPendiente`) y la barra sube hasta completarse; se puede cerrar la pantalla y el proceso continúa de manera oportunista con la navegación de cualquier usuario del panel.
   - Los archivos PDF generados mediante el motor `@react-pdf/renderer` se depositan de manera segura en el almacenamiento de objetos del sistema.
   - Si algún documento agota sus reintentos por una falla externa, la pantalla lo informa (*«Faltan N documentos por un problema»*) con un enlace a la **bandeja** para reintentarlos; la liquidación contable ya emitida nunca se ve afectada (FR-019).

#### Etapa 6: Publicación y despacho de avisos por correo electrónico
1. Con la liquidación en estado `Vigente`, los consorcistas habilitados pueden visualizar de inmediato su liquidación general y su expensa individual ingresando al portal.
2. Simultáneamente, el sistema inserta las notificaciones de emisión en la cola de salida de correos electrónicos.
3. Ingrese a **Avisos pendientes** (`/pendientes`):
   - Visualice el panel de control con el número de trabajos encolados.
   - El envío se despacha de forma asincrónica a través de la tarea programada de fondo. Para acelerar el despacho en el momento, presione el botón **Enviar avisos ahora**.
   - Conforme al requerimiento RNF-14 y las restricciones de arquitectura, **una falla en el servidor SMTP de correo jamás aborta ni invalida la liquidación contable ya emitida**. Si un correo rebota, queda en estado `Agotado` y puede reintentarse con el botón **Reintentar los agotados**.

#### Etapa 7: Procedimiento de reemisión y anulación en caso de discrepancias
Si con posterioridad a la emisión se detecta un error de fondo (por ejemplo: la omisión de un abono extraordinario o la imputación incorrecta de un gasto):
1. Ingrese a **Períodos** (`/periodos`) o al detalle de la liquidación (`/liquidaciones/[id]`).
2. Presione el botón **Anular liquidación** (`BotonAnular`).
3. Confirme la operación en el diálogo de advertencia.
4. **Comportamiento técnico y legal (RN-06):**
   - El sistema **no borra** la liquidación anterior: modifica su estado a `Anulada` e inscribe un asiento indeleble en la bitácora de auditoría (`BitacoraAuditoria`, RN-15). Lo que ya fue emitido y visualizado por los propietarios jamás debe desaparecer sin rastro.
   - El candado contra la emisión múltiple está implementado mediante un índice único parcial en PostgreSQL:
     ```sql
     CREATE UNIQUE INDEX idx_liquidacion_periodo_vigente 
     ON liquidacion (periodo_id) WHERE estado = 'vigente';
     ```
   - Al quedar la liquidación anterior en estado `anulada`, el índice se libera. El período se reabre y retorna al estado `Abierto`. Solo se puede anular la **última** liquidación vigente (`LiquidacionNoEsLaUltima`, RN-06): un error en un mes anterior se corrige como ajuste en el período siguiente.
   - La administración procede a corregir los gastos en el período, y vuelve a presionar **Liquidar expensas**.
   - El sistema emite una nueva liquidación `Vigente` con nuevo identificador y referencia correlativa, preservando ambas para cualquier cotejo contable o requerimiento pericial.

---

### 16.2.6 Registro de cobranzas e imputación automática de pagos

El módulo de cobranzas (`/pagos`) garantiza la trazabilidad bancaria de los fondos percibidos y aplica reglas uniformes de imputación para erradicar arbitrariedades en la gestión de la deuda.

```mermaid
flowchart TD
    Inicio["Cobranza percibida (Transferencia / Deposito)"] --> Form["Formulario ModalPago (/pagos)"]
    Form --> Validacion["Validacion de importe, fecha y comprobante bancario"]
    Validacion --> Imputacion["Motor de imputacion (Regla RN-08)"]
    
    subgraph Cascada["Cascada de Imputacion por Antiguedad"]
        direction TB
        L1["Liquidacion impaga mas antigua"]
        Int1["1. Amortiza intereses punitorios devengados"]
        Cap1["2. Amortiza capital ordinario y extraordinario"]
        
        L1 --> Int1 --> Cap1
        
        Cap1 --> Saldo{"Resta saldo del pago?"}
        L2["Liquidacion siguiente cronologicamente"]
        Int2["1. Amortiza intereses punitorios"]
        Cap2["2. Amortiza capital"]
        
        Saldo -- Si --> L2 --> Int2 --> Cap2
        Saldo -- No --> FinImputacion["Fin de imputacion"]
    end
    
    Imputacion --> Cascada
    Cap2 --> Sobrante{"Queda remanente tras cancelar toda la deuda?"}
    Sobrante -- Si --> SaldoFavor["Acredita Saldo a Favor de la unidad"]
    Sobrante -- No --> FinImputacion
    
    SaldoFavor --> Persistencia["Commit transaccional + Bitacora Auditoria (RN-15)"]
    FinImputacion --> Persistencia
    Persistencia --> Recibo["Emision de Recibo Oficial en PDF"]
```

#### Paso a paso para asentar un pago:
1. Diríjase al menú **Pagos** (`/pagos`).
2. Presione el botón **Registrar un pago** (`ModalPago`).
3. En el formulario emergente, complete:
   - **Unidad:** Seleccione la unidad funcional que realizó el pago (ejemplo: *Piso 4 Dpto B*).
   - **Importe:** Monto exacto acreditado en la cuenta bancaria del consorcio, con punto decimal y dos decimales (ejemplo: *48500.00*).
   - **Fecha del pago:** Fecha valor de la acreditación bancaria (por omisión, la fecha corriente).
   - **Medio:** Seleccione el instrumento de cobro: **Transferencia bancaria**, **Depósito en efectivo**, **Cheque** o **Efectivo en administración**.
   - **Referencia:** Código identificador bancario (número de operación o CBU/CVU de origen) para cotejo en conciliación.
4. Presione **Registrar pago**.
5. **Mecanismo de cascada de imputación automática (RN-08):**
   - El sistema localiza todas las liquidaciones vigentes con saldo pendiente de esa unidad funcional, ordenadas cronológicamente de la más antigua a la más reciente.
   - En cada liquidación alcanzada, el pago cancela **en primer término los intereses punitorios por mora**, y únicamente cuando estos quedan saldados en su totalidad, el dinero remanente se destina a amortizar el **capital adeudado** (ordinario y extraordinario).
   - Si el importe cancela toda la deuda exigible y existe un excedente dinerario, el remanente no se pierde: se computa automáticamente como **saldo a favor** de la unidad y se descontará en el casillero correspondiente de la próxima liquidación de expensas.
6. La pantalla confirmará la operación con el aviso: *«Pago registrado e imputado a lo más viejo primero»*.

#### Configuración de la pasarela de pagos en línea (RF-28)
Para permitir que los consorcistas abonen sus expensas de forma directa y digital mediante pasarela externa (Mercado Pago Checkout Pro en entorno Sandbox):
1. Diríjase al menú **Pagos** (`/pagos`).
2. En la parte superior, presione el botón **Configurar pasarela** (o **Pasarela configurada (••••1234)** si ya estuviera establecida) para abrir el diálogo accesible `ModalConfiguracionPasarela`.
3. Complete los datos provistos por la pasarela de cobros:
   - **Access Token:** Clave de acceso privada de la administradora (ejemplo: `TEST-...`).
   - **Webhook Secret:** Clave secreta compartida utilizada para verificar la firma criptográfica HMAC-SHA256 de las notificaciones entrantes.
4. Presione **Guardar credenciales**.
5. **Seguridad y Criptografía (D-5, D-6):** Las credenciales nunca se persisten en texto claro; se almacenan cifradas en reposo con el algoritmo estándar **AES-256-GCM** mediante una clave simétrica del servidor (`MP_CLAVE_CIFRADO`). En la interfaz solo se exhiben los últimos 4 caracteres del token como referencia de auditoría visual.

---

### 16.2.7 Gestión de reclamos y asignación a proveedores de mantenimiento

El subsistema de reclamos (`/reclamos`) canaliza los incidentes edilicios reportados por los consorcistas, gobernado por la máquina de estados formal definida en `src/dominio/reclamos/estado.ts` y respaldada por la regla **RN-11**.

```mermaid
stateDiagram-v2
    [*] --> Abierto: Consorcista registra reclamo
    
    Abierto --> Asignado: Admin asigna responsable (RN-11)
    Abierto --> Rechazado: Desestimado formalmente con causa
    
    Asignado --> EnCurso: Proveedor inicia trabajos
    Asignado --> Abierto: Se remueve responsable asignado
    Asignado --> Rechazado: Desestimado tras analisis tecnico
    
    EnCurso --> Resuelto: Trabajo tecnico finalizado
    EnCurso --> Asignado: Cambio de proveedor o alcance
    
    Resuelto --> Cerrado: Consorcista o admin prestan conformidad
    Resuelto --> EnCurso: Falla reincidente o disconformidad
    
    Cerrado --> Abierto: Reapertura fundada de incidencia
    Rechazado --> [*]
    Cerrado --> [*]
```

#### Procedimiento de atención y despacho:
1. Ingrese a **Reclamos** (`/reclamos`).
2. En la bandeja de entrada, utilice los filtros superiores para ordenar por **Estado** (`Abierto`, `Asignado`, `En curso`, `Resuelto`, `Cerrado`, `Rechazado`) o por **Urgencia** (`Baja`, `Media`, `Urgente`, `Crítica`).
3. Haga clic sobre el título de un reclamo abierto para acceder a su detalle (`/reclamos/[id]`).
4. **Lectura de la sugerencia automática por IA:**
   - Si el reclamo fue evaluado por el modelo de triage, examine el bloque *Sugerencia automática* que propone el rubro técnico, la urgencia estimada y el proveedor sugerido con su índice de confianza (ejemplo: *Confianza 0.88*).
   - Presione **Aplicar** si la sugerencia es correcta, o descártela y asigne manualmente los valores que correspondan.
5. **Transición y cumplimiento de la regla RN-11:**
   - Para pasar el reclamo al estado `Asignado`, es **obligatorio** seleccionar un usuario del equipo administrativo o un proveedor de mantenimiento responsable. El sistema bloquea el cambio si se intenta avanzar sin responsable asignado.
6. **Evolución del estado de la reparación:**
   - Al comenzar las obras, pase el estado a `En curso`.
   - Cuando el proveedor entrega el trabajo terminado, pase el estado a `Resuelto`.
   - Si el trabajo derivó en una factura, vincule el gasto cargado en `/gastos` para que quede enlazado en la ficha del reclamo.
   - El reclamo pasa a `Cerrado` cuando el consorcista presta su conformidad o el plazo administrativo concluye sin objeciones.

---

### 16.2.8 Administración de espacios comunes y reservas

El módulo de espacios comunes (`/espacios`) parametriza las dependencias de uso compartido del consorcio y garantiza la convivencia ordenada.

#### Configuración de un espacio común (`/espacios`):
1. Ingrese a **Espacios comunes** (`/espacios`).
2. Presione el botón **Nuevo espacio común** (`ModalEspacio`).
3. Configure los límites operativos extraídos del reglamento interno:
   - **Nombre:** Denominación del salón (ejemplo: *SUM Piso 14* o *Quincho con Parrilla*).
   - **Capacidad máxima:** Cantidad tope de asistentes simultáneos (ejemplo: *30* personas).
   - **Anticipación mínima:** Plazo previo obligatorio para solicitar una reserva, expresado en horas (ejemplo: *24* horas).
   - **Anticipación máxima:** Horizonte límite para reservar hacia el futuro, expresado en días (ejemplo: *30* o *60* días).
   - **Duración máxima:** Horas continuas autorizadas por turno de reserva (ejemplo: *6* horas).
   - **Reservas máximas por mes y unidad:** Cupo mensual para evitar el acaparamiento por parte de un solo vecino (ejemplo: *2* reservas al mes).
4. Presione **Guardar espacio**.

El **Horario de uso** (apertura y cierre) es optativo: vacío, el espacio se reserva a cualquier hora; cargado, se rechaza toda reserva que empiece antes de la apertura o termine después del cierre, y la tarjeta del espacio lo muestra (*de 10:00 a 23:00*). Si el cierre es anterior a la apertura, el horario cruza la medianoche: *de 20:00 a 02:00* admite una reserva de las 22 a la 1. Cambiar el horario de un espacio cancela las reservas futuras que quedan afuera y les avisa a quienes las hicieron. La casilla **Rechazar reservas de unidades con deuda vencida** viene marcada; desmarcada, ese espacio se reserva aunque la unidad deba expensas.

#### Eliminar, archivar y restaurar un espacio:
1. En la tarjeta del espacio presione **Eliminar**. El cuadro de confirmación dice qué va a pasar: si el espacio nunca tuvo reservas se **borra definitivamente**; si tiene reservas (pasadas o futuras) se **archiva**, y a quienes tengan reservas futuras se les avisa que quedaron canceladas.
2. Un espacio archivado deja de ofrecerse para reservar, pero sus reservas pasadas se siguen viendo en el historial, rotulado «(archivado)».
3. Despliegue **Eliminados (n)** al pie de `/espacios` y presione **Restaurar** para volver a usarlo. Las reservas canceladas no se reviven. Si crea un espacio con el nombre de uno archivado, el sistema ofrece restaurar el archivado.

#### Control de reservas y regla de no morosidad (`/reservas`):
- Los consorcistas solicitan turnos desde su interfaz móvil.
- **Precondición mandatoria del sistema:** Flay examina automáticamente el estado de deuda de la unidad funcional. Si la unidad registra saldo impago vencido de expensas, el sistema inhabilita la confirmación del turno mostrando el mensaje: *«Una unidad con deuda vencida no puede reservar hasta regularizar»*, salvo que el espacio tenga desmarcada la casilla **Rechazar reservas de unidades con deuda vencida**.
- **Restricción de exclusión física (RN-10):** La base de datos impide a nivel de esquema (`EXCLUDE USING gist`) que existan dos reservas superpuestas sobre el mismo espacio en un mismo horario.

---

### 16.2.9 Publicación de novedades y archivo documental

#### Emisión de novedades y comunicados (`/novedades`):
1. Ingrese a **Novedades** (`/novedades`) y presione **Nueva novedad** (`ModalNovedad`).
2. Ingrese el **Título** (ejemplo: *Corte programado de agua por limpieza de tanques*).
3. Redacte el **Cuerpo** del aviso con las instrucciones para los vecinos.
4. Active la opción **Fijar arriba** si se trata de una circular que deba permanecer visible al tope de la lista durante varios días.
5. Al presionar **Publicar novedad**, el comunicado se exhibe en el panel de todos los consorcistas y se despacha automáticamente una notificación por correo electrónico.

#### Resguardo y archivo documental (`/documentos`):
1. Ingrese a **Documentación** (`/documentos`) y presione **Cargar documento** (`ModalDocumento`).
2. Seleccione el archivo en formato PDF (Reglamento de copropiedad, Actas de asamblea, Contrato de seguro, Póliza de ascensores).
3. Seleccione el tipo de documento y defina la **Visibilidad:**
   - *Público:* Visible para la totalidad de consorcistas y propietarios.
   - *Reservado:* Accesible exclusivamente por el Administrador y el Consejo de Propietarios (ejemplo: auditorías contables o dictámenes jurídicos).
4. Al confirmar la subida directa a la nube, el sistema pone en marcha el proceso de **indexación vectorial semántica** en segundo plano, preparando el documento para responder consultas inteligentes.
5. Al abrir un documento se lo ve en línea (PDF) y puede descargarse aparte. El Administrador puede **Eliminar** el documento desde esa pantalla; el acta firmada de una asamblea no se puede eliminar.
6. **Eliminar** un documento siempre lo **archiva**: sale de la lista y de las respuestas de la consulta con inteligencia artificial, pero el archivo se conserva. Desde **Eliminados (n)**, al pie de `/documentos`, el Administrador lo **Restaura**; si todavía no se había indexado, vuelve a ponerse en cola. Un documento archivado muestra un aviso y la opción Restaurar al abrirlo.

**Configuración que menciona el documento.** Cuando termina de procesarse un reglamento, un acta o un contrato, Flay lo lee en busca de lo que fija sobre la configuración del consorcio: espacios comunes nuevos o cambios en los existentes (horario, anticipación, duración), vencimientos y tasa de mora, reglas de asamblea e instrucciones de pago. Lo que encuentra y difiere de lo cargado aparece en la página del documento, bajo **Configuración que menciona este documento**: una tarjeta por cambio, con el valor de ahora al lado del propuesto y el párrafo del documento que lo respalda. En el listado, la fila avisa *«2 sugerencias»*. **Nada se aplica sin su clic:** **Aplicar** pasa el cambio por la misma validación que la pantalla de configuración correspondiente, y si cancelaría reservas confirmadas lo advierte y pide confirmación; **Descartar** lo deja como historia, plegada en *Ya revisadas*. Para los documentos cargados antes de esta función, el botón **Buscar configuración** de la página del documento los vuelve a leer.

---

### 16.2.10 Panel de indicadores de gestión y analítica de cartera

El módulo de analítica estratégica (`/indicadores`) procesa la información del consorcio seleccionado a través de vistas materializadas en PostgreSQL (`vm_morosidad`, `vm_gastos_rubro`, etc.), brindando métricas de alto nivel para la toma de decisiones directivas (RF-21, CU-11).

```mermaid
graph LR
    subgraph TablasBase["Tablas Operativas (OLTP)"]
        direction TB
        G["Gasto / Comprobante"]
        L["Liquidacion / Detalle"]
        P["Pago / Imputacion"]
        R["Reclamo / Historial"]
    end

    subgraph VistasMaterializadas["Vistas Materializadas (Analitica)"]
        direction TB
        VM1["vm_morosidad"]
        VM2["vm_gastos_rubro"]
        VM3["vm_desempeno_proveedores"]
        VM4["vm_resolucion_reclamos"]
        VM5["vm_carga_administrativa"]
    end

    subgraph PanelConsolidado["Panel de Gestion (I-6)"]
        direction TB
        I1["I-1 Morosidad vs Meta 12 %"]
        I2["I-2 Desvios de gasto (12 periodos)"]
        I3["I-3 Costo y tiempo de proveedores"]
        I4["I-4 Resolucion de reclamos (P90)"]
        I5["I-5 Eficiencia y tiempo de liquidacion"]
    end

    TablasBase -->|"Refresco periodico o manual"| VistasMaterializadas
    VistasMaterializadas --> PanelConsolidado
```

| Código | Indicador | Fórmula y fuente | Decisión de gestión que soporta |
|---|---|---|---|
| **I-1** | **Evolución de morosidad** | $$\frac{\sum \text{Deuda vencida}}{\sum \text{Total liquidado}} \times 100$$ | Control de cobrabilidad. Alerta visual con icono de advertencia cuando la morosidad supera el umbral crítico del **15 %**, requiriendo intimación legal o plan de pagos. |
| **I-2** | **Desvío de gasto por rubro** | $$\frac{\text{Gasto período} - \overline{\text{Gasto 12 períodos}}}{\overline{\text{Gasto 12 períodos}}} \times 100$$ | Identificación de sobrecostos o fugas presupuestarias en servicios públicos o tarifas de contratistas. |
| **I-3** | **Desempeño de proveedores** | Costo medio por factura e intervalo medio entre asignación y finalización. | Evaluación contractual: si un proveedor incrementa sus tarifas por encima del mercado o demora las obras, se fundamenta su reemplazo en asamblea. |
| **I-4** | **Resolución de reclamos** | Mediana y percentil 90 ($P_{90}$) de días transcurridos desde `Abierto` hasta `Resuelto`. | Calidad del servicio de mantenimiento. Mide la capacidad de respuesta ante incidencias críticas (ejemplo: bombas de agua descompuestas). |
| **I-5** | **Carga administrativa y precisión de IA** | Horas entre apertura y liquidación del mes; tasa de aceptación de propuestas automáticas. | Eficiencia operativa interna de Grupo Delta. Mide la capacidad liberada para captar nuevos consorcios (verificación del riesgo RN-01). |
| **I-6** | **Tablero del consorcio** | Todos los indicadores del consorcio seleccionado a la vez, cada uno con su gráfico, y las cifras de morosidad, unidades en mora, reclamos abiertos y desvíos de gasto. | Dónde debe poner el foco el Administrador en ese edificio: atrasos de pago, reclamos urgentes y desvíos de gasto. |

> [!TIP]
> **Actualización de indicadores:** Las métricas se sirven desde vistas materializadas de alto rendimiento sin sobrecargar la base operativa. Para incorporar las transacciones más recientes del día, presione el botón **Actualizar ahora** (`accionRefrescar`), el cual invoca de manera asincrónica la rutina `POST /api/tareas/refrescar-vistas`.

---

### 16.2.11 Exportación de datos en formato abierto CSV

En cumplimiento de los requerimientos de interoperabilidad y neutralidad tecnológica (FR-032b, SC-018), Flay garantiza que la información económica y operativa de un consorcio nunca quede cautiva.

1. Desde las pantallas de **Períodos**, **Gastos** o **Pagos**, localice el botón **Exportar CSV** (`EnlaceExportar`).
2. Al hacer clic, el sistema genera de forma transparente una descarga directa con paginado en flujo (`stream`) a través de la ruta segura `/api/exportar/[consorcio]/[tabla].csv`.
3. El archivo resultante cumple estrictamente con el estándar RFC 4180:
   - Codificación UTF-8 con delimitador por comas.
   - Los importes monetarios se exportan como cadenas decimales con dos dígitos (`"15430.50"`), preservando la exactitud y evitando desbordamientos de punto flotante en hojas de cálculo externas.
   - Las tablas exportables comprenden:
     - `gastos.csv`: Identificador, fecha, período, rubro, clasificación ordinaria/extraordinaria, proveedor, CUIT, importe y descripción.
     - `liquidaciones.csv`: Identificador de liquidación, período, estado, fecha de emisión, vencimiento, unidad, coeficiente, importes ordinarios y extraordinarios, ajuste de redondeo, deuda anterior, intereses devengados, saldo a favor aplicado y total por unidad.
     - `pagos.csv`: Identificador, fecha del cobro, unidad, medio de pago, referencia o comprobante bancario, importe acreditado y saldo a favor remanente.

### 16.2.12 Configuración de vencimientos escalonados, mora e instrucciones de pago

Esta pantalla fija cuánto cuesta pagar tarde. Está en el lateral del consorcio, en **Vencimientos**, y solo
la abre el administrador: un consorcista que llegue por la dirección recibe un aviso de que su rol no lo permite.

1. Entre a **Vencimientos**. Si todavía no configuró la regla, un aviso dice que hoy la expensa vence una sola
   vez, el día indicado, sin recargo.
2. Complete hasta dos vencimientos con recargo. Cada uno lleva el **día del mes** y el **recargo porcentual**
   que rige **después** de ese día. Pagar antes cuesta menos.
3. Indique la fecha del **vencimiento en firme**: es el último y no lleva recargo. Pasada esa fecha la expensa
   vence.
4. Indique la **tasa de mora mensual**. Tiene que ser mayor que el recargo más alto.
5. Presione **Guardar**.

Mientras escribe, cada campo muestra debajo el error que le corresponde, por ejemplo un día que no es mayor
que el anterior. Si algo no cierra al guardar, la pantalla lo dice una sola vez al pie y conserva lo que
tipeó.

**Qué pasa con la regla nueva.** Se aplica a las liquidaciones que emita desde ese momento. Las ya emitidas
conservan los vencimientos con los que salieron. Una liquidación anterior a esta función se trata como un solo
vencimiento sin recargo.

**Cómo se cobra.** El monto exigible depende de la fecha, en hora argentina: la pantalla de la expensa, el pago
en línea y el registro manual de un pago muestran el mismo importe al centavo. Pasado el vencimiento en firme no
se acepta ningún pago hasta emitir la liquidación siguiente, que arrastra el saldo y le suma el recargo más alto
una sola vez y la mora una vez por liquidación impaga.

**Cómo se paga.** Debajo, en el mismo lugar, escriba las instrucciones para pagar por fuera de la pasarela:
alias, CBU y horario de la administración, hasta 1.000 caracteres. El consorcista las ve en su expensa. Un
texto vacío las borra.

### 16.2.13 Alta de administradoras

Solo el **superadministrador de plataforma** ve **Administradoras** en el lateral. Cualquier otro rol que
llegue a esa dirección recibe un aviso de que su rol no permite verla.

1. Entre a **Administradoras**: la lista muestra la razón social y el CUIT de cada empresa.
2. En **Nueva administradora**, cargue la razón social y el CUIT. El CUIT se valida por su dígito verificador.
3. Presione el botón de alta. La administradora queda disponible para elegirla al crear un consorcio.

---

## 16.3 Manual del Operador / Consejo de Propietarios

El manual del operador está destinado al personal administrativo de soporte de la oficina de administración y a los miembros del Consejo de Propietarios habilitados como supervisores operativos de su propio consorcio.

### 16.3.1 Carga de gastos y digitalización de comprobantes

El registro de erogaciones es la base económica que nutre la liquidación mensual. Flay admite dos modalidades: carga asistida con extracción inteligente por visión computacional y carga manual directa.

```mermaid
flowchart TD
    Factura["Factura o Comprobante fisico (PDF / JPG / PNG)"] --> Subida["Subida a Carga Asistida (/gastos/asistida)"]
    Subida --> Cola["Encolado de Extraccion en segundo plano"]
    Subida -. "sube el siguiente mientras tanto" .-> Subida
    Cola --> Tabla["Tabla en vivo: En cola / Extrayendo / Para revisar"]
    
    Cola --> OCR["Motor de Extraccion Documental (IA)"]
    OCR --> Evaluacion{"Confianza >= 0.50?"}
    
    Evaluacion -- Si --> Propuesta["Propone: Proveedor, CUIT, Fecha, Importe y Rubro"]
    Evaluacion -- No --> SinPrecarga["Aviso: Confianza baja. Sin precarga de datos"]
    
    Propuesta --> PantallaDosColumnas["Pantalla de Revision (/gastos/asistida/[id])"]
    SinPrecarga --> PantallaDosColumnas
    
    subgraph RevisionHumana["Revision Humana Obligatoria (Regla RN-14)"]
        direction LR
        Visor["Visor del Comprobante (Columna derecha)"]
        Formulario["Formulario de Gastos (Columna izquierda)"]
        Etiqueta["Cartel: 'Precargado: revisar antes de confirmar'"]
    end
    
    PantallaDosColumnas --> RevisionHumana
    
    RevisionHumana --> Decision{"Decision del Operador"}
    Decision -- Confirmar --> CreaGasto["Crea entidad Gasto + Asocia Comprobante (Commit)"]
    Decision -- Descartar --> DescartaExtraccion["Descarta propuesta. Cero impacto economico"]
    Decision -- Corregir --> CorrigeYCrea["Guarda valores corregidos por el humano"]
```

#### Modalidad 1: Carga asistida por IA (`/gastos/asistida`)
1. Ingrese a **Gastos** → **Carga asistida** (`/gastos/asistida`).
2. En el área de carga, arrastre o seleccione el archivo del comprobante (formatos admitidos: PDF, JPG, PNG; tamaño máximo 15 MB).
3. El comprobante sube directamente al repositorio seguro de objetos y se encola la tarea de extracción. El operador **permanece en la misma pantalla**: el selector queda vacío para subir el siguiente comprobante mientras el anterior se procesa en segundo plano. La tabla «Comprobantes cargados» muestra cada uno con su estado: `En cola` → `Extrayendo…`.
4. La tabla se actualiza sola, sin recargar. Una vez procesado (habitualmente entre 5 y 10 segundos), el estado cambia a `Para revisar` y la fila sube al principio de la tabla con el botón **Revisar**, que abre la pantalla de revisión (`/gastos/asistida/[id]`). Un aviso sobre la tabla resume cuántos comprobantes están en proceso y cuántos esperan revisión.
5. **Interfaz de doble columna y principio IV (RN-14):**
   - **Columna derecha (Visor):** Exhibe el documento original digitalizado con herramientas de ampliación de imagen o lectura de PDF integrado.
   - **Columna izquierda (Formulario):** Presenta los campos sugeridos por la IA: Período, Rubro propuesto, Proveedor emparejado por CUIT, Importe leído, Fecha del comprobante y Descripción.
   - Cada campo precargado presenta la leyenda visual en color ámbar: **«Precargado: revisar antes de confirmar»**.
   - **Responsabilidad indelegable:** Conforme a la regla **RN-14**, *la entidad `ExtraccionComprobante` es estrictamente transitoria y disjunta del gasto contable*. El gasto nace exclusivamente cuando el operador oprime el botón **Registrar gasto**. Si el comprobante es ilegible o contiene errores, el operador corrige los valores directamente sobre los campos de texto o presiona **Descartar comprobante**, cancelando la operación sin dejar ningún impacto en las cuentas del consorcio.

#### Modalidad 2: Carga manual por contingencia o degradación del servicio
Si el servicio de extracción externa no se encuentra disponible (escenario de degradación elegante RNF-14) o la imagen posee muy baja resolución (confianza inferior a 0.50):
1. El sistema advertirá con el mensaje: *«La asistencia no está disponible. El comprobante quedó guardado: cargá los datos a mano mirándolo»*.
2. El operador transcribe visualmente los datos desde el visor al formulario:
   - **Período:** Seleccione el período abierto correspondiente.
   - **Rubro:** Asigne la partida presupuestaria adecuada.
   - **Proveedor:** Seleccione la entidad emisora del menú desplegable.
   - **Importe:** Digite el monto total final con punto decimal.
   - **Fecha:** Fecha estampada en la factura.
   - **Descripción:** Detalle específico de la tarea o materiales adquiridos.
3. Presione **Registrar gasto**.

#### Clasificación entre gastos ordinarios y extraordinarios (RN-04 y RN-05)
Es fundamental clasificar correctamente la naturaleza de la erogación:
- **Gastos ordinarios:** Corresponden al uso y mantenimiento cotidiano del edificio (sueldos de encargados, abono de desinfección, productos de limpieza, energía eléctrica de espacios comunes, reparaciones de cerrajería de acceso). Por disposición de la Ley 27.551 de Alquileres, son a cargo exclusivo del ocupante/inquilino.
- **Gastos extraordinarios:** Comprenden erogaciones de capital que valorizan o preservan la estructura del inmueble (reparación integral de fachada, cambio de cañería maestra troncal, reemplazo de caldera, indemnizaciones por despido, honorarios de mensura y subdivisión). Son a cargo exclusivo del copropietario titular.
- **Gastos en cuotas:** Si un trabajo de envergadura se pactó en cuotas fijas (ejemplo: pintura de hall en 3 cuotas mensuales), cargue el comprobante indicando el importe de la cuota mensual respectiva con la leyenda: *«Cuota 1/3 - Pintura exterior»*, asegurando su amortización periódica.

---

### 16.3.2 Registro de cobranzas y emisión de recibos digitales

Los miembros del Consejo de Propietarios facultados para la recepción de cobranzas pueden asentar pagos bancarios desde la ruta `/pagos`:
1. Verifique el comprobante de transferencia bancaria enviado por el propietario o inquilino.
2. Presione **Registrar un pago** (`ModalPago`).
3. Complete los datos de la transferencia (Unidad, Importe exacto, Fecha, Medio y Referencia).
4. Al confirmar, el sistema emite el recibo digital foliado y actualiza de inmediato el estado de cuenta corriente de la unidad. El recibo queda a disposición del consorcista en su panel web para su descarga o impresión.

---

### 16.3.3 Triage y atención de reclamos con asistencia de IA

Los reclamos ingresados por los vecinos son analizados automáticamente por el componente clasificador (`ClasificadorTexto` implementado mediante modelos de lenguaje natural con procesamiento semántico).
1. Acceda a la ficha del reclamo en `/reclamos/[id]`.
2. En la sección **Sugerencia automática de triage**, revise los campos sugeridos:
   - *Rubro identificado* (ejemplo: *Plomería*).
   - *Urgencia calculada* (ejemplo: *Urgente* si se detectan palabras como "fuga", "desborde", "inundación"; *Baja* si se trata de pintura o detalles estéticos).
   - *Proveedor recomendado* (basado en el historial de proveedores con mejores calificaciones y disponibilidad para dicho rubro).
   - *Horas estimadas de intervención*.
3. **Decisión del operador:**
   - Para aceptar las sugerencias, haga clic en **Aplicar**. Los valores se trasladan al formulario de asignación.
   - Si prefiere definir otros parámetros técnicos, presione **Descartar**.
4. Ingrese una nota en el campo **Comentario** que clarifique el plan de trabajo y asigne el responsable para cambiar el estado a `Asignado`.

---

### 16.3.4 Aprobación y seguimiento de reservas de espacios comunes

1. Ingrese a **Reservas** (`/reservas`) y consulte el cronograma de los próximos 60 días.
2. Los turnos confirmados muestran la unidad funcional solicitante y el horario reservado (respetando la privacidad vecinal, no se exhiben nombres personales en la grilla pública).
3. Si un vecino solicita la anulación de su turno antes de la fecha límite establecida en el reglamento, localice la reserva y presione **Cancelar reserva**. El turno quedará liberado de inmediato para el resto de la comunidad consorcial y se remitirá una constancia de cancelación por correo electrónico.

---

### 16.3.5 Publicación de avisos y novedades cotidianas

El operador puede publicar avisos breves de convivencia o mantenimiento preventivo desde `/novedades`:
1. Presione **Nueva novedad** (`ModalNovedad`).
2. Redacte avisos breves y claros:
   - Ejemplo: *«Fumigación de espacios comunes el próximo jueves a las 10:00 hs. Se solicita no dejar mascotas en los pasillos»*.
3. Defina si requiere fijar la novedad y presione **Publicar**.

---

### 16.3.6 Convocar y conducir una asamblea de propietarios

La asamblea es presencial: la gente debate en la sala y Flay acompaña desde el teléfono. La convoca
un miembro del consejo o la administración; si convoca el consejo, elige si invita a la
administración.

**Convocar**
1. Ingrese a **Asambleas** → **Nueva asamblea**. Cargue tipo, fecha y hora de la primera
   convocatoria (la segunda es media hora después), lugar y el orden del día, punto por punto. Para
   cada punto elija si se vota *positivo, negativo o abstención* —con la mayoría que necesita:
   absoluta, dos tercios o unanimidad— o *entre opciones*, donde gana la más votada.
2. Revise el borrador y presione **Convocar**. Desde ese momento el orden del día no cambia (solo se
   puede tratar lo que figura en él). Flay avisa a todos los propietarios en el sistema y por correo,
   con el enlace para **agregar el evento al calendario**. Si algún propietario no tiene cuenta ni
   correo, la pantalla lo indica para convocarlo por otro medio.
3. Si un propietario sin cuenta le entrega un poder en papel, regístrelo en **Poderes**.

**El día de la reunión**
1. A la hora de la primera convocatoria presione **Abrir la asamblea**. Cada presente marca
   **Estoy presente** en su teléfono; a quien no puede, acredítelo usted desde **Dirección**.
2. Designe presidente y secretario entre los presentes y presione **Verificar quórum y
   constituir**. Con más de la mitad de los coeficientes se constituye en primera convocatoria;
   media hora después, con los presentes.
3. Abra cada punto en orden. Los presentes votan desde el teléfono y el conteo se ve en vivo, por
   unidades y por coeficientes. Cargue a mano el voto de quien no tiene teléfono. Un voto emitido no
   se modifica.
4. Cierre el punto para fijar su resultado y, tratado todo el orden del día, **Finalice la
   asamblea**. Si se desconecta, otro miembro del consejo puede **Tomar la dirección**.

**El acta**
1. En **Acta**, el secretario redacta el resumen de lo debatido en cada punto.
2. Quien dirigió elige a los dos propietarios presentes que firman junto con el presidente y el
   secretario, y presiona **Enviar a firmar**: el texto queda fijo, con su huella.
3. Cada firmante confirma su contraseña y presiona **Firmar el acta**. Con las cuatro firmas, el acta
   queda en **Documentación**. A los diez días sin todas las firmas, Flay lo recuerda; un firmante que
   no puede firmar se reemplaza por otro presente.

---

## 16.4 Manual del Consorcista

Bienvenido a **Flay**, la plataforma digital de tu consorcio. Esta guía te explica cómo consultar tus expensas, auditar las cuentas del edificio, enviar reclamos y reservar los espacios comunes desde tu teléfono celular o computadora personal de manera sencilla, transparente y sin complicaciones.

> [!NOTE]
> La interfaz del consorcista está diseñada bajo estándares de accesibilidad universal y optimizada para su uso en teléfonos inteligentes a partir de 390 píxeles de ancho (iPhone, Samsung Galaxy, Xiaomi, Motorola, etc.). No requiere instalar aplicaciones pesadas desde tiendas de descarga: funciona directamente desde tu navegador web móvil habitual.

### 16.4.1 Cómo ingresar por primera vez y activar tu cuenta

Para ingresar a Flay no necesitas registrarte por tu cuenta: la administración de tu edificio te enviará una invitación personalizada a tu casilla de correo electrónico.

1. **Revisá tu correo:** Buscá un correo electrónico con el remitente **Flay — Tu consorcio online** y el asunto *«Invitación para ingresar a tu consorcio»*. Si no lo encontrás en tu bandeja de entrada principal, verificá la carpeta de correo no deseado (*Spam*).
2. **Abrí el enlace:** Hacé clic en el botón **Fijar mi contraseña**. El enlace es de uso único y tiene una validez de 72 horas por motivos de seguridad.
3. **Elegí tu contraseña secreta:**
   - La pantalla de Flay te solicitará crear tu contraseña de acceso (`/invitacion/[token]`).
   - La contraseña debe contener un mínimo de **12 caracteres** (podés usar una frase fácil de recordar con números y letras, por ejemplo: `MiEdificioSeguro2026!`).
   - **Privacidad garantizada:** Nadie más conoce tu clave, ni siquiera el administrador ni el personal técnico de la plataforma.
4. **Repetí la contraseña** en el casillero inferior para evitar errores de tipeo y hacé clic en **Entrar**.
5. **Listo:** Tu cuenta quedará activada. En los ingresos posteriores, accedé directamente desde `https://app.flay.com.ar/ingresar` con tu correo y contraseña.

---

### 16.4.2 Cómo ver y descargar tu liquidación de expensas mensual

1. Ingresá al menú **Expensas** (`/expensas`).
2. En pantalla verás la tarjeta de tu unidad funcional (por ejemplo: *Unidad Piso 3 Dpto C*).
3. La lista detalla los períodos liquidados con su fecha de vencimiento y el importe total exigible.
4. **Descarga del comprobante oficial:**
   - Hacé clic en el enlace **Descargar** (o **Descargar la expensa**).
   - Se abrirá o guardará en tu dispositivo un archivo en formato PDF idéntico a la planilla legal tradicional.
   - El documento desglosa minuciosamente:
     - El balance general de ingresos y egresos del edificio.
     - Tus gastos ordinarios asignados (a cargo del ocupante o inquilino).
     - Tus gastos extraordinarios asignados (a cargo del propietario del inmueble).
     - El interés compensatorio o de mora aplicado si existían períodos previos pendientes.
     - Tu porcentaje de copropiedad (coeficiente del departamento).

---

### 16.4.3 Cómo auditar los comprobantes de gastos del edificio

Flay implementa un modelo de transparencia total (requerimiento RF-10). Ya no es necesario concurrir a la oficina de la administración para ver las facturas físicas de los gastos del edificio: podés auditarlas desde tu casa o celular.

1. Ingresá a la sección **Gastos** (`/gastos`).
2. Utilizá el selector superior para consultar el período que deseás revisar (por ejemplo: *Agosto 2026*).
3. Verás la lista de la totalidad de facturas y abonos cargados:
   - Proveedor y número de CUIT.
   - Rubro (Luz, Agua, Limpieza, Mantenimiento de bombas).
   - Fecha de emisión e importe exacto facturado.
4. **Ver el comprobante digitalizado:**
   - Hacé clic sobre cualquier gasto para ver su detalle (`/gastos/[id]`).
   - Si el gasto cuenta con comprobante respaldatorio digitalizado, podés abrirlo o descargarlo directamente para inspeccionar la factura fiscal electrónica, el remito o la constancia de servicio emitida por el proveedor.

---

### 16.4.4 Cómo consultar tu estado de cuenta corriente

1. Ingresá a la sección **Pagos** (`/pagos`).
2. En la tarjeta correspondiente a tu unidad, verás tu estado contable consolidado:
   - **Saldo a pagar:** Si estás al día, el saldo figurará en `$ 0,00`. Si registrás saldos vencidos, se indicará la suma total exigible con sus intereses calculados.
   - **Saldo a favor:** Si en el último pago abonaste de más o se acreditó un reintegro, se indicará el monto a tu favor que se deducirá automáticamente en la próxima liquidación de expensas.
3. **Historial de movimientos:**
   - La tabla inferior te muestra cada cargo por liquidación emitida y cada pago acreditado por la administración, con indicación de fecha, concepto y medio de cobro bancario.
4. **Protección de tu privacidad (RN-13):**
   - En cumplimiento estricto de la Ley 25.326 de Protección de los Datos Personales, **ningún vecino puede ver si adeudás expensas ni vos podés ver los saldos de tus vecinos**. La nómina detallada de deudores es de acceso exclusivo para la Administración y el Consejo de Propietarios; los consorcistas únicamente pueden ver el dato global y agregado del edificio (por ejemplo: *«3 de 12 unidades en mora en el consorcio»*).

---

### 16.4.5 Cómo pagar tus expensas en línea (Mercado Pago / Checkout Pro)

Flay permite abonar las expensas mensuales de forma 100 % digital mediante la pasarela segura integrada (requerimiento **RF-28** y caso de uso **CU-17**):

1. Ingresá a la sección **Expensas** (`/expensas`) y abrí el detalle de la última expensa emitida de tu unidad (`/expensas/[detalle]`).
2. **Cálculo del saldo consolidado exigible (D-1, D-2, D-3):**
   - El sistema calcula y fija en el servidor el saldo exigible exacto, consolidando la expensa corriente emitida junto con todos los períodos anteriores adeudados y los intereses punitorios vigentes devengados (calculados sobre el saldo propio de cada mes impago sin capitalización de intereses, conforme a **RN-08**).
   - El importe no es editable por el usuario, evitando errores de tipeo o transferencias parciales incompletas. Es el mismo que muestra la expensa en «A pagar hoy», con el recargo del tramo vigente.
   - **Pasado el último vencimiento** la expensa no se puede pagar (ni en línea ni en la administración): se paga con la liquidación siguiente, que le suma el recargo más alto y la mora. La pantalla lo avisa en lugar de mostrar el botón.
3. Si la administración configuró la pasarela de cobros, verás el botón **Pagar expensas en línea**.
4. Al presionar el botón, Flay registra un intento de pago e interactúa de servidor a servidor con la pasarela para abrir el **Checkout Pro** seguro (mediante redirección externa).
5. **Aboná en la pasarela:** Completá el pago con el medio de tu preferencia (tarjeta de débito/crédito, dinero en cuenta o transferencia en Sandbox). Flay **nunca tiene acceso a los datos de tus tarjetas** (cumplimiento PCI-DSS).
6. **Acreditación e imputación instantánea (D-4):**
   - Al concluir el pago en la pasarela, regresarás automáticamente a la pantalla de tu expensa en Flay (si la instalación tiene una URL pública HTTPS configurada).
   - El sistema consulta directamente la API de la pasarela y procesa el webhook firmado criptográficamente, confirmando la cobranza en el acto.
   - El pago queda asentado bajo el medio `mercado_pago`, imputando en cascada la deuda más antigua primero y emitiendo el comprobante de cancelación. Verás el aviso accesible en verde: *«Pago acreditado e imputado correctamente. ¡Muchas gracias!»*.
   - Si la pasarela demora la acreditación, la pantalla te muestra *«Estamos verificando tu pago…»* y vuelve a consultar cada 5 segundos durante unos 10 minutos, y apenas volvés a esta pestaña, sin que tengas que recargar.
   - **Despliegue:** una `URL_PUBLICA` **HTTPS y accesible desde internet** habilita el retorno automático y el webhook de Mercado Pago, que son la vía rápida (Mercado Pago no envía webhooks ni retorna a `localhost`; en desarrollo se usa un túnel como Cloudflare Tunnel o ngrok configurado en esa variable). Sin ella el pago igual se acredita: Flay le consulta a Mercado Pago cuando volvés a la pestaña de la expensa y, en segundo plano, durante los minutos siguientes.

---

### 16.4.6 Cómo hacer un reclamo y seguir su estado en tiempo real

Si detectás un problema en el edificio (ejemplo: filtración en una pared, ascensor con ruidos anómalos, cerradura de acceso trabada o luminaria quemada):

1. Ingresá a **Reclamos** (`/reclamos`).
2. Hacé clic en el botón **Nuevo reclamo** (`ModalReclamo`).
3. Completá el formulario:
   - **Título:** Resumen breve del problema (ejemplo: *Pérdida de agua en canilla de terraza*).
   - **Ubicación:** Seleccioná si ocurre en tu propia unidad funcional o en un **Área común** (Pasillo, Hall, Ascensor, Cochera, Terraza).
   - **Urgencia:** Seleccioná según la gravedad: **Baja** (detalles estéticos), **Media** (inconvenientes funcionales que toleran espera), **Urgente** (afecta la habitabilidad) o **Crítica** (riesgo eléctrico, inundación o rotura de cerradura de calle).
   - **Descripción detallada:** Explicá con la mayor precisión qué sucede y desde cuándo.
4. Presione **Enviar reclamo**.
5. **Seguimiento transparente:**
   - En la lista de reclamos verás el estado de tu reporte en todo momento:
     - `Abierto`: Recibido por la plataforma, pendiente de revisión administrativa.
     - `Asignado`: La administración designó a un proveedor de mantenimiento o técnico matriculado.
     - `En curso`: El servicio técnico se encuentra coordinando o ejecutando la reparación física.
     - `Resuelto`: El proveedor concluyó los trabajos.
     - `Cerrado`: La administración y el consorcista prestaron conformidad.
   - Al pie del reclamo se muestra el **Historial de intervenciones**, donde podés leer los comentarios y avances informados por el técnico asignado.

---

### 16.4.7 Cómo reservar un espacio común (SUM, quincho, parrilla)

1. Ingresá a la sección **Reservas** (`/reservas`).
2. Seleccioná el espacio que deseás utilizar en el menú desplegable (por ejemplo: *Quincho con parrillero*).
3. La agenda te muestra los turnos ocupados en los próximos 60 días (indicando únicamente el número de unidad que reservó, para respetar la privacidad vecinal).
4. Presioná el botón **Reservar** (`ModalReserva`).
5. Completá los datos del evento:
   - **Fecha del evento:** Día en que se llevará a cabo.
   - **Horario:** Hora de inicio y hora estimada de finalización (respetando la duración máxima permitida por el reglamento interno).
   - **Cantidad estimada de asistentes:** No puede superar la capacidad máxima autorizada del salón.
6. Presioná **Confirmar mi reserva**.
7. **Requisito de habilitación:** Recordá que el sistema solo autoriza la confirmación de turnos a unidades funcionales que se encuentren **al día con sus expensas**. Si registrás deuda vencida, el sistema te solicitará regularizar tu estado de cuenta antes de reservar.
8. Una vez confirmada, recibirás una constancia por correo electrónico. Podés cancelar tu reserva en cualquier momento desde la misma pantalla si cambiás de planes.

---

### 16.4.8 Cómo consultar el reglamento del edificio con inteligencia artificial

¿Tenés dudas sobre el horario tope para escuchar música, las normas para mudar muebles un fin de semana o los requisitos para tener mascotas? Ahora podés preguntarle directamente al reglamento del consorcio sin tener que leer un documento legal de 80 páginas.

1. Ingresá a **Documentación** → **Preguntarle a la documentación** (`/documentos/consultar`).
2. En el campo de texto, escribí tu pregunta en tus propias palabras cotidianas:
   - *«¿Hasta qué hora puedo usar el SUM los días viernes?»*
   - *«¿Cuáles son las reglas para ingresar con bicicletas por el ascensor?»*
   - *«¿Cómo se autoriza una mudanza en el edificio?»*
3. Presioná el botón **Preguntar**.
4. **Respuesta fundamentada con citas legales verificables:**
   - La inteligencia artificial de Flay busca en los artículos indexados del reglamento de copropiedad y redacta una respuesta clara e inmediata.
   - **Garantía de veracidad (Principio IV):** El sistema **nunca inventa información**. Cada respuesta incluye la lista de **Fuentes**, indicando el nombre del documento oficial, la página exacta y el fragmento del cual proviene el dato (por ejemplo: *Reglamento Interno Las Heras 2140, página 14, fragmento 3*).
   - Si hacés una pregunta sobre algo que no está legislado en los documentos del consorcio, el sistema te responderá honestamente: *«No lo encontramos en la documentación cargada. Si creés que debería estar, avisale a la administración»*.
5. Al pie de la respuesta, indicá si te sirvió presionando **Sí** o **No** para ayudar a mejorar el sistema.

---

### 16.4.9 Gestión de datos personales y preferencias de notificación

1. Hacé clic en tu nombre en la barra de navegación superior y seleccioná **Mi perfil**.
2. Podés verificar y actualizar:
   - Tu número de teléfono celular de contacto ante urgencias edilicias.
   - Tu correo electrónico principal.
   - Las preferencias de avisos por correo electrónico (notificación de emisión de expensas, aviso de novedades publicadas o recordatorio de reserva de SUM).

---

### 16.4.10 Cómo participar de una asamblea

1. **La convocatoria.** Te llega un aviso con la fecha, el lugar y el orden del día. Tocá **Agregar a
   Google Calendar** o **Descargar .ics** para agendarla.
2. **Si no podés ir**, en la asamblea tocá **Poderes**, elegí tu unidad y a la persona que va a votar
   por vos (por ejemplo, tu inquilino) y **Otorgá el poder**. Vale solo para esa asamblea y lo podés
   revocar hasta que se abra.
3. **En la reunión**, abrí la asamblea en el teléfono y tocá **Estoy presente**. Cuando se abre un
   punto, aparece solo en tu pantalla: elegí tu voto. Se vota por unidad, y podés cambiar el voto
   hasta que se cierre el punto. Si tu unidad debe más expensas de las que admite el reglamento, figura sin voto.
4. **Si te toca firmar el acta**, te llega el aviso: entrá, revisala y firmala con tu contraseña.
5. **Si estuviste ausente** y el consorcio cuenta la mayoría sobre el total, puede llegarte el aviso de
   una *decisión provisoria*. Tenés quince días para **Oponerte** desde la asamblea; si no lo hacés,
   la decisión queda firme.

---

## 16.5 Guía Rápida de una carilla (Formato cartelera física)

La siguiente hoja resumen está formateada y maquetada para su impresión directa en hoja A4 y su fijación en la cartelera física del hall de entrada de los edificios administrados por Grupo Delta.

```
====================================================================================================
                        FLAY — TU CONSORCIO ONLINE
                     Portal Oficial de Autogestión Consorcial
====================================================================================================

Estimado/a vecino/a:
Le recordamos que nuestro consorcio cuenta con la plataforma digital Flay para gestionar expensas,
pagos, reclamos y reservas desde cualquier computadora o teléfono inteligente.

----------------------------------------------------------------------------------------------------
PASO 1: ACCESO AL PORTAL DIGITAL
----------------------------------------------------------------------------------------------------
• Dirección web de acceso directo: https://app.flay.com.ar/ingresar
• Ingrese con su correo electrónico registrado y su contraseña personal de al menos 12 caracteres.
• ¿Primer ingreso o extravió su contraseña? 
  Comuníquese con la administración para recibir un enlace seguro de restablecimiento por correo.
• Acceso móvil ágil: Puede ingresar directamente desde el navegador de su teléfono celular 
  (no requiere descargar aplicaciones pesadas de ninguna tienda).

----------------------------------------------------------------------------------------------------
PASO 2: EXPENSAS, COMPROBANTES Y PAGOS
----------------------------------------------------------------------------------------------------
• Descarga de Expensas: En la sección "Expensas" descargue su liquidación oficial en PDF con el
  desglose de gastos ordinarios (a cargo del ocupante) y extraordinarios (a cargo del propietario).
• Auditoría Transparente: En "Gastos" examine todas las facturas y comprobantes digitalizados 
  de los servicios, reparaciones y seguros contratados en el edificio.
• Registro de Pagos: Tras realizar su transferencia o depósito bancario, verifique su imputación
  inmediata en la sección "Pagos" y conserve su recibo foliado digital.

----------------------------------------------------------------------------------------------------
PASO 3: CONVIVENCIA, RECLAMOS Y RESERVAS
----------------------------------------------------------------------------------------------------
• Reclamos de Mantenimiento: En la pestaña "Reclamos" informe cualquier desperfecto edilicio 
  (plomería, electricidad, ascensor) y siga en vivo el avance del proveedor técnico asignado.
• Reserva de Espacios Comunes: Reserve el SUM o la parrilla desde "Reservas". Recuerde que para 
  confirmar un turno el departamento debe encontrarse al día con sus expensas reglamentarias.
• Consultas Inteligentes al Reglamento: En "Documentación" haga preguntas en lenguaje cotidiano 
  (horarios de descanso, mudanzas, mascotas) y reciba respuestas con cita exacta del artículo legal.

====================================================================================================
ADMINISTRACIÓN: Grupo Delta S.R.L. | Santa Fe 1440, Rosario | Tel: (0341) 425-XXXX
GUARDIA DE EMERGENCIAS TÉCNICAS (24 HS): (0341) 155-XXXXXX | Correo: contacto@grupodelta.com.ar
====================================================================================================
```

---

## 16.6 Formato de entrega y distribución de la documentación

La estrategia de distribución documental de Flay garantiza que cada grupo de interés disponga del soporte adecuado según sus hábitos de trabajo y requerimientos legales.

| Formato | Destinatarios primarios | Canal de acceso y soporte | Frecuencia de actualización |
|---|---|---|---|
| **Manual integral en PDF interactivo** | Administradores, contadores y auditores externos | Descargable desde la barra superior del sistema (`/documentos`) o repositorio Git | En cada cierre de versión semántica (*Minor/Major*) |
| **Ayuda contextual interactiva en plataforma** | Administradores, operadores y consorcistas | Integrada dentro de cada formulario y modal de Next.js mediante leyendas semánticas, textos de ayuda (`.ayuda`) y etiquetas de advertencia (`.etiqueta-precargado`) | Continua y sincronizada con el código fuente |
| **Guía rápida plastificada en cartelera física** | Consorcistas, inquilinos, personal de maestranza y encargados | Lámina A4 fijada en la vitrina de planta baja y ascensores de cada consorcio | Anual o ante cambios en las vías de comunicación de la administración |
| **Repositorio abierto de documentación técnica** | Docentes de la cátedra de Proyecto Final y equipo de desarrollo | Directorio `docs/entrega-final/` en formato Markdown versionado | Vinculada al ciclo de integración continua (CI) |

---

## Referencias normativas y trazabilidad con la arquitectura

El contenido de este manual implementa y garantiza la trazabilidad con los requerimientos de la cátedra, los contratos del sistema y el marco regulatorio vigente:

1. **Requerimientos Funcionales (RF):**
   - `RF-01`, `RF-02`, `RF-03`: Alta de consorcios, padrón de unidades funcionales y gestión de personas (§ 16.2.2 y § 16.2.3).
   - `RF-04`, `RF-05`: Catálogo de rubros, proveedores y archivo de comprobantes (§ 16.2.4 y § 16.3.1).
   - `RF-06`: Digitalización y carga asistida de comprobantes con extracción por visión computacional (§ 16.3.1).
   - `RF-07`, `RF-08`: Liquidación de expensas, distribución de gastos y emisión de expensas en PDF (§ 16.2.5).
   - `RF-09`, `RF-10`: Registro de cobranzas, imputación de pagos y auditoría pública de comprobantes (§ 16.2.6 y § 16.4.3).
   - `RF-11`, `RF-12`, `RF-13`: Gestión de reclamos, seguimiento por estados e historial de intervenciones (§ 16.2.7 y § 16.4.6).
   - `RF-14`: Triage de reclamos asistido por modelos de lenguaje (§ 16.3.3).
   - `RF-15`, `RF-16`: Administración de espacios comunes y régimen de reservas con regla de no morosidad (§ 16.2.8 y § 16.4.7).
   - `RF-18`, `RF-19`: Publicación de circulares, novedades y archivo de documentación reglamentaria (§ 16.2.9).
   - `RF-20`: Búsqueda documental semántica y consulta interactiva con citas verificables (§ 16.4.8).
   - `RF-21`: Panel de analítica estratégica con 6 indicadores de gestión y refresco de vistas materializadas (§ 16.2.10).
   - `RF-28`: Pago en línea de expensas mediante pasarela de cobro externa integrada con redirección y webhook criptográfico (§ 16.2.6 y § 16.4.5).

2. **Requerimientos No Funcionales (RNF):**
   - `RNF-01`: Interfaz de usuario responsiva adaptable a pantallas de teléfonos móviles desde 390 px.
   - `RNF-03`: Aislamiento multi-inquilino estricto por consorcio en la capa de datos.
   - `RNF-06`, `RNF-07`: Presupuestos de rendimiento (consultas en menos de 2 s; liquidación de 100 unidades en menos de 30 s).
   - `RNF-10`: Redacción de mensajes comprensibles para el usuario final sin jerga técnica interna.
   - `RNF-11`: Accesibilidad web conforme a las pautas WCAG 2.1 nivel AA.
   - `RNF-13`: Protección de datos personales conforme a la Ley 25.326 de la República Argentina.
   - `RNF-14`: Degradación elegante ante fallas o indisponibilidad temporal de los servicios automáticos de IA.
   - `RNF-15`: Independencia e intercambiabilidad de los proveedores de servicios externos.

3. **Reglas de Negocio Vinculantes (RN § 7.2):**
   - `RN-01`: Coeficientes de unidades suman exactamente 100,00000000 % con verificación obligatoria antes de liquidar.
   - `RN-02`: Vigencia histórica de coeficientes inmutable hacia el pasado en `DetalleLiquidacion`.
   - `RN-03`: Pertenencia estricta de gastos a un solo consorcio y período, con inmutabilidad al cerrar el período.
   - `RN-04`, `RN-05`: Diferenciación legal entre expensas ordinarias (ocupante) y extraordinarias (propietario) conforme a Ley 27.551.
   - `RN-06`: Período liquidable una sola vez; corrección mediante anulación e índice único parcial en base de datos.
   - `RN-07`: Cuadratura al centavo con asignación del ajuste de redondeo a la unidad de mayor coeficiente y tolerancia cero.
   - `RN-08`: Imputación automática a la deuda más antigua, amortizando intereses punitorios primero y capital después, calculados sobre el saldo propio de cada liquidación impaga sin capitalización de intereses.
   - `RN-09`: Prohibición de ocupaciones vigentes superpuestas del mismo tipo en una misma unidad.
   - `RN-10`: Prohibición de reservas horarias superpuestas sobre un mismo espacio común.
   - `RN-11`: Responsable asignado obligatorio para reclamos a partir del estado de asignación.
   - `RN-12`: Aislamiento de consultas por habilitación vigente de consorcio.
   - `RN-13`: Nómina de deudores confidencial para Administrador y Consejo; consorcistas solo ven el agregado.
   - `RN-14`: Prohibición de impacto económico directo de servicios automáticos sin confirmación humana explícita.
   - `RN-15`: Auditoría obligatoria e inviolable por disparadores de base de datos sobre operaciones económicas.
   - `RN-22`: Un consorcio, espacio o documento con historia no se borra: se archiva y se restaura; el consorcio archivado queda en solo lectura.

4. **Fuentes documentales del proyecto:**
   - [`CLAUDE.md`](file:///C:/Users/march/source/repos/proyecto-final/CLAUDE.md): Directivas técnicas e invariantes de desarrollo.
   - [`.specify/memory/constitution.md`](file:///C:/Users/march/source/repos/proyecto-final/.specify/memory/constitution.md): Principios no negociables de aislamiento, exactitud monetaria y gobierno.
   - [`docs/entrega-3/12-diseno.md`](file:///C:/Users/march/source/repos/proyecto-final/docs/entrega-3/12-diseno.md): Casos de uso `CU-01` a `CU-17`, diagramas de flujo y arquitectura en capas.
   - [`docs/entrega-final/17-cronograma-capacitacion.md`](file:///C:/Users/march/source/repos/proyecto-final/docs/entrega-final/17-cronograma-capacitacion.md): Plan de capacitación y articulación con Grupo Delta.
