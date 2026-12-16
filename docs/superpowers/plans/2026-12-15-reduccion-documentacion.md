# Reducción de la documentación — plan de trabajo

> **Para agentes:** SUB-SKILL REQUERIDA: superpowers:subagent-driven-development (recomendada) o
> superpowers:executing-plans. Los pasos usan casillas (`- [ ]`).

**Objetivo:** bajar el PDF unificado de 244 a 120–140 páginas, recortando los `.md` de los puntos 1
a 18, y dejarlo conforme a la Ordenanza 1825.

**Enfoque:**

1. Primero se arman dos guiones descartables, que se usan en todas las tareas:
   - `citas.mjs`: dice si alguna referencia quedó rota.
   - `generar.mjs`: arma el PDF y cuenta páginas por capítulo.
2. Después se recorta punto por punto, cada uno con su meta de páginas.
3. Al final se escriben la introducción, las conclusiones y el PDF definitivo.

**Herramientas:**

- Markdown, Prettier y git.
- Node 22, con `marked` y `mermaid` instalados **en el scratchpad**, no en el repositorio.
- El Chromium de Playwright (`~/AppData/Local/ms-playwright/chromium-1243`) y `py` con `pypdf`
  6.16.

**Diseño:** `docs/superpowers/specs/2026-12-15-reduccion-documentacion-design.md`. Leerlo completo
antes de empezar: las tablas de metas y las decisiones están ahí, y este plan no las repite.

`$S` es el scratchpad de la sesión que ejecuta. Los guiones viven ahí y no se versionan.

## Restricciones globales

- Se recorta el texto, no el contenido evaluable. No cambian cifras, decisiones ni conclusiones: los
  precios de § 6, los PF y las horas de § 9, la elección de § 5.5 ni los riesgos de § 11.
- Ninguna sección renumerada. Si una sección se elimina, deja un hueco en la numeración.
- No se elimina una sección que citan el código (`src/`, `pruebas/`, `scripts/`, `.github/`) o las
  guías (`guia-de-recorrido.md`, `guia-estilos.md`): se conserva resumida. Hoy son § 4.1, § 7.4,
  § 12.1.2, § 12.7, § 13.4 y § 14.4. `citas.mjs` lo comprueba.
- Las citas desde `docs/superpowers/` no cuentan.
- No se editan el código, `docs/superpowers/` (salvo este plan) ni las guías.
- No hay nombres de producto en `docs/entrega-1/` a `docs/entrega-3/`.
- § 14.1 sigue mencionando las 22 versiones de `scripts/verificar-versiones.mjs`.
- Los nodos de mermaid van sin acentos. Prettier tiene que pasar.
- Todo en español. Commits `docs(<punto>): …`, con este cierre:
  `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`.
- **Todo dato, cifra y fecha sale del texto existente.** No se inventa nada.

## Archivos nuevos

| Archivo | Contenido |
|---|---|
| `docs/introduccion.md` | Introducción (1 pág.) |
| `docs/conclusiones.md` | Conclusiones (1–2 págs.) |
| `docs/bibliografia.md` | Bibliografía única en APA |
| `docs/anexo-a-diccionario-de-datos.md` | Lo que sale de § 7.4 |
| `docs/anexo-b-conteo-puntos-de-funcion.md` | Lo que sale de § 9.2 a § 9.6 y la tabla de lo incorporado de § 9.14 |

**Orden del PDF:**

1. `00-caratula-resumen`, más el índice general y el de ilustraciones, que genera el generador.
2. `introduccion`.
3. Los puntos 01 a 18.
4. `conclusiones` y `bibliografia`.
5. `anexo-a` y `anexo-b`.

**Etapa en el pie**, según el archivo:

| Archivos | Etapa |
|---|---|
| `00`, `introduccion` | Preliminar |
| `entrega-1/` | Primera entrega |
| `entrega-2/` | Segunda entrega |
| `entrega-3/` | Tercera entrega |
| `entrega-final/` | Entrega final |
| `conclusiones`, `bibliografia` | Cierre |
| `anexo-*` | Anexos |

## Convenciones

- **Epígrafe de figura:** la línea siguiente a cada bloque mermaid o imagen, sola en su párrafo, es
  `*Figura — <título>*`. El generador la numera en orden («Figura 7 — …») y arma con ellas el índice
  de ilustraciones.
- **Cita en el texto:** `(Apellido, año)` o `Apellido (año)`, y tiene que existir en
  `bibliografia.md`. Van de una a tres por punto, solo donde algo sale de una fuente.
