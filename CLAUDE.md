# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) and, via `AGENTS.md`, to OpenCode when working with code in this repository.

## Qué es este repositorio

**Flay — Tu consorcio online**: sistema web de administración de consorcios de propiedad horizontal.
Proyecto Final de Ingeniería en Sistemas de Información (UTN FRRo, cursada 2026), de Lautaro
Marchetti y Franco Ferrero.

Existen `docs/` (los 18 puntos del cronograma de la cátedra, con introducción, conclusiones,
bibliografía y dos anexos, unificados en `docs/pdf/Flay-documentacion-completa.pdf`), el andamiaje de Spec Kit
(`.specify/`, `.claude/skills/speckit-*`) y, desde `001-andamiaje`, el proyecto Next.js con la
estructura por capas. El código se construye en tres iteraciones durante 2026.

El idioma del proyecto es **español**: documentación, nombres de entidades, mensajes de commit y
comunicación. Mantenerlo.

## Comandos

`npm run verificar` es la **puerta única**: nada del repositorio invoca otra cosa. Encadena
`format:check` → `lint` → `typecheck` → `test:dominio` → `db:deploy` → `db:drift` →
`test:integracion` → `build` → `test:e2e`, en ese orden, para que lo que no necesita base falle en
el primer minuto.

**El check `verificar` del PR corre más que `npm run verificar`, y lo que sobra es lo que más seguido
voltea el PR.** `.github/workflows/verificacion.yml` encadena, *después* del gate: `npm run test:a11y`,
`npm run docs:versiones` (**FR-023**), un escaneo de secretos y `npm audit --omit=dev --audit-level=high`.
Antes de pushear, además del gate:

- **Formatear.** `format:check` es el primer eslabón y cae con un solo salto de línea que Prettier
  habría metido, antes de compilar o testear nada. Si no vas a correr el gate entero, `prettier --write .`
  sí o sí.
- **Tocar una dependencia ⇒ tocar el § 14.1.** `npm run docs:versiones` compara `docs/entrega-final/
  14-codificacion.md` § 14.1 contra `package-lock.json` al pie de la letra: subís `next` y no mencionás
  la versión nueva en el doc, falla. Corré `docs:versiones` después de cualquier `npm install`.
- **`npm audit` no está en el gate.** Un aviso crítico recién publicado sobre una dependencia de
  producción (típicamente `next`) rompe **todos** los PRs hasta que se sube la versión parcheada —y eso
  arrastra el § 14.1 por el punto anterior—. Corré `npm audit --omit=dev --audit-level=high` antes de pushear.
- **gitleaks escanea los commits, no el árbol.** Un secreto de mentira que ya se commiteó voltea el PR
  aunque después lo borres: hay que tocar `.gitleaks.toml`, no el archivo. Los secretos ficticios de las
  pruebas van en una variable `secreto…` o `accessToken` bajo `pruebas/` (la única excepción que tiene);
  con otro nombre, caen. Antes de pushear: `docker run --rm -v "$PWD:/repo" ghcr.io/gitleaks/gitleaks:v8.24.3
  detect --source /repo --log-opts="--no-merges --first-parent main..HEAD" --redact` (en Git Bash, con
  `MSYS_NO_PATHCONV=1` y `$(pwd -W)`).

| Guion | Para qué |
|---|---|
| `npm run dev` | Servidor de desarrollo |
| `npm run lint` / `format:check` / `typecheck` | Análisis estático; `lint` incluye `flay/sin-aritmetica-monetaria` |
| `npm run test:dominio` | Vitest sin base de datos (SC-002) |
| `npm run test:integracion` | Vitest contra la base local |
| `npm run test:e2e` / `test:a11y` | Playwright escritorio + teléfono 390×844 / axe A/AA |
| `npm run db:deploy` / `db:drift` | Migraciones y detección de deriva |
| `npm run semilla:arranque` | Único administrador inicial, con la clave en variable de entorno |
| `npm run semilla` | Rubros, el juego de § 13.4 (dos consorcios de 12 y 96 unidades) y la demo: dos edificios más, proveedores, seis meses liquidados con pagos, reclamos, reservas y novedades. Corre con `vite-node` porque usa los casos de uso reales |
| `npm run semilla:volumen` | 10.800 gastos anuales para medir con datos de verdad |
| `npm run medir:p95 [ruta]` | Arnés de RNF-06; entra por el formulario si la ruta es del panel |
| `npm run medir:liquidacion` | RNF-07: liquidación de 100 unidades, cinco corridas bajo 30 s |
| `npm run validar:planillas` | SC-005: el motor contra las tres liquidaciones reales, al centavo, sin base |

Base local: `docker run -d --name flay-db -p 5432:5432 -e POSTGRES_PASSWORD=flay_local -e POSTGRES_DB=flay pgvector/pgvector:0.8.6-pg18`.
Variables en `.env` (nunca versionado); plantilla en `.env.example`. `DATABASE_URL` es la cadena de
`flay_app` y `DIRECT_DATABASE_URL` la de `flay_owner`: la aplicación no tiene DDL, las migraciones sí.

Las fixtures de `pruebas/fixtures-negativas/` **deben** fallar: quedan fuera de `lint` y `typecheck`,
y las corre `pruebas/integracion/fixtures-negativas.spec.ts` afirmando el mensaje esperado.

