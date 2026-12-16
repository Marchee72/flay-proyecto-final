# Reducción de la documentación — diseño

## Intención

El PDF unificado (`docs/pdf/Flay-documentacion-completa.pdf`) tiene **244 páginas** y el tribunal no
lo va a leer entero. El objetivo es que el cuerpo se pueda leer de corrido: lo que pide la consigna,
con el detalle que un tribunal necesita para evaluarlo. De paso, la presentación tiene que cumplir el
formato mínimo de la Ordenanza 1825 que transcribe `cronograma_proyecto_2026.pdf`, sin tener en
cuenta las fechas.

No hubo entregas parciales: todo llega junto, en un solo PDF. No hay versiones previas que conservar.

## Metas

- **Total de 120 a 140 páginas.** El cuerpo, de introducción a conclusiones con la bibliografía,
  queda cerca de 120 y los anexos en unas 18.
- Cada punto de la consigna (1 a 18 y sus viñetas) sigue respondido en el cuerpo.
- Se arreglan los incumplimientos de la Ordenanza (ver «Formato»).

## No metas

- No se cambian decisiones, cifras ni conclusiones: el recorte quita palabras, no contenido
  evaluable. Siguen iguales los precios de § 6, los PF y las horas de § 9, la elección de la
  alternativa de § 5.5 y los riesgos de § 11.
- No se tocan `guia-de-recorrido.md`, `guia-estilos.md`, `docs/superpowers/` ni el código.
- `requisitos-catedra.md` sigue en el repositorio como fuente de verdad. Solo sale del PDF.

## Anti-metas (fracaso aunque «funcione»)

- **Romper una referencia cruzada.** Que una referencia (`§ 9.11`, `punto 5.5`, `RN-07`, `CU-17`,
  `RT-04`) de docs, código o `CLAUDE.md` apunte a algo que ya no existe. Hay 113 referencias `§`
  distintas, y 41 archivos de código citan secciones de los puntos 12 a 18.
- **Renumerar secciones.** Una sección que sigue existiendo conserva su número. Si una sección
  desaparece, deja un hueco en la numeración y sus citas se redirigen.
- **Que falte una viñeta de la consigna.** El punto 4 pide abstract, entorno, recursos humanos,
  tecnología, comparación, funciones incluidas y excluidas por alternativa y Gantt preliminar con
  recursos. El punto 1 pide nombre, objetivos, organigrama, FODA y procesos. El punto 5, las cuatro
  factibilidades y la elección. El punto 14, el lenguaje y las herramientas de decisión, con su
  justificación.
- **Romper `npm run docs:versiones`.** § 14.1 tiene que seguir mencionando las 22 versiones que
  compara `scripts/verificar-versiones.mjs` y no puede decir «A fijar».
- **Meter nombres de producto** en `docs/entrega-1/` a `docs/entrega-3/` (regla de `CLAUDE.md`).

## Enfoque elegido

Se evaluaron tres caminos:

- **A. Cuerpo corto y anexos grandes.** El detalle pasa a anexos sin perder nada. Se descartó
  porque el PDF entero sigue largo y no hubo entregas que obligaran a conservar texto.
- **B. Recorte real sin anexos.** Cumple el objetivo, pero tira tablas de consulta que el código y
  otras secciones citan.
- **C. Resumen ejecutivo adelante.** Suma páginas en lugar de restarlas.

**El usuario eligió un recorte real con un anexo chico.** El cuerpo se recorta de verdad y el anexo
guarda solo material de consulta que nadie lee de corrido pero que se busca:

- **Anexo A — Diccionario de datos.** Las entidades de § 7.4.
- **Anexo B — Conteo de puntos de función.** El detalle ítem por ítem de § 9.2 a § 9.6 y la tabla
  de lo incorporado de § 9.14.

En el cuerpo, § 7.4 y § 9.2 a § 9.6 conservan su título y número, con un párrafo de síntesis (los
totales, la tabla resumen) y una línea que remite al anexo. Los subtítulos del anexo repiten el número
de la sección de origen (por ejemplo «A.7.4 Consorcio»; el formato exacto lo decide el constructor),
así una cita a § 7.4 encuentra su contenido.

## Fuente de los cambios

Los `.md` son la fuente. Se recortan los `.md` y se regenera el PDF desde ellos. No se edita el PDF.