- **Remisión a un anexo:** `El detalle está en el Anexo A, § A.7.4.` En el anexo, los títulos llevan
  `A.` o `B.` delante del número de origen (`## A.7.4 Diccionario de datos`, `### A.7.4 Consorcio`).

## Foco de revisión

1. **Una cita a una sección resumida que ya no contiene lo que cita.** Por ejemplo, el código cita
   § 12.7 por la cola de pendientes: el resumen tiene que seguir nombrando la cola. `citas.mjs` solo
   comprueba que el título existe. El revisor de cada tarea mira, para cada sección resumida que está
   en la lista de `$S/citas-base.json`, la frase que el código cita.
2. **Una cifra que cambió al resumir.** Los totales de PF, horas, precios, VAN y TIR se copian, no se
   reescriben. Cada tarea corre `$S/cifras.mjs <archivo>` antes y después; tiene que listar los
   mismos números.
3. **Una viñeta de la consigna que se perdió**, sobre todo las del punto 4 (por alternativa) y las
   del punto 14. Cada tarea afectada lo pide en un paso.
4. **Un mermaid que deja de renderizar** porque se le cortaron nodos. El generador falla si un
   bloque no se renderiza (paso de la tarea 1).
5. **Una fila del índice que no coincide con su página.** El generador hace dos pasadas, y la tarea 1
   lo verifica sobre tres títulos al azar.

---

### Tarea 1: Guiones de citas, cifras y PDF

**Archivos:**

- Crear: `$S/citas.mjs`, `$S/citas-base.json`, `$S/cifras.mjs`, `$S/generar.mjs`, y
  `$S/package.json` con `marked` y `mermaid`.
- Sin cambios en el repositorio.

**Interfaces:**

- Produce `node $S/citas.mjs base`:
  - Recorre las fuentes del paso 2 y guarda en `citas-base.json` cada cita con su archivo de origen:
    `{ cita: "§ 9.11", tipo: "seccion", origen: "src/…" }`.
  - Guarda también la lista de títulos numerados de cada documento del PDF.
- Produce `node $S/citas.mjs verificar`:
  - Vuelve a leer las fuentes y los documentos del PDF.
  - Imprime cada cita que ya no resuelve y sale con código 1, o imprime `OK n citas` y sale con 0.
  - Imprime también cada número de título que no existía en la base, salvo los de los archivos
    nuevos (renumeración).
- Produce `node $S/cifras.mjs <md>`: imprime ordenados los números con decimales o separador de
  miles y los importes (`$`, `%`, `h`, `PF`) del archivo.
- Produce `node $S/generar.mjs [--solo <archivo.md>]`:
  - Escribe `$S/out/Flay-documentacion-completa.pdf`.
  - Imprime una tabla `archivo · páginas`.
  - Con `--solo`, genera ese archivo suelto para mirarlo rápido.

- [ ] **Paso 1: resolución de una cita.** Escribir `citas.mjs`. Cómo resuelve cada cita:
  - **`§ N.x` o `punto N.x`:** busca el documento del punto N.
    - Si sus títulos llevan el prefijo N (como `## 9.11`), busca el título `N.x`.
    - Si no lo llevan (el 12 numera `## 1.`, `### 1.2`), busca `x`.
    - Si no aparece en el documento, busca `A.N.x` o `B.N.x` en los anexos.
    - Una cita sin punto decimal (`§ 9`) resuelve al documento.
  - **Códigos `RF-`, `RNF-`, `RN-`, `RT-`, `RG-`, `CU-`, `OBJ-`, `I-`:** resuelven si el código
    aparece al menos una vez en los documentos del PDF.
- [ ] **Paso 2: base de citas.** Correr `node $S/citas.mjs base` sobre las fuentes:
  - `docs/` sin `docs/superpowers/`;
  - `src/`, `pruebas/`, `scripts/` y `.github/`;
  - `CLAUDE.md` y `README.md`.

  Después, `node $S/citas.mjs verificar` sobre el árbol sin cambios tiene que dar `OK`. Si no da
  `OK`, las citas ya rotas de antes se anotan en `citas-base.json` como `preexistente` y se ignoran.
- [ ] **Paso 3: estilo del PDF actual.**
  - Capturar como PNG dos páginas de `docs/pdf/Flay-documentacion-completa.pdf`: una con tabla y otra
    con mermaid. Se abre el PDF en el Chromium de Playwright y se saca la captura.
  - Anotar márgenes, tipografía, tamaño, encabezado y pie.