Spec Kit está instalado con scripts PowerShell (`--script ps`). Flujo de trabajo para funcionalidad
nueva, vía skills: `/speckit-constitution` → `/speckit-specify` → `/speckit-plan` → `/speckit-tasks`
→ `/speckit-implement`. Opcionales: `/speckit-clarify` (antes de plan), `/speckit-analyze`,
`/speckit-checklist`.

## Cómo está organizada la documentación

`docs/README.md` es el índice con el estado de cada documento.
`docs/requisitos-catedra.md` es la **fuente de verdad**: consigna transcripta y mapeo punto→documento.

El detalle que no entra en el cuerpo vive en dos anexos: el diccionario de datos de § 7.4 en
`docs/anexo-a-diccionario-de-datos.md` y el conteo de puntos de función de § 9.2–9.6 y § 9.14 en
`docs/anexo-b-conteo-puntos-de-funcion.md`. La bibliografía es una sola, `docs/bibliografia.md`, y
los documentos citan (Autor, año).

Los directorios `entrega-1/`, `entrega-2/`, `entrega-3/`, `entrega-final/` corresponden a las cuatro
entregas académicas; los archivos llevan el número del punto de la consigna (`07-`, `12-`, …). Las
cuatro entregas (puntos 1–18) están completas. Las cifras de planificación (puntos 6, 9, 10 y 14.5)
salen del plan vigente de § 9.14, con la razón recalibrada al cierre de la iteración 1: si cambia el
alcance, se recalcula desde ahí.

Convenciones al editar docs:

- Diagramas en **Mermaid** (renderizan en GitHub). Sin acentos ni caracteres especiales dentro de los
  nodos Mermaid — el resto del texto sí los lleva.
- Cada documento abre citando el requisito de la cátedra en un blockquote.
- Al cambiar el estado de un documento, actualizar la tabla de `docs/README.md` y la de `README.md`.
- Nunca romper las referencias cruzadas entre puntos (`punto 5.5`, `§ 9.11`, `RN-07`): son la
  trazabilidad que la cátedra evalúa.

### Códigos de trazabilidad

Se usan en toda la documentación y deben usarse en el código y en los mensajes de commit:

| Prefijo | Significado | Dónde se define |
|---|---|---|
| `RF-nn` | Requerimiento funcional | `docs/entrega-1/04-alternativas-solucion.md` |
| `RNF-nn` | Requerimiento no funcional | idem |
| `RN-nn` | Regla de negocio | `docs/entrega-3/07-analisis-de-datos.md` § 7.2 |
| `RT-nn` | Riesgo técnico | `docs/entrega-3/11-analisis-de-riesgos.md` |
| `CU-nn` | Caso de uso | `docs/entrega-3/12-diseno.md` § 4 |

## Arquitectura comprometida

Definida en `docs/entrega-3/12-diseno.md`. Lo esencial:

**Arquitectura en capas dentro de un despliegue único** (no microservicios — decisión deliberada por
la capacidad del equipo, punto 5.5). Presentación → Aplicación → Dominio; Aplicación e Infraestructura
al costado. La regla de dependencia apunta al dominio: **el dominio define interfaces y la
infraestructura las implementa**; el dominio no conoce la base de datos ni el entorno web. Esto es lo
que permite probar la liquidación sin base de datos.

- **Presentación**: vistas y formularios. Sin reglas de negocio, sin acceso directo a la base.
- **Aplicación**: orquesta casos de uso, verifica autorización por rol y por consorcio, abre
  transacciones, registra auditoría. Sin cálculos de negocio.
- **Dominio**: RN-01 a RN-26 — prorrateo, intereses, imputación, asambleas.
- **Infraestructura**: repositorios, ORM, almacenamiento de objetos, correo, servicios externos.

### Stack

Decidido y justificado en `docs/entrega-final/14-codificacion.md` § 14.1: **TypeScript sobre
Next.js**, PostgreSQL administrado con `pgvector`, Prisma, Zod, Auth.js + Argon2id,
`@react-pdf/renderer`, Recharts, Vitest + Playwright, ESLint + Prettier.

Los documentos de **análisis y diseño** (puntos 1 a 12) describen capacidades, no marcas, y deben
seguir así: la consigna pide la elección de producto en el punto 14, no antes. **No introducir
nombres de producto en `docs/entrega-1/` a `docs/entrega-3/`.**

El punto 14.3 (proveedor de servicios de IA) está decidido en § 14.3, tras las pruebas de concepto
de § 8.4.3.

**TypeScript no tiene decimal nativo** — es el único criterio que el lenguaje elegido incumple, y
§ 14.1 lo declara con cinco medidas de contención verificables. Las dos operativas al escribir
código: ninguna firma pública del dominio acepta ni devuelve `number` para dinero (se usa
`Prisma.Decimal`), y los importes se serializan hacia la interfaz como cadena, nunca como número.

### Invariantes que no se negocian

Estas atraviesan todo el sistema; violarlas es un defecto, no una preferencia de estilo:

1. **Aislamiento por consorcio en la capa de acceso a datos, no en cada consulta** (RN-12, RT-04). Un
   filtro olvidado expone datos ajenos. Se aplica en un solo lugar para que olvidarlo sea imposible.
2. **Aritmética decimal de precisión fija para todo importe. Punto flotante prohibido para dinero.**
   Coeficientes con ocho decimales; deben sumar exactamente 100,000000 %.
3. **Redondeo solo al final de cada importe unitario**, nunca en pasos intermedios. La diferencia se
   asigna a la unidad de mayor coeficiente, en un campo propio y auditable. Una diferencia mayor a un
   centavo por unidad **aborta** la liquidación: eso no es redondeo, es un defecto.
