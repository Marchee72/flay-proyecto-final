# Flay — Tu consorcio online

**Proyecto Final — Ingeniería en Sistemas de Información**
Universidad Tecnológica Nacional, Facultad Regional Rosario — Cursada 2026

Sistema web de administración de consorcios de propiedad horizontal, con panel de indicadores para
la toma de decisiones y funciones asistidas por inteligencia artificial.

---

## Cómo está organizada esta documentación

La estructura sigue exactamente el orden de los puntos 1 a 18 del cronograma 2026 de la cátedra.
[`requisitos-catedra.md`](requisitos-catedra.md) es la fuente de verdad: contiene la consigna
transcripta y el mapeo de cada punto a su documento.

| Documento | Contenido | Estado |
|---|---|---|
| [`pdf/Flay-documentacion-completa.pdf`](pdf/Flay-documentacion-completa.pdf) | **El documento entregable**: todo lo de esta tabla en un PDF de 140 páginas, con índices, encabezado y pie | Completo |
| [`00-caratula-resumen.md`](00-caratula-resumen.md) | Carátula, resumen y palabras clave (Ord. 1825); los índices los genera el PDF | Completo |
| [`introduccion.md`](introduccion.md) | Problema, objetivo, alcance y organización del documento | Completo |
| [`requisitos-catedra.md`](requisitos-catedra.md) | Consigna 2026 transcripta + checklist (fuente de verdad; no va en el PDF) | Completo |

### 1° Entrega — vence 11/05/2026

| # | Documento | Estado |
|---|---|---|
| 1 | [Análisis de la organización](entrega-1/01-analisis-organizacion.md) | Completo |
| 2 | [Análisis de problemas](entrega-1/02-analisis-problemas.md) | Completo |
| 3 | [Análisis de objetivos](entrega-1/03-analisis-objetivos.md) | Completo |
| 4 | [Alternativas de solución](entrega-1/04-alternativas-solucion.md) | Completo |

### 2° Entrega — vence 29/06/2026

| # | Documento | Estado |
|---|---|---|
| 5 | [Análisis de factibilidad](entrega-2/05-analisis-factibilidad.md) | Completo |
| 6 | [Precio y forma de pago](entrega-2/06-precio-y-forma-de-pago.md) | Completo |

### 3° Entrega — vence 26/10/2026

| # | Documento | Estado |
|---|---|---|
| 7 | [Análisis de datos](entrega-3/07-analisis-de-datos.md) | Completo |
| 8 | [Metodología de desarrollo](entrega-3/08-metodologia-desarrollo.md) | Completo |
| 9 | [Cálculo del tamaño del sistema](entrega-3/09-tamano-del-sistema.md) | Completo |
| 10 | [Diagrama de Gantt](entrega-3/10-diagrama-gantt.md) | Completo |
| 11 | [Análisis de riesgos](entrega-3/11-analisis-de-riesgos.md) | Completo |
| 12 | [Diseño](entrega-3/12-diseno.md) | Completo |

### Última Entrega — prototipo hasta 18/12/2026

| # | Documento | Estado |
|---|---|---|
| 13 | [Prototipo](entrega-final/13-prototipo.md) | Completo |
| 14 | [Codificación](entrega-final/14-codificacion.md) | Completo |
| 15 | [Pruebas](entrega-final/15-pruebas.md) | Completo |
| 16 | [Manual de usuario](entrega-final/16-manual-usuario.md) | Completo |
| 17 | [Cronograma de capacitación](entrega-final/17-cronograma-capacitacion.md) | Completo |
| 18 | [Seguridad](entrega-final/18-seguridad.md) | Completo |

### Cierre y anexos

| Documento | Contenido | Estado |
|---|---|---|
| [`conclusiones.md`](conclusiones.md) | Resultados frente a cada objetivo, lecciones y trabajo futuro | Completo |
| [`bibliografia.md`](bibliografia.md) | Bibliografía única en formato APA | Completo |
| [`anexo-a-diccionario-de-datos.md`](anexo-a-diccionario-de-datos.md) | Diccionario de datos completo (detalle de § 7.4) | Completo |
| [`anexo-b-conteo-puntos-de-funcion.md`](anexo-b-conteo-puntos-de-funcion.md) | Conteo detallado de puntos de función (detalle de § 9.2 a § 9.6 y § 9.14) | Completo |

### Guías y documentos de apoyo

| Documento | Contenido |
|---|---|
| [`guia-de-recorrido.md`](guia-de-recorrido.md) | Roles, navegación, matriz de permisos y recorrido sugerido por la aplicación |
| [`guia-estilos.md`](guia-estilos.md) | Guía de estilos visuales de la interfaz (ejemplo en [`guia-estilos-ejemplo.html`](guia-estilos-ejemplo.html)) |
| [`superpowers/`](superpowers/) | Diseños y planes de las funciones incorporadas desde septiembre de 2026, y los informes de usabilidad y de análisis de asambleas |

---

## Requisitos obligatorios y dónde se cumplen

| Requisito de la cátedra | Dónde |
|---|---|
| Herramientas para la toma de decisiones basadas en datos del sistema | [`12-diseno.md` § Módulo de indicadores](entrega-3/12-diseno.md#9-módulo-de-indicadores-para-la-toma-de-decisiones) |
| Buenas prácticas de seguridad | [`12-diseno.md` § Seguridad](entrega-3/12-diseno.md#11-seguridad-del-diseño) y [`18-seguridad.md`](entrega-final/18-seguridad.md) |

## Antecedentes

El proyecto se inició en 2026 en el marco del Programa Sistemas 360. La documentación se elaboró
alineada al cronograma 2026 de la cátedra y a la Ordenanza 1825: análisis de la organización, árboles
de problemas y objetivos, comparación de alternativas, factibilidad económico-financiera del cliente,
análisis de datos, tamaño del sistema y análisis de riesgos.

## Notas de formato para la entrega

Los documentos están en Markdown para poder versionarlos y editarlos junto al código, y se publican
unificados en [`pdf/Flay-documentacion-completa.pdf`](pdf/Flay-documentacion-completa.pdf), con
encabezado (título del proyecto y apellidos) y pie (nombre de la
etapa y número de página) según exige el punto 7 de la Ordenanza 1825. Los diagramas están escritos en
Mermaid y renderizan en GitHub, VS Code y en la mayoría de los exportadores a PDF.
