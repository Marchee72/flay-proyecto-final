# Recalibración del alcance al cierre de la iteración 1 — diseño

## Intención

La documentación todavía no se entregó y sus cifras de planificación quedaron viejas. Los puntos 9
y 10 dimensionan 433 PF sin ajustar y 770 h. No cuentan RF-27 a RF-33 (asistente, pago en línea y
asambleas), ni la ampliación de RF-02, RF-03, RF-08, RF-09 y RF-15, ni varias funciones que la tabla
de diferidas de § 9.11 manda para después de la entrega y que hoy están construidas. Hay que dejar
la documentación coherente con lo construido antes de entregarla, y también actualizar `CLAUDE.md`.

## Decisión tomada (con los integrantes)

- **Se reescriben las cifras**, no se agrega un anexo que conserve el plan viejo intacto.
- **El cierre de la cuenta es la recalibración de la razón al cerrar la iteración 1.** § 9.9.2 y la
  acción preventiva de RG-02 (§ 11) ya preveían recalibrar con las horas insumidas al cerrar cada
  iteración. Ese es el mecanismo que justifica ampliar el alcance sin cambiar la capacidad.
- Descartadas: subir la capacidad semanal (cambiar un supuesto para que entre) y dejar lo nuevo sin
  horas (deja la estimación sin cubrir lo construido).

## Consecuencia sobre la estructura

Para recalibrar tiene que existir algo anterior a la recalibración. Por eso **§ 9.1 a 9.11 se
mantienen como la estimación inicial** (1,6 h/PF, 433 PF, 770 h, 23 diferidas), y la reescritura
ocurre de la recalibración en adelante y en todo lo que depende del esfuerzo vigente.

## Qué cambia, documento por documento

### Punto 9 (`docs/entrega-3/09-tamano-del-sistema.md`)

- **§ 9.14 nueva, «Recalibración al cierre de la iteración 1».** Se agrega al final para no
  renumerar las referencias a 9.11 y 9.12. Contiene:
  1. El dato medido: iteración 1 ≈ 16 h de reloj contra 221 h planificadas (de § 14.5), con la
     misma salvedad: no hubo parte de horas, es tiempo transcurrido.
  2. Por qué no se adopta la razón medida en crudo (≈ 0,12 h/PF): no son horas persona, y una
     sola iteración no alcanza para calibrar. Se adopta una razón **conservadora R**.
  3. **El alcance que se incorpora, contado con IFPUG** y las mismas tablas y pesos de 9.2 a 9.6:
     - Las funciones de la tabla de diferidas de 9.11 que están construidas. Se verifica una por
       una contra el código. Candidatas: carga masiva de unidades (importación), anulación de
       liquidación, baja de consorcio y de documento (archivado, RN-22) y modificación de espacio
       común. Las no construidas siguen diferidas.
     - RF-27 a RF-33 y las ampliaciones de RF-02/03 (importación de padrón y ocupantes), RF-08
       (vencimientos escalonados, RN-25/26), RF-09 (medios de pago fuera de la pasarela) y RF-15
       (horario y sugerencias desde documentos).
     - La pasarela de pagos cuenta como **EIF**.
     - Las entidades salen de la matriz de trazabilidad de § 12 (ya actualizada) y de
       `prisma/schema.prisma`.
  4. El VAF se reevalúa y **solo se cambia una característica con fundamento escrito**. La
     candidata es la n.º 2, procesamiento distribuido, por la pasarela y el canal en tiempo real.
  5. **El esfuerzo vigente:** iteración 1 a 1,6 h/PF (221 h, ya insumidas) + transversales +
     iteraciones 2 y 3 (con lo incorporado) a R. **R se elige y se justifica** para que la reserva
     de contingencia sobre 984 h quede entre 15 y 25 % (el rango que ya cita 9.10), redondeada a
     una décima.
  6. Una tabla de verificación igual a la de 9.11: capacidad, esfuerzo vigente y reserva.
  7. Una tabla actualizada de funciones que siguen diferidas.
- **§ 9.12** (distribución por etapa, rol e iteración) pasa a mostrar el **esfuerzo vigente**, con una
  línea que remite a 9.14. El punto 6 toma de acá el costo.
- **§ 9.13** suma una fila con la estimación recalibrada.

### Punto 10 (`docs/entrega-3/10-diagrama-gantt.md`)

- Se reescribe al plan vigente: 10.1 (parámetros y la tabla de diferencias, con una columna o fila
  para la recalibración), 10.2 (tareas nuevas de la EDT en las iteraciones 2 y 3, con horas que
  sumen la estimación de 9.14 y su RF), 10.3 (Gantt mermaid), 10.4 (camino crítico), 10.5
  (recursos), 10.6 (curva) y 10.7 (hitos: la demo de la iteración 3 menciona asambleas y pago en
  línea).
- Todo tiene que terminar a más tardar el 18/12/2026. La 10.8 (desvíos) solo cambia si sus horas
  dejan de cerrar con la reserva nueva.