4. **Ninguna salida de un servicio automático impacta un dato económico sin confirmación humana**
   (RN-14). `ExtraccionComprobante` es una entidad separada de `Gasto`; el gasto nace al confirmar.
5. **Cada interfaz de IA del dominio** (`ExtractorDocumental`, `ClasificadorTexto`,
   `GeneradorVectores`, `GeneradorRespuesta`, `AgenteConversacional`, `RedactorActa`, `LectorDeConfiguracion`) **tiene tres implementaciones**: la del proveedor, una
   determinística para pruebas y una nula para degradación (RNF-14, RNF-15).
6. **Auditoría por disparadores de base de datos** (RN-15), sin permisos de update/delete para el
   usuario de la aplicación: ninguna ruta de código puede omitirla.
7. **Migraciones versionadas en el repositorio.** Ningún cambio manual sobre la base.
8. **Ningún dato personal identificatorio (PII) sale hacia proveedores externos de IA** (RNF-13,
   § 5.3.2, § 7.8). Nombres y apellidos de personas físicas, correos, teléfonos, DNI/CUIL,
   `personaId`/`usuarioId` y enlaces firmados nunca integran el contexto ni los resultados de
   herramientas enviados al modelo. Toda lectura del asistente pasa por proyección explícita y
   `sanitizarParaModelo()` (`src/dominio/asistencia/privacidad.ts`), las nóminas de personas quedan
   excluidas del chat y las pruebas canario en `pruebas/integracion/asistente.spec.ts` lo verifican.

## Proceso de desarrollo

Definido en `docs/entrega-3/08-metodologia-desarrollo.md`: iterativo e incremental, tres iteraciones
(Núcleo → Liquidación → Servicios y análisis), con prácticas ágiles seleccionadas explícitamente.

- Una rama por requerimiento, integrada por pull request **con revisión obligatoria** del otro
  integrante. La rama principal siempre desplegable.
- Mensajes de commit que referencian el código de requerimiento (ej. `RF-07`).
- Versionado semántico, etiqueta por iteración cerrada.
- **TDD obligatorio** en liquidación, prorrateo, intereses e imputación de pagos. Opcional en el resto.

La **definición de terminado** (§ 8.3.4) tiene ocho condiciones. Las que se olvidan más seguido:
autorización por rol y consorcio verificada, funciona en teléfono (RNF-01), mensajes de error
comprensibles (RNF-10), auditoría registrada si toca datos económicos, documentación actualizada.

## Lo que no se adivina leyendo el código

Treinta y cinco decisiones que costaron una vuelta y conviene no volver a tomar desde cero:

1. **El orden de las semillas y las pruebas.** `npm run test:integracion` **vacía** las tablas de
   negocio, semilla incluida: en una base compartida no hay forma de distinguir lo sembrado de lo
   que dejó una corrida anterior. Se siembra y se mide, nunca al revés. Y al revés de verdad no
   funciona: la limpieza de los tests (`limpiar()` en `pruebas/integracion/ayudas.ts`) borra
   `Periodo` **sin** `.catch`, y los datos de `npm run semilla` traen liquidaciones reales con sus
   pagos, detalles e intereses; esa fila de `Periodo` no cae y `limpiar()` **explota por FK**,
   abortando el `afterEach` y dejando que cada test siguiente acumule basura (decenas de consorcios
   fantasma, cientos de fallos). Si pasó: `prisma migrate reset --force --skip-seed`, y como el
   reset no puede recrear la extensión `vector` (pide superusuario), antes correr
   `CREATE EXTENSION IF NOT EXISTS vector` (+ `btree_gist`, `pgcrypto`) como `postgres`, después
   `prisma migrate deploy` y recién ahí `npm run semilla`.
2. **La bitácora no se limpia.** `flay_app` no tiene `DELETE` sobre `BitacoraAuditoria`, así que una
   prueba que intente vaciarla falla —y eso es exactamente lo que SC-008 promete—. Cada prueba de
   auditoría se acota a las filas de su propia corrida.
3. **`fn_auditar()` guarda los `NUMERIC` como número JSON**, no como cadena. En la base los dígitos
   quedan enteros, pero leídos desde JavaScript pasan por punto flotante. Para los rangos de esta
   etapa no se pierde nada; si alguna vez la bitácora se lee para reconstruir dinero, hay que
   castear a texto en el disparador.
4. **`sinConsorcio(...)`** existe porque la extensión de aislamiento inyecta `consorcio_id` en
   tiempo de ejecución pero el tipo generado igual lo exige. Es el único lugar donde esa diferencia
   está dicha; no se replica con un `as` en cada alta.
5. **`src/aplicacion/dependencias.ts` es el punto de composición.** Presentación no puede importar
   infraestructura (§ 12.1.2) y los casos de uso reciben reloj, derivador, repositorio y almacén por
   parámetro para poder probarse con dobles. Un caso de uso que importa su implementación deja de
   ser probable: pasó con los comprobantes y hubo que revertirlo.
6. **`trustHost: true` en Auth.js** no es un descuido: el despliegue termina en un único proxy
   conocido y no hay proveedor externo con URL de retorno. Sin eso, `npm run start` local falla con
   `UntrustedHost` mientras que en Vercel funciona, que es la peor forma de romperse.
7. **El padrón se carga entero de una vez.** Unidad por unidad la suma nunca daría 100 y cada alta
   sería un rechazo (FR-011c). Por eso existe `cargarPadron` y no un alta simple.