## Qué se recorta, punto por punto

La columna «Hoy» son las páginas del unificado actual y «Meta», las de destino. Las metas son
orientativas: un punto puede pasarse si otro queda corto, siempre que el total respete las metas.

| Punto | Hoy | Meta | Qué se hace |
|---|---|---|---|
| Preliminar | 10 | 5 | Sale `requisitos-catedra` del PDF (≈ 4 págs.). Carátula, resumen, palabras clave e índice como pide la Ordenanza. |
| Introducción | — | 1 | Nueva (ver «Formato»). |
| 1 Organización | 14 | 7 | Los 4 diagramas en tamaño contenido. Procesos 1.5.x en prosa breve (as-is y problema). Se fusionan los cruces FODA y la síntesis 1.6. |
| 2 Problemas | 5 | 4 | Se resume la metodología (2.1) y se juntan las causas de una línea. |
| 3 Objetivos | 6 | 4 | Se resumen la metodología y los supuestos. OBJ-1 a OBJ-5 pasan a tabla (objetivo, indicador, meta). |
| 4 Alternativas | 10 | 6 | RF/RNF de 4.1 a tabla compacta (código y una línea), porque son la fuente de los códigos. Cada alternativa conserva todas las viñetas de la consigna, más breves. Se acorta la comparación cualitativa. Se queda la matriz ponderada. |
| 5 Factibilidad | 10 | 6 | Se acortan la legal (5.3.1 a 5.3.3) y la sensibilidad (5.4.7). Se quedan las tablas de flujo e indicadores. 5.5.3 baja a la mitad. |
| 6 Precio | 6 | 4 | Se acortan los modelos evaluados y las condiciones contractuales (6.4.5). Se quedan las cifras. |
| 7 Datos | 20 | 7 | Las reglas de negocio de 7.2 pasan a tabla (RN y una línea, porque son la fuente de los RN). § 7.4 al Anexo A. Se resumen la volumetría, los índices y las vistas. |
| 8 Metodología | 7 | 4 | Se acortan los criterios y las alternativas. Prácticas y definición de terminado en lista. Se queda 8.4, porque la consigna pide el tipo de prototipación. |
| 9 Tamaño | 15 | 5 | § 9.2 a § 9.6 y la tabla de 9.14 al Anexo B. Se quedan el método, los totales, el factor de ajuste, el esfuerzo, la decisión de alcance y la recalibración resumida. |
| 10 Gantt | 9 | 5 | La EDT pasa a tabla de un nivel. Se quedan el diagrama, el camino crítico y los hitos. Se acortan la curva de esfuerzo y la política de desvíos. |
| 11 Riesgos | 8 | 5 | Se queda el registro completo en tabla. Cada plan de respuesta, en dos o tres líneas. |
| 12 Diseño | 34 | 16 | Ver abajo. |
| 13 Prototipo | 9 | 4 | § 13.3 en una tabla de lo verificado por iteración (lo demás ya está en § 15). Se resumen el guion (13.6) y las limitaciones (13.7). § 13.4 sigue, porque la citan 9 archivos de código. |
| 14 Codificación | 15 | 6 | § 14.1: criterios, comparación en tabla, decisión, contención de C3 resumida y bibliotecas como tabla compacta (paquete, versión, uso). § 14.2 sigue. § 14.3 se resume a criterios, decisión y reemplazabilidad. § 14.4 a § 14.7 quedan en un párrafo o una tabla cada una, o se eliminan si nada las cita (ver «Referencias»). |
| 15 Pruebas | 10 | 5 | Casos críticos en tablas (caso, regla, resultado). Se resumen el registro de defectos y el informe. |
| 16 Manual | 37 | 14 | Ver abajo. |
| 17 Capacitación | 8 | 4 | Las sesiones pasan a tabla (sesión, duración, perfil, contenido). Se acortan los objetivos, la adopción y la evaluación. |
| 18 Seguridad | 11 | 5 | Los controles de 18.3 en tabla (control, amenaza, verificación). Se resumen el modelo de amenazas y la Ley 25.326. El procedimiento de incidentes (18.6), en pasos. |
| Conclusiones | — | 1–2 | Nuevas. |
| Bibliografía | (19 secciones) | 3 | Unificada (ver «Formato»). |
| Anexo A | — | ≈ 10 | Diccionario de datos. |
| Anexo B | — | ≈ 8 | Conteo de PF. |

