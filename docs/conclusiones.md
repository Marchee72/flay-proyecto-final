# Conclusiones

## Resultados frente a los objetivos

Las metas de § 3.4 se miden a doce meses de la puesta en marcha, que no ocurrió; el prototipo mide si el sistema hace posible cada una:

| Objetivo | Meta a 12 meses | Resultado medido en el prototipo | Fuente |
|---|---|---|---|
| OBJ-1 Automatizar la liquidación | Menos de 12 h mensuales para la cartera | Coincidencia al centavo con tres liquidaciones reales; 100 unidades en 1.155 ms en la peor de cinco corridas. Las horas mensuales, sin medir en el prototipo | § 15.2, § 14.5 |
| OBJ-1.1 Carga asistida | ≥ 80 % de gastos sin transcripción completa | 149 de 150 campos leídos bien sobre 30 comprobantes | PI-01 |
| OBJ-1.2 Coeficientes validados | 11 de 11 consorcios suman 100 % | Ningún padrón se guarda si no suma exactamente 100 % | § 13.3 |
| OBJ-1.3 Liquidación sin depender de una persona | ≥ 3 personas capacitadas | Sin medir en el prototipo: la capacitación es un plan (punto 17) | § 17.3 |
| OBJ-2 Comprobantes digitales | ≥ 95 % de gastos con comprobante | Cada gasto se publica con su comprobante, visible desde el teléfono. El porcentaje, sin medir | § 13.3 |
| OBJ-3 Reclamos en el sistema | ≥ 85 % ingresados por el sistema | Estado, responsable obligatorio, aviso en cada cambio y sugerencia de rubro y urgencia. El porcentaje, sin medir | § 13.3 |
| OBJ-4 Indicadores para decidir | 7 de 7 objetivos con indicador | Seis indicadores validados contra un cálculo independiente en 554 filas, sin diferencias; el panel responde con p95 de 184 ms | § 13.3, PN-01 |
| OBJ-5 Comunicación centralizada | ≥ 70 % de unidades con cuenta activa | Novedades, asambleas y consulta en lenguaje natural (20 de 20 preguntas con el fragmento correcto). La adhesión, sin medir | PI-06 |

El sistema liquida exacto y rápido sin depender de una persona, y deja cada gasto y cada reclamo a la vista de quien paga; que las metas se alcancen depende de la adopción, que solo mide la operación real.

## Lecciones aprendidas

La estimación supuso dos estudiantes escribiendo código a mano, y se construyó en sesiones asistidas con la especificación y las pruebas como entrada. La
recalibración de § 9.14 incorporó funciones diferidas en lugar de quitar alcance, y la reserva quedó entera (§ 14.5): hay que planificar el modo de construir, no solo el tamaño. Las
pruebas contra el entorno real encontraron lo que la integración continua no veía —la cola comparaba
el reloj del proceso con el de la base; el extractor real inventaba datos sobre una foto borrosa
(D-05)—. Y las invariantes son confiables porque viven en la base de datos, no en el código que las respeta.

## Trabajo futuro

Antes de producción quedan los pendientes de § 18.8, la validación de las pantallas (§ 13.2) y la
capacitación (punto 17); después, las funcionalidades diferidas de § 9.14 (50 puntos de función),
con su paliativo (§ 9.11).