8. **La vigencia anterior cierra el día *antes*** de que abra la nueva. Cerrarla el mismo día hace
   que ese día cuenten las dos filas y la historia sume doble; lo atrapó el disparador histórico y
   la cuenta la hace el dominio, en un solo lugar.
9. **La cola de pendientes usa el reloj de la base, no el del proceso.** `proximo_intento` se
   compara contra `now()` de la base, así que `encolar` inserta en SQL sin esa columna y
   `reintentarAhora` la escribe con `now()`. Con el reloj del proceso —el cliente de Prisma resuelve
   `@default(now())` en la aplicación— contra una base administrada hay décimas de segundo de
   desfase, y un trabajo recién encolado queda vencido en el futuro: el drenaje siguiente no lo ve.
   En integración continua no se nota, porque la aplicación y la base comparten máquina.
10. **Las tablas sin `consorcio_id` se alcanzan por su padre aislado, nunca directo.**
    `DetalleLiquidacion`, `InteresLiquidado`, `PagoImputacion` y `CoeficienteHistorico` no llevan
    la columna, así que la extensión no las filtra: `prisma.detalleLiquidacion.findMany(...)` trae
    los detalles de **todos** los consorcios. Se consulta `prisma.liquidacion.findMany({ include:
    { detalles } })`, que sí está aislada. Lo encontró una prueba de extremo a extremo con dos
    consorcios en paralelo diciendo «4 de 2 unidades en mora»; es RT-04 tal cual.
11. **Dentro de una transacción, las filas se escriben por lote.** Prisma corta una transacción
    interactiva a los 5 s, y cien `create` de a uno contra la base remota son cien viajes de
    ~250 ms. `cargarPadron` y `liquidarPeriodo` generan los identificadores en memoria y usan
    `createMany`: dos sentencias, no doscientas. La semilla ya lo hacía; los casos de uso no.
12. **El candado de la emisión doble es un índice único parcial**, `UNIQUE (periodo_id) WHERE
    estado = 'vigente'`, no el estado del período. Lo que se anula es la `Liquidacion`, y
    sólo la **última vigente** (`LiquidacionNoEsLaUltima`, RN-06): una posterior ya arrastró su deuda en
    `deudaAnterior`. Anular **reabre el período a `abierto`** en la misma transacción, para corregir los
    gastos y reemitir; la máquina de estados genérica sigue estricta (`liquidado: []`) y `liquidarPeriodo`
    ya no tiene el atajo de reemitir desde `liquidado`. Corregir un mes anterior a la última liquidación va
    como ajuste en el período siguiente.
13. **El interés se guarda desglosado** en `InteresLiquidado`, una fila por liquidación impaga con
    capital, tasa y meses. El total solo no se puede rehacer: apenas llega un pago posterior, ya no
    se sabe qué estaba impago al emitir.
14. **La generación de documentos se dispara a mano, acotada a 20 s por disparo.** Contra la base
    remota cada disparo cierra unos sesenta; los 96 del consorcio grande salen en dos. El drenaje
    oportunista de la cola sigue funcionando como red, pero solo no alcanza sin que alguien navegue.
15. **El comprobante suelto vive en la extracción.** Al subir un comprobante antes de guardarlo como gasto,
    el archivo y sus datos extraídos viven en `ExtraccionComprobante` con `clave_objeto`. La confirmación
    humana crea el `Gasto` y el `Comprobante` en una única transacción, y calcula `campos_corregidos`
    por diferencia. Si la extracción se descarta, el gasto nunca existió.
16. **Las dos consultas SQL fuera de la extensión de aislamiento.** Las vistas materializadas de
    indicadores (`v_morosidad_consorcio`, `v_gasto_rubro_periodo`, etc.) y el refresco (`REFRESH
    MATERIALIZED VIEW`) operan fuera de la extensión de Prisma porque son vistas globales agregadas
    por consorcio. El filtrado por `consorcio_id` debe ser explícito en el `WHERE` de la consulta SQL
    directa (`prisma.$queryRaw`), garantizando que jamás se filtre información entre consorcios.
17. **La abstención la decide el generador y no el umbral.** En la consulta documental asistida (`RF-20`),
    la respuesta de abstención («no lo encontramos en la documentación cargada») no se decide por un
    corte rígido de similitud de vectores en la aplicación: la emite el modelo generativo (`sinRespaldo:
    true`) al constatar que los fragmentos recuperados no contienen sustento fáctico para responder la
    pregunta, asegurando citas verificables.
18. **La cola absorbe cinco tipos de trabajo.** La tabla `Pendiente` no sólo encola avisos de correo:
    procesa `indexar_documento` (extracción de texto, fragmentación y cálculo de vectores con reintentos),
    `extraccion_comprobante` (análisis estructurado con IA), `triage_reclamo` (clasificación de rubro y
    urgencia), `sugerir_configuracion` (lectura de reglamentos, actas y contratos) y avisos de
    notificación, desacoplando cualquier demora o caída de servicios externos del
    ciclo de petición del usuario.
