# Recalibración del alcance — plan de trabajo

> **Para agentes:** SUB-SKILL REQUERIDA: superpowers:subagent-driven-development (recomendada) o
> superpowers:executing-plans. Los pasos usan casillas (`- [ ]`).

**Objetivo:** que las cifras de planificación (puntos 6, 9, 10, 11, 13 y 14.5) cubran todo lo
construido, mediante la recalibración de la razón al cerrar la iteración 1. También se ponen al día
`CLAUDE.md` y los PDF.

**Enfoque:** § 9.1 a 9.11 se mantienen como estimación inicial. Se agrega § 9.14 con el conteo IFPUG
de lo incorporado y la razón recalibrada R. Lo que depende del esfuerzo vigente se reescribe a
partir de esa sección. Cada tabla con total se verifica con un guion descartable.

**Herramientas:** markdown, Prettier, git, Node 22, Python 3.11 con `pypdf` 6.16, el Chromium de
Playwright.

**Diseño:** `docs/superpowers/specs/2026-12-14-recalibracion-alcance-design.md`. Leerlo completo
antes de empezar.

## Restricciones globales

- Sin nombres de producto en `docs/entrega-1/` a `docs/entrega-3/`. Se escribe «pasarela de pagos
  externa», «canal en tiempo real», etc.