- [ ] **Paso 4: generador.** Escribir `generar.mjs`:
  - **Conversión:** `marked` convierte cada `.md` a HTML, en el orden del PDF. Cada archivo empieza
    en página nueva.
  - **Mermaid:** los bloques se renderizan con `mermaid` en la página. Si un bloque da error, el
    guion termina con código 1 y nombra el archivo.
  - **Epígrafes:** las líneas `*Figura — …*` se numeran en orden.
  - **Encabezado y pie:**
    - Encabezado: `Flay — Tu consorcio online | Marchetti — Ferrero`.
    - Pie: `<Etapa> — Página N`, con la etapa que da la tabla de «Archivos nuevos».
    - Con `page.pdf()` y `displayHeaderFooter`, se generan los PDF por etapa y se unen con `pypdf`,
      porque `displayHeaderFooter` no cambia el texto del pie a mitad del documento. La numeración
      tiene que seguir corrida entre partes: se pasa el desplazamiento de página.
  - **Índices** (general e ilustraciones):
    - Primera pasada sin índice, para medir.
    - Se extrae con `pypdf` en qué página cae cada título `##`/`###` y cada epígrafe.
    - Segunda pasada con los índices insertados después de las palabras clave de `00`.
    - Si la segunda pasada corre las páginas, se repite hasta que no cambien (máximo 3).
- [ ] **Paso 5: validar el generador.**
  - Correr `node $S/generar.mjs`.
  - Capturar las dos páginas equivalentes del paso 3 y compararlas lado a lado con las del PDF
    actual. **Si el aspecto no se parece, parar y mostrárselo al usuario.**
  - Abrir el índice y verificar tres títulos al azar: la página indicada es la real.
  - Anotar en `$S/paginas-base.txt` la tabla de páginas por archivo: es la línea de base.

---

### Tarea 2: Bibliografía única

**Archivos:**

- Crear: `docs/bibliografia.md`.
- Modificar: los 18 documentos `docs/entrega-*/*.md`, para quitar `## Referencias` y su contenido.

**Interfaces:**

- Produce `docs/bibliografia.md`: un `# Bibliografía` con entradas APA en orden alfabético, sin
  duplicados. Las tareas 3 a 12 citan en el texto contra esta lista.

- [ ] **Paso 1:** juntar las 19 listas `## Referencias` (18 puntos más `00`, si la tiene).
  - Normalizar a APA 7.
  - Unir los duplicados: misma obra, aunque esté escrita distinto. Conservar la edición más completa.
- [ ] **Paso 2:** escribir `bibliografia.md` y borrar cada `## Referencias` de los documentos.
- [ ] **Paso 3:** comprobar.
  - `grep -c "^## Referencias" docs/entrega-*/*.md` da 0 en todos.
  - `node $S/citas.mjs verificar` da `OK`.
  - `npx prettier --check docs` pasa.
- [ ] **Paso 4:** commit `docs(bibliografia): bibliografía única en APA (Ordenanza 1825 § 6)`.

---

### Tareas 3 a 12: recorte por punto

Cada una sigue el mismo ciclo y se diferencia solo por los archivos, la meta y las indicaciones del
diseño (sección «Qué se recorta, punto por punto» y, para 12 y 16, sus apartados propios).

**Ciclo de cada tarea de recorte:**

- [ ] **a.** Guardar la salida de `node $S/cifras.mjs <md>` de cada archivo de la tarea en
  `$S/cifras-antes-<punto>.txt`.
- [ ] **b.** Recortar según el diseño. En cada documento:
  - El blockquote inicial con el requisito de la cátedra se mantiene.
  - Cada mermaid y cada imagen llevan el epígrafe `*Figura — …*`. Sacar el diagrama si el diseño lo
    pide; si no, achicarlo sin quitarle nodos.
  - Agregar de una a tres citas en el texto que existan en `bibliografia.md`.
- [ ] **c.** Comparar con `diff` la salida de `node $S/cifras.mjs` contra la de **a**.
  - Si falta un número, tiene que haber salido con un párrafo eliminado a propósito y no estar
    citado en otro punto (`grep` en `docs/`).
  - Si aparece un número nuevo, tiene que ser una suma o un total que ya estaba en otra parte del
    mismo documento.
- [ ] **d.** Correr `node $S/citas.mjs verificar`. Tiene que dar `OK`, sin títulos renumerados.
- [ ] **e.** Correr `node $S/generar.mjs` y comparar las páginas del punto con la meta del diseño.
  - Si se pasa por más de una página, seguir recortando.
  - Si se pasa por una página o menos, anotarlo en el mensaje del commit.