19. **El consorcio vive en la ruta, no en la galleta.** `/consorcios/[consorcio]/<sección>`;
    `conConsorcio(consorcioId, titulo)` es el único punto que valida el id contra el alcance, y
    `consorciosAlAlcance` está cacheado por pedido porque lo piden el armazón y la página. La galleta
    `flay_consorcio` solo recuerda el último usado para `/` y para las direcciones viejas
    (`[...ruta]/page.tsx`), y se sigue validando contra el alcance al leerla. No la escribe solo el
    selector: `RecordarConsorcio`, montado por el layout del consorcio, hace `POST
    /api/consorcio-activo` al abrir uno. **No va en `src/middleware.ts`**: Next le saca al
    middleware las cabeceras de RSC, así que ahí una precarga de `<Link>` no se distingue de una
    navegación, y cada tarjeta de la lista de consorcios pisaba la galleta al precargarse. Un
    efecto solo corre en lo que se montó. El middleware se quedó con `x-flay-ruta`, la ruta pedida
    que usa `irAIngresar` para volver después de ingresar. Las listas de secciones van en `secciones.ts` sin `'use client'`:
    importar un valor de un módulo cliente desde un componente servidor da `undefined`.
20. **La bandeja y el resumen están en la lista blanca de `filtro-unico.spec.ts`.** La bandeja
    cruza consorcios con `consorcio_id IN (...)` armado desde `misConsorcios`, nunca desde un
    parámetro; el resumen lee la cabecera del consorcio por su id, como `ver-consorcio`. Cualquier
    otro archivo que escriba el filtro a mano rompe SC-003.
21. **El sondeo de la carga asistida es también el motor.** `EnVivo` (`src/app/(panel)/en-vivo.tsx`)
    hace `router.refresh()` cada 3 s mientras hay extracciones `pendiente`; cada refresco pasa por
    el armazón del panel, cuyo `after()` drena la cola. Sin una pestaña abierta, la extracción
    espera al próximo pedido de cualquier usuario o al botón de la bandeja. No hay cron ni proceso
    aparte, y no hace falta: el que mira es el que empuja.
22. **El período no se abre a mano.** Nace con el primer gasto que se le imputa: el alta de gasto
    lleva un `<input type="month">` y la acción resuelve `periodoPara(anio, mes)`, que devuelve el
    existente o lo crea. Cerrar, liquidar y anular siguen siendo explícitos. Un mes ya cerrado o
    liquidado rechaza el gasto (RN-03) igual que antes.
23. **La unidad dada de baja sigue en la tabla.** `editarPadron` la deja con coeficiente cero y
    `bajaDesde`: borrarla rompería la suma histórica y su historia económica. Por eso quien lee el
    padrón *vigente* —liquidar, reservar, reclamar, ocupar, dirigir una novedad— filtra
    `bajaDesde: null`; quien lee historia (una expensa vieja) no. Una consulta nueva sobre
    `prisma.unidad` que se olvida el filtro no rompe la suma, pero ofrece una unidad que ya no está.
24. **El resultado de una acción es un toast, y viaja en la dirección.** La acción redirige con
    `conHecho(ruta, clave)` o `conError(ruta, texto)` (`src/app/aviso-en-url.ts`), que escriben
    `?hecho=`/`?error=` más `aviso=<único>`: sin ese valor, la misma acción repetida dos veces
    seguidas terminaba en la misma dirección y la pila no volvía a avisar. Lo dibuja `PilaDeAvisos`
    (`src/app/avisos.tsx`), montada una sola vez en el layout raíz —así alcanza al panel, al ingreso
    y a la landing—. Los textos de éxito viven en el diccionario `HECHO` de `aviso-en-url.ts`, sin
    `'use client'` para que lo importen las acciones: antes estaban repetidos en cada página de
    destino, con una bandera distinta por acción y `?registrado=1` queriendo decir dos cosas. Un componente cliente
    que no navega avisa con `avisar(texto, tono)`; es un emisor de módulo, no un contexto, para poder
    importarlo sin envolver el árbol. El éxito se va a los 8 s; el problema queda hasta que se lo
    cierra. **El parámetro se queda en la dirección a propósito**: sacarlo con `history.replaceState`
    pisa cualquier navegación que el router tenga en vuelo —Next vuelve a aplicar su URL y el árbol
    queda suspendido, con la pantalla en blanco—, y da igual hacerlo al mostrar el aviso que al
    cerrarlo, porque el momento no se elige desde ahí.
25. **El banner dentro de la pantalla no desapareció, y no es lo mismo que el toast.** Sigue siendo
    `.aviso` lo que describe el estado de lo que se está mirando («el período está abierto», «esta
    liquidación fue anulada», «extrayendo los datos…») y lo que no pudo cargar (`AvisoDeError` en el
    `catch` de cada página), y `.error` lo que le falta a un campo, que vuelve por `useActionState` y
    tiene que seguir ahí con el formulario abierto. La regla: si nace de una acción recién disparada y
    no hace falta después de leerse, es toast; si no, se queda donde está.


26. **En cartera, una lectura sin consorcio se abre en abanico.** Si el asistente está en modo «todos» y
    el modelo omite `consorcioId`, `conversar` corre la herramienta una vez por consorcio donde el rol
    alcanza (`ejecutarEnAbanico`), cada una con su propio `enConsorcio` y su reautorización, y le devuelve
    al modelo `[{ consorcio, datos | error }]`. El cruce («en total», rankings) lo hace el modelo, no un
    `IN` nuestro: por eso no entra nada a la lista blanca de `filtro-unico.spec.ts`. Es un solo salto
    (`MAX_SALTOS` no se toca) y de mejor esfuerzo. Una escritura de un solo consorcio se ofrece también en cartera, pero solo con el consorcio nombrado: se enruta a ese (`conversar` + `confirmar`, cada uno reautoriza) y sin nombrarlo se pregunta cuál (SC-010). Las personas hablan con nombres: el prompt le pide al modelo resolver nombre→id con las lecturas, nunca pedir un id.

    **El cruce entre consorcios es exclusivo del modo «todos».** Con un consorcio seleccionado hay
    candado: `parametrosParaModelo` **no** ofrece el parámetro `consorcioId` (solo lo suma en cartera),
    y el salto a otro consorcio en `conversar` está gateado por `datos.cartera`, así que un
    `consorcioId` colado en modo un-consorcio se ignora y todo —lectura y escritura— queda en el
    activo (nombrar un recurso de otro edificio lo resuelve en el seleccionado, donde no existe →
    RN-12). Para situar al modelo, en modo un-consorcio `conversar` le pasa `consorcioActivo`
    (nombre y dirección) en el `ContextoAgente`, y el prompt dice que no existe ningún otro; en
    cartera, en cambio, viaja la lista de `consorcios`. Son excluyentes.

