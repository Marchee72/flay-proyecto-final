# Flay — Tu consorcio online

Sistema web de administración de consorcios de propiedad horizontal, con panel de indicadores para la
toma de decisiones y funciones asistidas por inteligencia artificial.

**Proyecto Final — Ingeniería en Sistemas de Información**
Universidad Tecnológica Nacional, Facultad Regional Rosario — Cursada 2026

Autores: Lautaro Marchetti (leg. 42037) · Franco Ferrero (leg. 42036)

---

## Documentación

Toda la documentación vive en [`docs/`](docs/) y sigue el orden de los puntos 1 a 18 del cronograma
2026 de la cátedra. El índice completo, con el estado de cada documento, está en
**[`docs/README.md`](docs/README.md)**.

| | |
|---|---|
| Consigna vigente transcripta | [`docs/requisitos-catedra.md`](docs/requisitos-catedra.md) |
| **Documento completo (PDF, 140 páginas)** | [`docs/pdf/Flay-documentacion-completa.pdf`](docs/pdf/Flay-documentacion-completa.pdf) |
| Carátula y resumen | [`docs/00-caratula-resumen.md`](docs/00-caratula-resumen.md) |
| 1° entrega — vence 11/05/2026 | [`docs/entrega-1/`](docs/entrega-1/) |
| 2° entrega — vence 29/06/2026 | [`docs/entrega-2/`](docs/entrega-2/) |
| 3° entrega — vence 26/10/2026 | [`docs/entrega-3/`](docs/entrega-3/) |
| Última entrega — prototipo hasta 18/12/2026 | [`docs/entrega-final/`](docs/entrega-final/) |
| Introducción, conclusiones, bibliografía y anexos | [`docs/`](docs/) |

El archivo [`cronograma_proyecto_2026.pdf`](cronograma_proyecto_2026.pdf) es el documento original de
la cátedra del que se desprenden todos los requisitos.

## Estado

| Etapa | Estado |
|---|---|
| Documentación de las entregas 1 a 3 (puntos 1 a 12) | Completa |
| Documentación de la última entrega (puntos 13 a 18) | Completa: prototipo, codificación y pruebas con resultados reales, manuales por rol, capacitación planificada y seguridad con el estado de cada control (auditoría externa y ensayo de restauración pendientes) |
| Etapa 0 — andamiaje (`specs/001-andamiaje/`) | Integrada el 09/09/2026: aplicación, base, verificación única y despliegue automático, sin negocio |
| Iteración 1 — núcleo (`specs/002-nucleo/`) | Integrada el 10/09/2026: sesión, consorcios con padrón, gastos con comprobantes, listado del consorcista y auditoría |
| Iteración 2 — liquidación (`specs/003-liquidacion/`) | Integrada el 10/09/2026: motor de prorrateo al centavo contra las planillas del cliente, emisión, documento por unidad, pagos e intereses |
| Iteración 3 — servicios (`specs/004-servicios/`) | Construcción cerrada: reclamos con historial y triage asistido, espacios y reservas con exclusión concurrente, comunicación y consulta documental con citas verificables, panel de indicadores y exportación abierta |
| Asistente conversacional (`specs/005-asistente-conversacional/`) | Integrado el 06/10/2026: consulta y opera en lenguaje natural dentro de lo que el rol ya puede hacer, con confirmación humana de toda escritura |
| Pago en línea (`specs/006-pago-en-linea/`) | Integrado el 15/10/2026, con confirmación resiliente el 01/11/2026: cobro de la última expensa por pasarela, solo en entorno de prueba |
| Vencimientos escalonados (`specs/015-vencimientos-escalonados/`) | Integrado el 23/10/2026: hasta tres vencimientos con recargo y arrastre del recargo y la mora |
| Asambleas (`specs/016-asambleas/`) | Integrado el 10/11/2026 y endurecido el 14/11/2026: convocatoria, poderes, quórum, votación en vivo, decisión provisoria y acta firmada |
| Revisión final y funciones de cierre | Del 13 al 23/11/2026: configuración desde documentos, privacidad hacia la IA, archivado, inquilinos por unidad e importación de padrón y ocupantes (diseños en [`docs/superpowers/`](docs/superpowers/)) |

Demostración: <https://flay-bamba-team.vercel.app> — se actualiza sola con cada integración verde
a `main`; <https://flay-bamba-team.vercel.app/api/salud> dice qué versión y qué migración está
sirviendo.

Cómo se corre y se verifica: [`CLAUDE.md`](CLAUDE.md). La puerta única es `npm run verificar`.

## Alcance del sistema

Módulos comprometidos: usuarios y habilitaciones por consorcio · consorcios y unidades funcionales ·
gastos y comprobantes digitalizados · liquidación de expensas · pagos y morosidad · reclamos con
seguimiento · reservas de espacios comunes · proveedores · novedades y documentación · notificaciones
· panel de indicadores de gestión · cobro de expensas en línea · asambleas con votación y acta ·
auditoría.

Funciones asistidas: extracción de datos desde el comprobante, clasificación de reclamos, consulta
de la documentación del consorcio en lenguaje natural, asistente conversacional, sugerencias de
configuración leídas de los documentos y borrador del acta de asamblea. Ninguna decide por sí sola: toda salida con
efecto económico requiere confirmación de una persona.

El alcance comprometido y las 23 funcionalidades diferidas están definidos en
[`docs/entrega-3/09-tamano-del-sistema.md`](docs/entrega-3/09-tamano-del-sistema.md), § 9.11.

## Notas

- La organización cliente descrita en la documentación es **ficticia**, construida para el ejercicio
  académico conforme a la consigna.
- Los documentos están en Markdown para versionarlos junto al código. Se exportan a PDF con
  encabezado y pie al momento de cada entrega, según exige la Ordenanza 1825.
- Los diagramas están escritos en Mermaid y renderizan directamente en GitHub.