### 12 Diseño (34 → 16)

- § 1 a § 3 (arquitectura, despliegue, modelo físico): se quedan los diagramas, con la prosa
  recortada. Los ADR de § 1.3 pasan a tabla (decisión, alternativa descartada, motivo).
- § 4 Casos de uso: se queda el diagrama de 4.1. **Tres CU completos:** CU-03 (liquidar), CU-17
  (pagar en línea) y CU-20 (asamblea), con flujo principal y alternativos abreviados. Los demás
  (CU-02, 07, 09, 10, 23, 24, 25, 26) se quedan con su número de sección (§ 4.3 a § 4.12) y en tres
  a cinco líneas: actor, disparador, resultado y la regla que lo gobierna.
- § 5 Interfaz: se quedan los principios en lista y el mapa de navegación.
- § 6 Liquidación: se queda casi entera, porque es el núcleo evaluado. Solo se acorta la prosa.
- § 7 a § 9: un párrafo cada uno más sus tablas o diagramas. Los indicadores de § 9 se quedan,
  porque son un requisito obligatorio de la consigna.
- § 10 Matriz de trazabilidad: se queda, porque la trazabilidad se evalúa. Se compacta.
- § 11 Seguridad del diseño: un párrafo por subsección (11.1 a 11.6) que remite a § 18. El detalle
  vive en § 18.

### 16 Manual de usuario (37 → 14)

- **Salen:** 16.1 (criterio editorial), 16.6 (formato de entrega) y la sección final
  «Referencias normativas y trazabilidad con la arquitectura». Ninguna sirve al usuario final.
- Se quita el detalle interno que no es del usuario: transacciones, motores y tablas de la base.
- Cada tarea queda en pasos numerados cortos. Los títulos se vuelven sobrios («Liquidar expensas»
  en lugar de «Proceso exhaustivo de liquidación mensual de expensas»).
- Se quedan los tres perfiles (administrador, operador, consorcista) y la guía rápida de 16.5.

## Formato (Ordenanza 1825)

- **Carátula.** Se usa el título específico del `.md` («Flay — Sistema web de administración de
  consorcios de propiedad horizontal con soporte a la decisión e incorporación de inteligencia
  artificial») y no «Desarrollo de Sistema: Flay — Tu consorcio online», que la Ordenanza consideraría
  genérico. Incluye universidad, facultad, carrera, autores con su nombre según DNI y año académico.
  Autores: «Lautaro Marchetti» y «Franco Ferrero», que según el usuario son los nombres completos
  del DNI. Tutor/a, director/a y fecha de defensa quedan «a designar», como en el `.md`; el PDF
  actual lista «Profesores», y eso se quita.
- **Resumen.** Hasta 200 palabras. Se revisa que hable de resultados reales y no de «resultados
  esperados», porque el sistema ya está construido.
- **Índice general.** Se genera desde los títulos reales, con número de página. Tiene que coincidir
  con la numeración (hoy dice «4.1 Alternativa A» y en el documento es 4.2). Se suman los índices de
  ilustraciones (solo figuras: los mermaid y las imágenes, cada una con epígrafe «Figura n — …»).
  No hay índice de tablas: la Ordenanza lo pide «en caso de ser necesario» y son unas 290.
- **Introducción** (1 página): problema, organización, objetivo y cómo está organizado el documento.
- **Conclusiones** (1–2 páginas): grado de cumplimiento de los objetivos OBJ-1 a OBJ-5 con las cifras
  medidas que ya están en § 13 a § 15, lecciones aprendidas y trabajo futuro (lo diferido en § 9.14).
  No se inventan cifras: todo sale del documento.
- **Bibliografía.** Una sola, en APA y orden alfabético, al final del cuerpo y antes de los anexos.
  Reemplaza las 19 secciones «Referencias». Se eliminan los duplicados. Las «citas obligatorias»
  se cumplen con citas en el texto (Autor, año) solo donde un contenido sale de una fuente: leyes,
  métodos (IFPUG, COCOMO, marco lógico, FODA, PMBOK) y normas. Son una a tres por punto. No se
  cita cada párrafo.