27. **Los vencimientos escalonados no reemplazan la mora, conviven (RF-08).** Un consorcio puede
    tener hasta tres vencimientos con recargo (`TramoVencimiento`, regla fija; el 1º es el base, 0 %).
    Al emitir, la liquidación **congela** sus tramos en `VencimientoLiquidacion` y
    `Liquidacion.vencimiento` pasa a ser el **último** tramo (el que vence en firme). El recargo
    es **derivado**, no se persiste en `totalUnidad`. **Pasado el firme no se acepta ningún pago**
    —ni en línea ni manual, `PagoBloqueadoHastaLiquidar`— hasta emitir la liquidación siguiente, que
    arrastra el **base** y le suma, en `InteresLiquidado` con `tipo`, el **recargo más alto** del
    escalonado **una sola vez** y la **mora** **una vez por liquidación** (`cargosPorArrastre`,
    decisión del 2026-11-10; la regla vieja de meses acumulados cobraba dos veces el mismo mes). La
    tasa se configura en la misma pantalla de vencimientos. El
    recargo cobrado se registra como **cargo propio** en `PagoImputacion.recargoCobrado` —no como
    saldo a favor—: `imputar` separa capital de recargo y el exigible es `base + redondeo(base ×
    recargo/100)`, al centavo igual en pantalla, en la imputación y en el cobro en línea. El monto
    exigible y el estado («vencida» solo al vencer en firme) **dependen de la fecha** (hora de
    Argentina: `relojDelSistema.hoy()` y `diaArgentino`, nunca el día UTC). Hay **una sola cuenta**
    del monto: `exigible(deudaDeUnidad(...).impagos)`, que usan la pantalla, el pago en línea y el
    bloqueo; el `IntentoDePago` se reutiliza solo si pide el mismo importe y vence a más tardar al
    fin del día del tramo vigente, así la preferencia nunca cobra un monto viejo. Una liquidación emitida antes de la regla no tiene tramos: se la trata como un solo
    vencimiento sin recargo, idéntico a antes.

    **La regla se lee de dos formas y no hay que confundirlas.** En la **boleta y el almacenamiento**
    (`TramoVencimiento`, modelo de siempre) el recargo vive en el vencimiento **hasta el que se
    paga** y el 1er tramo es el base (0 %): la expensa dice «pagando hasta el día 20: base + 5 %». En
    la **pantalla de configuración** el administrador lo piensa al revés —el recargo se setea en el
    vencimiento **después del cual** rige, así el 1er vencimiento ya lleva su recargo y la última
    fecha es la del firme (sin recargo, mora después)—. Son equivalentes: convertir de una a otra es
    **correr el recargo un lugar**, y ese corrimiento vive **solo** en `tramosDesdeEscalonado` /
    `escalonadoDesdeTramos` (`src/dominio/liquidacion/vencimientos.ts`), que usan la acción y la
    página de `vencimientos/`. El dominio, la validación (1er tramo 0 %, mora positiva y > recargo
    más alto), el congelado, el PDF y los pagos siguen en el modelo de boleta, intactos.

28. **La validación de un formulario se escribe una vez en el dominio y se usa dos veces.** El
    dominio expone validadores de campo puros que devuelven el mensaje listo para mostrar o `null`
    (por ejemplo `errorDeDia`, `errorDeRecargo`, `errorDeTasaMora` en
    `src/dominio/liquidacion/vencimientos.ts`). El formulario los llama **al tipear** y muestra el
    mensaje debajo del campo, con `aria-invalid` y `aria-describedby` apuntando a `error-<campo>`;
    el caso de uso los vuelve a correr **al guardar**, junto con las reglas que cruzan campos (en
    vencimientos: días crecientes y mora > recargo más alto). Lo del cliente es una ayuda: la
    garantía es el servidor. El error del submit sigue siendo **uno solo al pie** con `role="alert"`;
    los de campo no llevan `role` para no anunciar cada tecla. Si el módulo de aplicación del que
    depende la pantalla arrastra infraestructura, los validadores se reexportan desde un módulo
    intermedio sin Prisma (ver `src/aplicacion/consorcios/vencimientos-reglas.ts`): presentación
    nunca importa infraestructura. Los formularios que ya existen se migran cuando se toquen; todo
    formulario nuevo nace así.