### Punto 6 (`docs/entrega-2/06-precio-y-forma-de-pago.md`)

- El costo se recalcula con el esfuerzo vigente: 6.1.1 (horas y costo por rol desde 9.12), 6.1
  (costo total con la auditoría externa), el precio del modelo 1 en 6.2, la inversión a recuperar
  y el punto de equilibrio en 6.3.3, y 6.5.
- **No cambian** los precios de 6.3.1 (abono, implementación). Son decisiones de mercado, no
  derivan del costo. Si con el costo nuevo el punto de equilibrio deja de ser razonable, se avisa,
  no se retoca el precio.

### Punto 5 (`docs/entrega-2/05-analisis-factibilidad.md`)

- La factibilidad económica es del lado del cliente (inversión de $ 5.210.000) y no depende de las
  horas de desarrollo. Solo se revisa una mención explícita al esfuerzo o costo total. Si no hay
  ninguna, no se toca.

### Punto 11 (`docs/entrega-3/11-analisis-de-riesgos.md`)

- Se agrega RG-02 a «Detonantes verificados»: no se activó, y se aplicó la acción preventiva
  (recalibración, § 9.14). Se actualizan las horas citadas (5 menciones).

### Punto 14 (`docs/entrega-final/14-codificacion.md`) § 14.5

- La columna «Planificado» pasa al plan vigente.
- Las horas reales de las iteraciones 2 y 3 se miden **igual que la 1**: la ventana entre el primer
  y el último commit de cada etapa, marcada como tiempo de reloj. Hoy la iteración 3 figura con
  ≈ 20 h y cerrada el 12/09, pero la construcción siguió hasta noviembre.
- Se reescribe el párrafo de la razón: la recalibración ya ocurrió (§ 9.14).

### Punto 13 y otros

- `docs/entrega-final/13-prototipo.md:44` cita 433 PF y 23 diferidas: pasa a las cifras vigentes.
- `00-caratula-resumen.md`, `README.md` y `docs/README.md` se revisan por cifras de esfuerzo. Hoy
  no hay ninguna.

### `CLAUDE.md`

- «la última (puntos 13–18) son esqueletos…» → las cuatro entregas están completas.
- «RN-01 a RN-22» → «RN-01 a RN-26».
- «Sigue abierto el punto 14.3… diferido hasta la iteración 3» → decidido en § 14.3, en una línea.
- Nada más. Las 35 notas siguen siendo 35.

### PDF

- `docs/pdf/` tiene un PDF por documento y uno unificado. No hay ningún script en el repositorio.
  Según los metadatos, la carátula la imprimió Chromium (`Skia/PDF`) y los demás pasaron por
  `pypdf`: se imprimió HTML con Chromium y después se partió o unió con `pypdf`.
- Se arma un guion descartable en el scratchpad que siga ese camino: markdown → HTML (mermaid
  renderizado) → impresión con el Chromium de Playwright → `pypdf`. Antes se mira una página del
  PDF actual para copiar márgenes, tipografía, encabezado y pie. Se regeneran los que cambian y el
  unificado. Si el resultado no se parece al actual, se avisa antes de commitear.
- **Decisión del constructor:** el guion no se suma al repositorio, porque nadie lo pidió. Si los
  PDF se van a regenerar seguido, conviene versionarlo.

## Restricciones

- Sin nombres de producto en `docs/entrega-1/` a `docs/entrega-3/`. La pasarela es «pasarela de
  pagos externa».
- No se rompen las referencias cruzadas. No se renumeran secciones existentes.
- No se inventan horas: lo real sale de los commits y se rotula como tiempo de reloj.
- Toda cifra derivada se recalcula con la aritmética a la vista, como el doc ya hace (VAF, AFP,
  horas, costo).
- Formato: Prettier (`format:check`) y los diagramas mermaid sin acentos en los nodos.

## Fuera de alcance

- Recalcular el precio de venta, el abono o la factibilidad del cliente.
- Tocar los puntos 1 a 4, 7, 8 y 12: ya se actualizaron en `c259486`.
- `requisitos-catedra.md` y el PDF de la cátedra.

## Lo que queda al constructor

- El valor de R, dentro de la regla de arriba.
- El reparto de las horas incorporadas entre las iteraciones 2 y 3 y entre las tareas de la EDT,
  por afinidad: vencimientos y anulación en la 2, el resto en la 3.
- Si la importación (originalmente de la iteración 1) se ubica en la 2 o en la 3: es lo que se
  incorporó después de la recalibración.
- La redacción.

## Verificación

- `grep` de 770, 433, 481, 214, 66.040.000 y 72.540.000 en `docs/`: cada aparición que queda está
  justificada (estimación inicial) o se actualizó.
- Las sumas de cada tabla se recalculan con un script descartable antes de dar por cerrada la
  sección.
- `npx prettier --check docs CLAUDE.md`.