- No se renumeran secciones existentes ni se rompen referencias (`punto 9.11`, `§ 9.12`, `RN-07`).
- No se inventan horas. Lo real sale de los commits y se rotula «tiempo de reloj».
- R deja la reserva de contingencia sobre 984 h entre 15 % y 25 %, redondeada a una décima.
- § 9.1 a 9.11 no cambian (estimación inicial: 1,6 h/PF, 526/433 PF, 770 h).
- No cambian los precios de § 6.3.1 ni la factibilidad del cliente (§ 5).
- Los nodos mermaid van sin acentos. Prettier tiene que pasar.
- Idioma: español. Commits con el código de trazabilidad.
- Guiones descartables en `C:\Users\march\AppData\Local\Temp\claude\s\785090908567\scratchpad\`
  (en adelante `$S`), nunca en el repositorio.

## Foco de revisión

1. **Un total que no cierra.** Toda fila «Total»/«Subtotal» tiene que ser igual a la suma de sus
   filas. Lo verifica `sumas.mjs` en cada tarea.
2. **Cifras viejas sueltas.** Si queda 770 h, 433 PF, 481 PF, 214 h, $ 66.040.000 o $ 72.540.000
   fuera de § 9.1–9.11, § 9.13 o de una frase que hable de la estimación inicial, hay
   contradicción. Lo verifica la tarea 7.
3. **Una función contada dos veces.** Una diferida que se reincorpora no puede contarse además
   dentro de un RF nuevo, por ejemplo la importación (diferida n.º 6) y la ampliación de RF-02.
   § 9.14 lista cada función una sola vez, con su origen.
4. **Un Gantt que pasa del 18/12/2026.** El último hito de 10.7 y la última barra de 10.3 tienen
   que terminar en esa fecha o antes.
5. **Un nombre de producto colado en las entregas 1 a 3** al describir la pasarela o el tiempo
   real. Lo verifica `grep` en la tarea 7.

---

### Tarea 1: Preparación, guion de sumas e inventario

**Archivos:**
- Crear: `$S/sumas.mjs`, `$S/inventario.md`, `$S/horas.mjs`

**Interfaces:**
- Produce: `node $S/sumas.mjs <archivo.md>`. Por cada tabla cuya última fila tenga «Total» o
  «Subtotal» en la primera celda, compara cada columna numérica con la suma de las filas de
  arriba. Imprime `OK` o `DIFERENCIA tabla N col M: esperado X, total Y`, y sale con 1 si hay
  alguna. Números en formato argentino: `1.234`, `66.040.000`, `$ 7.420.000`, `21,7 %`. Ignora las
  celdas entre paréntesis (restas) y las tablas sin fila de total.
- Produce: `$S/inventario.md`, con el estado de cada una de las 23 diferidas y la lista de
  funciones nuevas por tipo IFPUG.
- Produce: `node $S/horas.mjs`, que imprime las horas de reloj por iteración.

- [ ] **Paso 1:** `npm ci` (el worktree no tiene `node_modules`).
- [ ] **Paso 2:** escribir `sumas.mjs` y probarlo contra el estado actual:
  `node $S/sumas.mjs docs/entrega-3/09-tamano-del-sistema.md` y
  `node $S/sumas.mjs docs/entrega-2/06-precio-y-forma-de-pago.md`. Esperado: `OK` en todo. Esas
  tablas cierran hoy, así que un fallo es un defecto del guion. Probarlo además sobre una copia con
  un total alterado a mano: tiene que dar `DIFERENCIA`.
- [ ] **Paso 3:** inventario de diferidas. Por cada fila de la tabla de § 9.11, buscar en `src/`
  si está construida y anotar `construida (archivo)` o `no`. Pistas: importación de padrón
  (`cargarPadron`, `importar`), anulación (`anular`), archivado (`eliminarConsorcio`, `archivadoEn`),
  `editarEspacio`, bitácora (pantalla de auditoría), notificaciones (centro/listado), rubros
  (alta/listado), certificado de deuda, exportación.
- [ ] **Paso 4:** inventario de lo nuevo. Leer la matriz de § 12 (filas RF-27 a RF-33, RF-02,
  RF-03, RF-08, RF-09, RF-15 y RF-19), `prisma/schema.prisma` y las rutas de `src/app`. Listar por
  tipo:
  - ILF: grupos de datos que mantiene el sistema; varias tablas hijas forman un solo ILF con sus
    RET.
  - EIF: la pasarela.
  - EI, EO y EQ: una por pantalla, acción o informe.
  Contar DET, RET y FTR con las mismas tablas de pesos de § 9.1. Cada función figura una sola vez
  y con su origen (diferida n.º X o RF-nn).
- [ ] **Paso 5:** escribir `horas.mjs`. Usa `git log --no-merges --format=%ad --date=iso` y agrupa
  por día. Las horas de reloj de un día son el último commit menos el primero, y la iteración suma
  sus días. Rangos:
  - Iteración 1: 2026-09-07 a 2026-09-10, hasta `798141b`/`f292d1f` (cierre de `002-nucleo`).
  - Iteración 2: los commits `003-liquidacion` del 2026-09-10.
  - Iteración 3: desde `d13f71b` (2026-09-11) hasta `740bdaa` (2026-11-23 21:04).
  Si la iteración 1 da distinto de ≈ 16 h, se usa la cifra nueva en § 9.14 y § 14.5, y se explica
  el método en § 14.5.
- [ ] **Paso 6:** commit del diseño y el plan solamente (`docs/superpowers/specs/2026-12-14-*`,
  `docs/superpowers/plans/2026-12-14-*`): `docs: diseño y plan de la recalibración del alcance`.
  Los guiones quedan en `$S`. Mostrar al usuario el inventario y las horas en cinco líneas antes de
  seguir.

### Tarea 2: Punto 9 — § 9.14, § 9.12 y § 9.13

**Archivos:**
- Modificar: `docs/entrega-3/09-tamano-del-sistema.md` (§ 9.12 en las líneas 348-382, § 9.13 en
  384-397, la § 9.14 nueva antes de «## Referencias»)

**Interfaces:**
- Consume: `$S/inventario.md` y las horas de la tarea 1.
- Produce: las cifras vigentes que consumen las tareas 3 a 5. Al final de la tarea se anotan en
  `$S/vigentes.md`:
  - PF sin ajustar incorporados y el total vigente.
  - VAF vigente.
  - PF ajustados vigentes.
  - R.
  - Horas por iteración (1, 2, 3 y transversales) y el total vigente.
  - La reserva en horas y en %.
  - Las horas y el costo por rol, y el costo total.
  - La cantidad de diferidas que siguen diferidas y sus PF.

- [ ] **Paso 1:** escribir § 9.14 «Recalibración al cierre de la iteración 1» con los siete
  apartados del diseño, en este orden:
  1. El dato medido.
  2. Por qué no se usa la razón cruda.
  3. Las tablas IFPUG de lo incorporado, una por tipo, con subtotal.
  4. El VAF: cambia solo una característica con fundamento escrito, y si no cambia ninguna se dice.
  5. El cálculo, con la aritmética a la vista, igual que en 9.9.3:
     `Esfuerzo vigente = 221 h (iteración 1, a 1,6 h/PF) + transversales + PF ajustados de las
     iteraciones 2 y 3 × R`. Las transversales salen de recalcular las 112 h con la razón que
     corresponda; decidirlo y decir cuál.
  6. Una tabla de verificación contra 984 h.
  7. La tabla de las que siguen diferidas, con su total.
- [ ] **Paso 2:** reescribir § 9.12. Va con el esfuerzo vigente y abre con una línea que remite a
  § 9.14.
  - Por etapa: mismos porcentajes.
  - Por rol: mismos valores hora y horas prorrateadas al total vigente, redondeadas para que sumen
    exacto.
  - Por iteración: las cifras vigentes.
- [ ] **Paso 3:** sumar a § 9.13 la fila «Recalibrada al cierre de la iteración 1», con su desvío
  contra la preliminar, y una oración sobre lo que muestra.
- [ ] **Paso 4:** `node $S/sumas.mjs docs/entrega-3/09-tamano-del-sistema.md`. Esperado: `OK`.
- [ ] **Paso 5:** `git diff --stat` muestra solo este archivo, y § 9.1 a 9.11 están sin cambios:
  `git diff -U0 docs/entrega-3/09-tamano-del-sistema.md | grep '^@@'` no muestra hunks antes de la
  línea 348.
- [ ] **Paso 6:** commit `docs(tamano): recalibración de la razón al cierre de la iteración 1 y
  alcance vigente (RF-27 a RF-33, RG-02)`.

### Tarea 3: Punto 10 — Gantt al plan vigente

**Archivos:**
- Modificar: `docs/entrega-3/10-diagrama-gantt.md` (§ 10.1 a 10.7; § 10.8 solo si sus umbrales ya
  no cierran con la reserva nueva)

**Interfaces:**
- Consume: `$S/vigentes.md`.

- [ ] **Paso 1:** § 10.1. Los parámetros pasan a las cifras vigentes. A la tabla de diferencias se
  le suma la columna «Recalibrado (§ 9.14)».
- [ ] **Paso 2:** § 10.2. Agregar a las iteraciones 2 y 3 las tareas de la EDT para lo
  incorporado, con su RF, y ajustar las horas para que los totales de cada iteración coincidan con
  `vigentes.md`. Reparto:
  - Iteración 2: vencimientos y anulación.
  - Iteración 3: asistente, pago en línea, asambleas, sugerencias, archivado e importación.
  Anotar en § 9.14 la decisión sobre la importación, si no quedó escrita.
- [ ] **Paso 3:** § 10.3 a 10.7. El Gantt mermaid tiene una barra por tarea nueva y fechas que
  terminan a más tardar el 18/12/2026. Se actualizan el camino crítico, los recursos, la curva y
  los hitos. La demo de la iteración 3 nombra asambleas y pago en línea.
- [ ] **Paso 4:** `node $S/sumas.mjs docs/entrega-3/10-diagrama-gantt.md` da `OK`, y
  `grep -nE '1[89]/12/2026|2026-12-(19|2|3)' docs/entrega-3/10-diagrama-gantt.md` no muestra fechas
  posteriores al 18/12.
- [ ] **Paso 5:** commit `docs(gantt): cronograma con el alcance recalibrado (RF-27 a RF-33)`.

### Tarea 4: Punto 6 (y revisión del 5)

**Archivos:**
- Modificar: `docs/entrega-2/06-precio-y-forma-de-pago.md` (§ 6.1.1, 6.1, el precio del modelo 1
  en 6.2, 6.3.3 y 6.5)
- Revisar: `docs/entrega-2/05-analisis-factibilidad.md`

**Interfaces:**
- Consume: las horas y el costo por rol de `$S/vigentes.md`.

- [ ] **Paso 1:** § 6.1.1 toma la tabla por rol de § 9.12. § 6.1 queda: costo total = costos
  propios + $ 6.500.000 de auditoría.
- [ ] **Paso 2:** § 6.2, modelo 1: margen del 35 % y precio de venta recalculados. Si el porcentaje
  sobre los honorarios (hoy 74 %) cambia, actualizarlo; el argumento de descarte se mantiene.
- [ ] **Paso 3:** § 6.3.3. Inversión a recuperar = costo total nuevo. Clientes para el equilibrio
  = techo(inversión / margen de contribución anual por cliente de $ 12.447.800); con solo el abono
  usar el margen sin implementación. Mostrar la cuenta. Si el resultado supera 10 clientes,
  avisar al usuario antes de seguir.
- [ ] **Paso 4:** § 6.5. Actualizar las cifras que repite. En § 5, `grep -nE
  '770|66\.040|72\.540|horas de desarrollo' docs/entrega-2/05-analisis-factibilidad.md`; si
  aparece algo, actualizarlo, y si no, no se toca.
- [ ] **Paso 5:** `node $S/sumas.mjs docs/entrega-2/06-precio-y-forma-de-pago.md` da `OK`.
- [ ] **Paso 6:** commit `docs(precio): costo de desarrollo con el esfuerzo recalibrado`.

### Tarea 5: Puntos 11, 13 y 14.5

**Archivos:**
- Modificar: `docs/entrega-3/11-analisis-de-riesgos.md` (RG-02 en las líneas 56 y ~160-170, y la
  tabla «Detonantes verificados»)
- Modificar: `docs/entrega-final/13-prototipo.md:44`
- Modificar: `docs/entrega-final/14-codificacion.md` (§ 14.5, líneas 341-380)

**Interfaces:**
- Consume: `$S/vigentes.md` y las horas de `$S/horas.mjs`.

- [ ] **Paso 1:** § 11. Las menciones de horas que describen la capacidad o el plan pasan a las
  vigentes; las que describen la estimación inicial se quedan. Agregar la fila RG-02 a «Detonantes
  verificados»: detonante evaluado al cierre de la iteración 1, **no se activa** (horas reales muy
  por debajo de lo planificado), acción preventiva aplicada en § 9.14.
- [ ] **Paso 2:** `13-prototipo.md:44`. Poner el alcance vigente (PF y diferidas que quedan) y que
  remita a § 9.14.
- [ ] **Paso 3:** § 14.5.
  - La tabla toma el plan vigente como «Planificado» y las horas de `horas.mjs` como «Real».
  - La fila de razón muestra 1,6 → R planificada contra la medida.
  - El texto del desvío explica la recalibración en lugar de «conservan su estimación original».
  - Se agrega una subsección por iteración con la ventana de cada una.
  - La salvedad † (tiempo de reloj, sin parte de horas) se mantiene en todas.
- [ ] **Paso 4:** `node $S/sumas.mjs` sobre los tres archivos da `OK`.
- [ ] **Paso 5:** commit `docs: riesgos, prototipo y métricas de construcción con el plan
  recalibrado (RG-02)`.

### Tarea 6: `CLAUDE.md`

**Archivos:**
- Modificar: `CLAUDE.md:80-81`, `:117`, `:130-131`

- [ ] **Paso 1:** las tres frases.
  - Líneas 80-81: las cuatro entregas (puntos 1–18) están completas.
  - Línea 117: «RN-01 a RN-26».
  - Líneas 130-131: «El punto 14.3 (proveedor de servicios de IA) está decidido en § 14.3», en una
    sola línea, sin nombrar al proveedor.
- [ ] **Paso 2:** `grep -nE 'esqueleto|RN-22 —|Sigue abierto' CLAUDE.md` no devuelve nada.
- [ ] **Paso 3:** commit `docs(claude): CLAUDE.md al día con la documentación completa`.

### Tarea 7: Verificación cruzada

- [ ] **Paso 1:** `grep -rnE '\b(770|433|481|214) ?(h|PF|horas|puntos)|66\.040\.000|72\.540\.000'
  docs --include=*.md | grep -v superpowers`. Cada línea que queda está en § 9.1–9.11, en § 9.13,
  en la tabla de diferencias de § 10.1 o en una frase que habla explícitamente de la estimación
  inicial. Si no, corregirla.
- [ ] **Paso 2:** `git diff main -- docs/entrega-1 docs/entrega-2 docs/entrega-3 | grep -iE
  '^\+.*(mercado ?pago|ably|gemini|vercel|prisma|next|postgres|cloudflare)'` no devuelve nada.
- [ ] **Paso 3:** `npx prettier --write docs CLAUDE.md`, después `npx prettier --check .`, que tiene
  que pasar. Si `--write` cambió algo, commit `style: prettier`.
- [ ] **Paso 4:** `node $S/sumas.mjs` sobre 06, 09, 10, 11 y 14 da `OK` en todos.

### Tarea 8: PDF

**Archivos:**
- Crear: `$S/pdf/generar.mjs` (y un `.py` si hace falta `pypdf`)
- Modificar: `docs/pdf/entrega-2/06-precio-y-forma-de-pago.pdf`,
  `docs/pdf/entrega-3/{09,10,11}-*.pdf`, `docs/pdf/entrega-final/{13,14}-*.pdf`,
  `docs/pdf/Flay-documentacion-completa.pdf`

- [ ] **Paso 1:** mirar el PDF actual de 09.
  - Convertir dos páginas a PNG con el Chromium de Playwright (abrir el PDF y hacer captura) y
    leerlas.
  - Anotar márgenes, tipografía, encabezado, pie, numeración y cómo se ven las tablas y los
    mermaid.
  - Con `py -c` y `pypdf`, ver la cantidad de páginas y si el unificado es la concatenación de los
    individuales en el orden de `docs/README.md`.
- [ ] **Paso 2:** escribir `generar.mjs`, que convierte markdown a HTML con el estilo del paso 1,
  renderiza los mermaid en el navegador y hace `page.pdf()`. Generar 09 y compararlo contra el
  actual mirando las dos imágenes lado a lado. Si no se parece, **parar y mostrárselo al usuario**.
- [ ] **Paso 3:** generar los seis PDF que cambian y rearmar el unificado igual que el original
  (concatenación con `pypdf`, en el mismo orden). Verificar que su cantidad de páginas sea la suma
  de las partes.
- [ ] **Paso 4:** commit `docs(pdf): regenerar los puntos 6, 9, 10, 11, 13, 14 y el unificado`.

### Tarea 9: Cierre

- [ ] **Paso 1:** `npm run docs:versiones` pasa; no se tocaron dependencias, así que tiene que
  seguir verde.
- [ ] **Paso 2:** `git log --oneline main..HEAD` muestra los commits de las tareas 2 a 8 y el del
  diseño y el plan.
- [ ] **Paso 3:** contarle al usuario el resumen: R, el total vigente, la reserva, el costo nuevo,
  el punto de equilibrio y lo que sigue diferido. Preguntar si pushea y abre el PR; no hacerlo sin
  que lo pida.