29. **El pago en línea se confirma por tres caminos y solo uno escribe.** El webhook, la vista de
    retorno y la conciliación (`src/aplicacion/pagos/conciliar-pago-en-linea.ts`: la vista de la
    expensa, la pestaña original que queda en `?intentoId=` sondeando, y el trabajo de cola
    `conciliar_pago` que encola `iniciarPagoEnLinea`) terminan los tres en `confirmarPagoEnLinea`,
    cuya transacción abre con `SELECT … FOR UPDATE` sobre el intento: ese candado, más el chequeo de
    `referencia = MP-<id>`, es la barrera contra el doble registro (con el intento ya aprobado, el
    `updateMany` condicionado no bloquea nada), y lo impago se lee con `tx` *después* del candado. La
    conciliación decide *qué* confirmar, nunca crea un `Pago`. Busca en la pasarela por
    `external_reference = intentoId`, así que funciona sin `URL_PUBLICA`. El rechazo no corta el
    seguimiento —en Checkout Pro la tarjeta se reintenta en la misma preferencia—: la pestaña que
    sigue el intento mantiene el sondeo y el manejador relanza con `esperando` o `rechazado`; un
    `vencido` sigue mirándose hasta `venceEn` + 72 h. Un checkout abandonado termina `agotado` en
    la cola a propósito, y por eso `conciliar_pago` no cuenta en el resumen de avisos de la bandeja.

30. **La asamblea se protege en la base, y se borra solo por arriba (016).** Un voto se cambia solo con
    el punto abierto y nunca se borra (`fn_voto_inmutable`); cada cambio queda en la bitácora y quien
    dirige no pisa el voto propio de una unidad. El orden del día queda fijo desde la convocatoria y nada cambia desde
    `finalizada`: lo hacen disparadores, no la aplicación. Ningún hijo (punto, padrón, voto, poder,
    acta, firmante, observación) se deja borrar mientras su padre exista; caen en cascada al borrar la
    `Asamblea`, y por eso `limpiar()` borra solo esa tabla. Todo cómputo (quórum, doble mayoría,
    provisoria) sale del padrón **congelado al abrir** (`UnidadEnAsamblea`), nunca del vivo: un pago o
    un cambio de coeficiente durante la reunión no mueve un resultado. La mora para «sin voto» la
    da `saldoImpagoPorUnidad().vencidos`. La decisión provisoria (CCyC 2060) es **derivada** de la
    fecha y las oposiciones, sin cron; el único cron nuevo es el recordatorio de firmas
    (`/api/tareas/asambleas`).
    Quién estaba ausente se congela **por punto** al cerrarlo (`ausentes_con_voto`): la oposición y el
    silencio conforme se miden contra eso, no contra el padrón final. La última firma y `completarActa`
    cierran el acta bajo `FOR UPDATE`; un acta con las cuatro firmas sin cerrar se completa desde su
    pantalla. El voto y el cierre del punto se serializan (`FOR SHARE`/`FOR UPDATE`).

31. **La sala de asamblea escucha, no sondea (016).** El servidor publica en Ably un aviso **sin datos**
    y cada pantalla relee con sus permisos, así que nada de la asamblea pasa por el canal. `conAviso`
    (`src/aplicacion/asambleas/en-vivo.ts`) es el único punto que publica: después de la acción, en
    `after()`, y un fallo se ignora. `ABLY_API_KEY` es solo de servidor; sin ella corre `avisoNulo` y
    la sala vuelve a los 3 s. `SalaEnVivo` sondea de resguardo por el mismo refresco acotado, para no
    apilar relecturas delante de un voto, y por eso sigue drenando la cola (nota 21). El token va en la URL del `EventSource`: la reconexión del navegador repetiría uno
    vencido, y por eso `crearEscucha` cierra y pide otro.

32. **El borrador del acta no es el resumen.** Al finalizar se encola `redactar_acta` y la IA escribe en
    `PuntoAsamblea.borradorResumen`, con los resultados, las `notas` de la sala (solo se escriben con el
    punto abierto, lo sostiene `fn_punto_reglas`) y las `ObservacionAsamblea` de los presentes. `enviarAFirmar` exige
    `resumen`, que solo se llena cuando una persona guarda: por eso nada de la IA llega a las firmas sin
    revisar (RN-14). Al redactor no le llegan personas, unidades ni votos por unidad: de las observaciones recibe solo el
    texto, y las cifras que no hay que dejarle calcular (`noVotaron`) las saca el manejador del `conteo`
    congelado. Las notas y el borrador solo viajan en `verAsamblea` a quien redacta, y la lista de
    observaciones solo con acta y a quien redacta, preside o administra, porque esa vista llega al
    navegador de todos los asistentes.
    `borradorPedidoEn` marca que se está redactando, y pasados 2 minutos se deja de esperar: un trabajo
    trabado no puede bloquear la edición.
    Las notas se guardan con compare-and-set (`anterior`): la segunda escritura sobre una versión vieja
    no pisa, devuelve `NotasCambiaron`.