- **Encabezado:** «Flay — Tu consorcio online | Marchetti — Ferrero».
- **Pie:** nombre de la etapa y número de página. La «etapa» es el agrupamiento del cronograma
  (Preliminar, Primera entrega, Segunda entrega, Tercera entrega, Entrega final, Anexos).

## Referencias cruzadas

1. **Antes de recortar,** listar todas las citas (`§ n.n`, `punto n.n`, `RF-`, `RNF-`, `RN-`, `RT-`,
   `RG-`, `CU-`, `OBJ-`, `I-n`) de `docs/`, `src/`, `pruebas/`, `scripts/`, `.github/`, `CLAUDE.md` y
   `README.md`. Guardar esa lista en el scratchpad.
2. **Después del recorte,** cada cita tiene que resolver a una sección o un código que todavía
   existe en el cuerpo o en un anexo. Lo comprueba un guion descartable.
3. **Qué citas cuentan.** Cuentan las de `docs/` (salvo `docs/superpowers/`, que es registro
   histórico), `src/`, `pruebas/`, `scripts/`, `.github/`, `CLAUDE.md` y `README.md`. Una sección
   citada desde el código o desde las guías (que no se editan) **no se elimina**: se conserva
   resumida. Hoy es el caso de § 7.4, § 12.1.2, § 12.7, § 13.4, § 14.4 y § 4.1.
4. **Una sección que se elimina sin que nada la cite** deja un hueco en la numeración. Si algo la
   cita, se redirige la cita en el mismo commit o se conserva la sección resumida.

## PDF

- Se regenera **solo el unificado**. Los PDF individuales por punto se **borran** de `docs/pdf/`:
  sin entregas parciales no tienen uso, y quedarían desactualizados. Se actualizan los enlaces a
  esos PDF en `docs/README.md` y `README.md`.
- El generador de la vez anterior quedó en un scratchpad que ya no existe. Hay que escribir uno
  nuevo:
  - Convierte markdown a HTML.
  - Renderiza los mermaid en Chromium (el de Playwright).
  - Imprime con `page.pdf()` con encabezado y pie.
  - Arma el índice con número de página. Puede ser en dos pasadas: imprimir, leer en qué página cae
    cada título y volver a imprimir.
- **Estilo:** igual al unificado actual en márgenes, tipografía, tablas y aspecto de los mermaid.
  Antes de generar todo, comparar una página del nuevo contra la actual. Si no se parecen, parar y
  mostrárselo al usuario.
- El generador vive en el scratchpad, igual que la vez anterior, y no se versiona.

## Verificación

- El unificado queda entre 120 y 140 páginas.
- La lista de citas del paso 1 resuelve entera (guion descartable).
- Una tabla viñeta por viñeta de la consigna (puntos 1 a 18) contra la sección que la responde.
  Va en la descripción del PR, no en el repositorio.
- `npx prettier --check .` y `npm run docs:versiones` pasan.
- La búsqueda de nombres de producto en `docs/entrega-1` a `docs/entrega-3` (como en el plan del
  2026-12-14) no devuelve nada nuevo.
- Se actualizan las tablas de estado de `docs/README.md` y `README.md`, y las menciones de `CLAUDE.md`
  que queden desactualizadas (por ejemplo, si cambia dónde vive algo citado).

## Lo que queda al constructor

- La redacción concreta de cada recorte, dentro de las metas de páginas.
- El formato exacto de los números en los anexos.
- El orden de las tareas y la partición en commits: un commit por punto o por grupo, con mensaje
  `docs(<punto>): …`.
- Cómo implementar el índice con números de página.

## Decisiones tomadas por Claude (revisables)

- Los anexos son dos: el diccionario de datos y el conteo de PF. El resto se recorta o se resume.
- Tres CU completos en § 12: CU-03, CU-17 y CU-20.
- Se borran los PDF individuales. Solo se mantiene el unificado.
- El generador del PDF no se versiona.
- La «etapa» del pie es el agrupamiento del cronograma.
- Se usa el título largo y específico en la carátula.
- El índice de ilustraciones incluye solo figuras. No hay índice de tablas.
- Se citan fuentes en el texto solo donde un contenido sale de una fuente.
- Las citas desde `docs/superpowers/` no cuentan. Las del código y de las guías obligan a conservar la sección.