- [ ] **f.** Correr `npx prettier --write` sobre los archivos tocados y después
  `npx prettier --check docs`.
- [ ] **g.** Solo en `entrega-1` a `entrega-3`:
  `git diff -- docs/entrega-1 docs/entrega-2 docs/entrega-3 | grep -iE '^\+.*(mercado ?pago|ably|gemini|vercel|prisma|next\.?js|postgres|cloudflare|resend|neon)'`
  no devuelve nada.
- [ ] **h.** Commit `docs(<punto>): recorte a <n> páginas`.

| Tarea | Archivos | Meta (págs.) | Pasos propios, además del ciclo |
|---|---|---|---|
| 3 | `entrega-1/01`, `02`, `03` | 7 + 4 + 4 | Punto 1: el texto cubre nombre, objetivos principal y secundarios, organigrama, FODA y procesos (una viñeta de la consigna por título). |
| 4 | `entrega-1/04` | 6 | La tabla de 4.1.1/4.1.2 conserva **todos** los códigos RF y RNF, cada uno con una línea. Cada alternativa conserva abstract, entorno, recursos humanos, tecnología, funciones incluidas y excluidas. El Gantt preliminar conserva los recursos. |
| 5 | `entrega-2/05`, `06` | 6 + 4 | Siguen las cuatro factibilidades (5.1 a 5.4) y la elección (5.5). La tabla de flujo y los indicadores de 5.4.5 y 5.4.6 quedan **sin tocar**. |
| 6 | `entrega-3/07`, crear `anexo-a-diccionario-de-datos.md` | 7 + ≈ 10 | Mover cada `### <Entidad>` de § 7.4 al anexo como `### A.7.4 <Entidad>`. En § 7.4 queda un párrafo con la lista de entidades por subsistema y la remisión. § 7.2 en tabla `RN · regla`, con **todos** los RN. |
| 7 | `entrega-3/08`, `09`, crear `anexo-b-conteo-puntos-de-funcion.md` | 4 + 5 | Las tablas de § 9.2 a § 9.6 pasan al anexo como `## B.9.2` a `## B.9.6`, junto con «Alcance que se incorpora» de § 9.14 como `## B.9.14`. En el cuerpo, cada sección conserva su total. § 8.4 sigue con los tres tipos de prototipo. |
| 8 | `entrega-3/10`, `11` | 5 + 5 | El registro de riesgos de § 11.2 conserva **todos** los riesgos, en tabla. Los títulos de § 11.4 (`### RT-01 — …`) se mantienen, porque se citan. |
| 9 | `entrega-3/12` | 16 | Según el apartado «12 Diseño» del diseño. CU-03, CU-17 y CU-20 completos. Los otros CU conservan su `### 4.n` en 3 a 5 líneas. **§ 1.2 y § 7 siguen nombrando** las capas y la regla de dependencia, y la cola de pendientes con sus tipos de trabajo, que es lo que cita el código. |
| 10 | `entrega-final/13`, `14`, `15` | 4 + 6 + 5 | § 14.1 conserva las 22 versiones: `npm run docs:versiones` pasa. § 13.4 conserva la composición de los datos de demostración (dos consorcios de 12 y 96 unidades). § 14.4 se queda, resumida. § 14.5 a § 14.7: si `citas-base.json` no tiene citas fuera de `docs/superpowers/`, se eliminan; si las tiene, queda un párrafo o una tabla. |
| 11 | `entrega-final/16` | 14 | Según el apartado «16 Manual» del diseño. Salen 16.1, 16.6 y «Referencias normativas y trazabilidad con la arquitectura». Las rutas entre comillas invertidas (`/gastos`) se quedan: son lo que la persona ve. |
| 12 | `entrega-final/17`, `18`, y `entrega-3/12` solo en § 11 | 4 + 5 | El § 11 del diseño queda en un párrafo por subsección que remite a § 18. Ningún control que solo esté descripto en § 12.11 se pierde: si no está en § 18.3, se mueve ahí. |

---

### Tarea 13: Preliminar, introducción y conclusiones

**Archivos:**

- Modificar: `docs/00-caratula-resumen.md`.
- Crear: `docs/introduccion.md` y `docs/conclusiones.md`.