33. **Las sugerencias de configuración proponen, la persona aplica (RN-14).** «Buscar configuración» en un
    documento encola `sugerir_configuracion`; solo se analizan `reglamento_copropiedad`, `reglamento_interno`,
    `acta` y `contrato` (`TIPOS_ANALIZABLES`). El resultado queda en `SugerenciaConfiguracion` y nada se
    escribe hasta el clic de «Aplicar», que pasa por los casos de uso de configuración que ya existen
    (`editarEspacio`, `altaEspacio`, etc.). Esa escritura **no es atómica** con marcar la sugerencia como
    aplicada: lo que frena una doble aplicación es la guarda de estado más la unicidad del propio caso de
    uso. Una sugerencia de «nuevo espacio» cuyo nombre coincide con un espacio activo se convierte en un
    cambio sobre ese espacio; si el homónimo está inactivo, no es aplicable. Un «no disponible» del proveedor
    marcado `reintentable` (Gemini saturado, caído o con respuesta ilegible) **lanza**, y la cola reintenta
    con su espera creciente; la pantalla del documento dice «seguimos intentando» y, agotado, «no pudimos
    leer el documento» con «Buscar de nuevo». La nula no es reintentable y termina sin error (triage,
    extracción y acta siguen terminando sin reintento). El horario de uso de un espacio se guarda en **minutos desde las 00:00**
    (`HorarioDeUso`, no `TIME`) y siempre en hora argentina; si el cierre es menor o igual a la apertura
    cruza la medianoche, y entonces la madrugada pertenece a la ventana del **día anterior**
    (`dentroDelHorario` en `src/dominio/reservas/horario.ts`).
    Las sugerencias se revisan **todas juntas, agrupadas por documento**, en `documentos/sugerencias`;
    Documentación y la página del documento solo avisan (`AvisoDeSugerencias`). Aplicar y descartar
    vuelven a esa pantalla; «Buscar configuración» vuelve a la página del documento, que es la que
    sondea mientras analiza.

34. **La marca de la IA (`IconoIA`, tokens `--ia-*`, clases `.tarjeta--ia`, `.aviso--ia`, `.boton--ia`,
    `.etiqueta--ia`, `.titulo-ia`) va solo en lo que la IA propone o responde y todavía no confirmó una
    persona**: asistente, carga asistida, sugerencias de configuración y de reclamo, borrador del acta,
    respuesta de la consulta documental. Un gasto confirmado o un acta guardada ya no la llevan. El
    gradiente no es un color de estado. El degradado del ícono vive una vez en `layout.tsx`
    (`#ia-trazo`, `userSpaceOnUse`: con `objectBoundingBox` las cruces chicas de los destellos no se
    pintan). Los azules/violetas son más oscuros que los de la maqueta para pasar AA con texto blanco.
    **Las e2e corren contra `npm run build` y con `CI=1`** (`FLAY_ALMACEN=memoria`): sin eso, la
    página de un documento sembrado a mano da «no encontrado».

35. **Un consorcio archivado se consulta, no se opera, y el candado vive en la base (RN-22).** Eliminar un
    consorcio, un espacio o un documento **decide por sí mismo** entre borrar y archivar: con historia
    archiva (`archivadoEn`), sin movimiento borra, y un documento siempre se archiva y conserva su
    archivo. Todo lo restaura quien tenga permiso desde la sección Eliminados/Archivados. El disparador
    `fn_consorcio_no_archivado` (`consorcio_no_archivado`, `BEFORE INSERT OR UPDATE OR DELETE`) rechaza
    cualquier escritura sobre filas de un consorcio archivado, así que ninguna ruta de código se lo
    saltea. **Cuatro tablas con `consorcio_id` quedan afuera, a propósito:** `Habilitacion` (restaurar y
    quitar accesos tiene que seguir andando), `Notificacion` (el aviso de que se archivó nace con el
    archivado), `ConsultaDocumental` y `ConversacionAsistente` (consultar es leer, pero deja rastro). La
    prueba de `information_schema` de `archivado-base.spec.ts` obliga a decidir para **toda tabla nueva con
    `consorcio_id`**: o lleva el candado o entra a esa lista con su razón. El error de la base se
    traduce una sola vez: `traducirArchivado` (`src/compartido/errores.ts`) lo vuelve `ConsorcioArchivado`
    y lo usan `conAutorizacion`, `traducirErrorDeBase` y la cola (`drenar` marca el trabajo despachado
    **sin reintento**, no tiene sentido reintentar). Archivar un consorcio se bloquea con un intento de
    pago sin resolver dentro de las **72 h** que la conciliación todavía mira —`iniciado`, o `rechazado`/
    `vencido` **con** `preferenciaId` (nota 29)—, con una asamblea `convocada`/`en_curso` o con un acta
    `a_firmar`; cancela y avisa las reservas futuras. `eliminarConsorcio` toma `FOR UPDATE` sobre la
    fila de `Consorcio`, e `iniciarPagoEnLinea` y `reservar` `FOR SHARE`: o lo nuevo nace antes y el
    archivado lo ve, o espera al commit y rebota contra el candado. Las tablas hijas **sin**
    `consorcio_id` que se escriben sin tocar a su padre (`Comprobante`, `Ocupacion`, `SugerenciaReclamo`,
    `FragmentoDocumento`) llevan `fn_consorcio_no_archivado_por_padre`; `DetalleLiquidacion` no, a
    propósito (el PDF de la expensa escribe su clave), y `archivado-base.spec.ts` obliga a clasificar
    toda tabla sin `consorcio_id`. Las vistas de cartera (bandeja, panel, asistente en «todos») usan
    `vigentes()`: un archivado no es cartera, aunque por enlace se siga leyendo. **Toda lectura de lo vigente filtra `archivadoEn: null`** (espacios, documentos,
    consorcios al alcance, consulta asistida), **y la historia no** (reservas pasadas, el historial
    con sus espacios archivados, el acta y su documento). La interfaz esconde los controles de escritura
    con `!activo.archivadoEn` donde se puede; donde no, el candado es la garantía y la acción
    devuelve un mensaje legible, nunca una pantalla de error.

## Notas

- La organización cliente ("Grupo Delta") es **ficticia**, construida para el ejercicio académico.
- `cronograma_proyecto_2026.pdf` es el documento original de la cátedra; no editarlo.
- `.gitattributes` fuerza `eol=lf`.