- [ ] **Paso 1:** dejar `00` con estos datos:
  - Universidad, facultad y carrera.
  - El título largo y específico.
  - Autores: «Lautaro Marchetti» y «Franco Ferrero», con legajo y correo.
  - Tutor/a, director/a y fecha de defensa: «a designar».
  - Codirector/a: «no corresponde».
  - Año académico 2026 e identificadores.

  Sacar «Profesores», el `## Índice general` y el `## Índice de ilustraciones` hechos a mano: los
  genera el generador.
- [ ] **Paso 2:** reescribir el resumen.
  - Como máximo 200 palabras, contadas con `wc -w` sobre el párrafo.
  - Los resultados se cuentan en pasado y con cifras que estén en § 13 a § 15. Hoy dice «resultados
    esperados».
  - Al pie se mantiene `*(n palabras)*`.
- [ ] **Paso 3:** escribir `introduccion.md` (una página).
  - Problema y organización (de § 1 y § 2), objetivo general (§ 3.2) y alcance.
  - Cierra con un párrafo que dice cómo está organizado el documento: entregas, anexos y bibliografía.
- [ ] **Paso 4:** escribir `conclusiones.md` (una o dos páginas).
  - Una tabla `OBJ-n · meta · resultado medido · fuente (§)`. Cada resultado sale de § 13, § 14.5 o
    § 15; si no hay medición, va «sin medir en el prototipo».
  - Un párrafo de lecciones aprendidas, tomado de § 9.14 y § 14.7, o de donde hayan quedado.
  - Un párrafo de trabajo futuro con «Funcionalidades que siguen diferidas» de § 9.14.
- [ ] **Paso 5:** correr `citas.mjs verificar` y `prettier --check docs`, y `generar.mjs`.
  - La parte preliminar mide como máximo 6 páginas: carátula, resumen, palabras clave e índices.
  - La introducción mide 1 página y las conclusiones como máximo 2.
- [ ] **Paso 6:** commit `docs(preliminar): carátula según Ordenanza 1825, introducción y conclusiones`.

---

### Tarea 14: PDF definitivo, índices del repositorio y cierre

**Archivos:**

- Modificar: `docs/pdf/Flay-documentacion-completa.pdf`.
- Borrar: `docs/pdf/00-caratula-resumen.pdf`, `docs/pdf/requisitos-catedra.pdf` y
  `docs/pdf/entrega-*/`.
- Modificar: `docs/README.md` y `README.md` (las tablas de estado, los documentos nuevos y los
  enlaces a los PDF borrados).
- Modificar `CLAUDE.md` solo donde quedó desactualizado. Por ejemplo, «18 documentos», o dónde vive
  algo que movimos a un anexo.

- [ ] **Paso 1:** correr `node $S/generar.mjs` y copiar `$S/out/Flay-documentacion-completa.pdf` a
  `docs/pdf/`. Con `pypdf`, contar las páginas: tienen que dar entre 120 y 140.
- [ ] **Paso 2:** revisar en PNG la carátula, una página del índice, una del índice de ilustraciones,
  una página de cada anexo y la primera de las conclusiones.
  - El encabezado y el pie de cada una coinciden con la Ordenanza.
  - El título de la carátula es el largo y específico.
- [ ] **Paso 3:** borrar los PDF individuales y actualizar los README y `CLAUDE.md`. Comprobar con
  `grep -rn "docs/pdf/entrega\|pdf/00-\|pdf/requisitos" README.md docs/README.md CLAUDE.md`, que
  no tiene que devolver nada.
- [ ] **Paso 4:** escribir en `$S/consigna.md` la tabla de cumplimiento de la consigna, viñeta por
  viñeta de los puntos 1 a 18 y de la Ordenanza (carátula, resumen, palabras clave, índice, cuerpo,
  bibliografía, formatos). Cada viñeta lleva la sección del PDF que la responde, y ninguna queda sin
  sección. La tabla va en la descripción del PR, no en el repositorio.
- [ ] **Paso 5:** verificación final:
  - `node $S/citas.mjs verificar` da `OK`.
  - `npx prettier --check .` pasa.
  - `npm run docs:versiones` pasa.
  - El `grep` de nombres de producto del paso **g**, aplicado sobre `git diff main`, no devuelve
    nada.
- [ ] **Paso 6:** commit `docs(pdf): unificado de <n> páginas; se retiran los PDF por punto`.
- [ ] **Paso 7:** informar al usuario:
  - las páginas antes y después, por punto;
  - lo que se movió a anexos;
  - las secciones eliminadas;
  - la tabla de cumplimiento.

  No se pushea ni se abre un PR sin que el usuario lo pida.
