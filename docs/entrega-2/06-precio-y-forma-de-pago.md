# 6. Definición del precio del sistema y forma de pago

> **Requisito de la cátedra (2° Entrega, punto 6):** *"Definición del precio del sistema y forma de
> pago adoptada por el cliente."*

## 6.1 Costo de desarrollo del sistema

El precio se construye a partir del costo, aunque no se define por él.

### 6.1.1 Esfuerzo y distribución por rol

El esfuerzo de **771 horas** sale del cálculo de tamaño del punto 9, con la razón recalibrada al
cierre de la iteración 1 (punto 9.14), repartido por rol según § 4.5.3. Valores hora de la tabla
referencial del Consejo Profesional de Ciencias Informáticas de la Provincia de Santa Fe, a marzo de
2026.

| Rol | Valor hora | Horas | Subtotal |
|---|---:|---:|---:|
| Líder de proyecto | $ 106.000 | 70 | $ 7.420.000 |
| Analista funcional | $ 74.000 | 150 | $ 11.100.000 |
| Diseñador | $ 86.000 | 105 | $ 9.030.000 |
| Programador | $ 90.000 | 326 | $ 29.340.000 |
| Tester | $ 77.000 | 120 | $ 9.240.000 |
| **Subtotal costos propios** | | **771** | **$ 66.130.000** |

### 6.1.2 Costos de terceros

| Concepto | Importe |
|---|---:|
| Auditoría de seguridad y prueba de penetración externa, previa a producción | $ 6.500.000 |
| **Costo total del proyecto** | **$ 72.630.000** |

Se contrata porque la seguridad es requisito obligatorio y el equipo no puede auditar con objetividad
su propio código. Cubre autenticación, autorización, aislamiento entre consorcios, archivos subidos y
las diez categorías de riesgo web más frecuentes (OWASP Foundation, 2021b).

### 6.1.3 Costos operativos anuales por cliente

| Concepto | Costo anual |
|---|---:|
| Infraestructura (USD 45 mensuales al superar las capas gratuitas) | $ 783.000 |
| Servicios de inteligencia artificial (capa gratuita) | $ 0 |
| Soporte y mantenimiento correctivo: 20 horas anuales a $ 90.000 | $ 1.800.000 |
| **Costo de servir a un cliente del tamaño de Grupo Delta** | **$ 2.583.000** |

## 6.2 Modelos de comercialización evaluados

**Modelo 1 — Licencia única con desarrollo a medida: descartado.** El costo total de $ 72.630.000
más un margen del 35 % ($ 25.420.500) da un precio de **$ 98.050.500**, el 74 % de los honorarios
anuales de Grupo Delta y un orden de magnitud por encima del beneficio anual calculado en § 5.4.
Además, entregarlo a un solo cliente impide amortizar un desarrollo que sirve sin cambios a cualquier
administradora de la ciudad.

**Modelo 2 — Software como servicio con abono por unidad funcional: adoptado.** El cliente paga una
implementación y un abono mensual proporcional a sus unidades; el proveedor conserva el código y
presta el servicio (Kotler y Keller, 2016). Alinea el precio con la base sobre la que el cliente
cobra sus honorarios; baja la barrera de entrada ($ 4.850.000 frente a $ 98.050.500); amortiza el
desarrollo entre varios clientes; incluye la infraestructura, que opera el proveedor; y genera
ingresos recurrentes para evolucionar el producto.

## 6.3 Estructura de precios adoptada

### 6.3.1 Componentes

| Componente | Concepto | Precio |
|---|---|---:|
| **Implementación inicial** | Parametrización de la instancia, carga de consorcios, unidades y coeficientes, migración del histórico de los últimos 12 meses, carga de la documentación de cada consorcio y capacitación según el punto 17 | **$ 4.850.000**, pago único |
| **Abono mensual** | Uso del sistema, alojamiento, respaldos, actualizaciones, funciones asistidas y soporte | **$ 1.800** por unidad funcional y por mes, con un mínimo de **$ 60.000** por consorcio |
| **Consorcio incorporado con posterioridad** | Alta y parametrización de un consorcio nuevo | **$ 180.000** por consorcio |
| **Migración de histórico adicional** | Por cada 12 meses de histórico anteriores a los incluidos | **$ 320.000** por consorcio |
| **Capacitación adicional** | Más allá de las horas incluidas en la implementación | **$ 95.000** por hora |
| **Desarrollo a pedido** | Funcionalidades fuera del alcance estándar | **$ 110.000** por hora, con presupuesto previo |

El mínimo por consorcio existe porque carga de datos, soporte y liquidaciones tienen un costo fijo
por consorcio.

### 6.3.2 Aplicación a la cartera de Grupo Delta

| Tramo | Consorcios | Unidades | Base de cálculo | Importe mensual |
|---|---:|---:|---|---:|
| Consorcios por debajo del mínimo, de 12 a 28 unidades | 4 | 80 | Mínimo de $ 60.000 por consorcio | $ 240.000 |
| Consorcios por unidad, de 33 a 96 unidades | 7 | 338 | 338 × $ 1.800 | $ 608.400 |
| **Total** | **11** | **418** | | **$ 848.400** |

| Concepto | Importe |
|---|---:|
| Abono mensual | $ 848.400 |
| Abono anual | $ 10.180.800 |
| Costo por unidad funcional y por mes | $ 2.030 |
| **Peso sobre los honorarios de la administradora** | **7,7 %** |
| **Peso sobre la masa de expensas administrada** | **0,61 %** |

El sistema cuesta menos de un peso por cada ciento sesenta que el consorcio ya gasta; el cliente
puede trasladarlo como gasto ordinario ($ 2.030 por unidad y por mes) o absorberlo.

### 6.3.3 Verificación de la rentabilidad para el proveedor

| Concepto | Año 1 por cliente |
|---|---:|
| Implementación inicial | $ 4.850.000 |
| Abono anual | $ 10.180.800 |
| **Ingresos** | **$ 15.030.800** |
| Costo de servir, punto 6.1.3 | ($ 2.583.000) |
| **Margen de contribución** | **$ 12.447.800** |
| **Margen sobre ingresos** | **82,8 %** |

| Indicador | Valor |
|---|---|
| Inversión a recuperar | $ 72.630.000 |
| Clientes necesarios para el punto de equilibrio en el primer año | **6 clientes** del tamaño de Grupo Delta |
| Clientes necesarios considerando solo el abono, sin implementación | 8 clientes |
| Mercado potencial estimado en Rosario | Más de 200 administradoras registradas |

Seis clientes sobre más de doscientas administradoras registradas: el modelo es viable sin capturar
una porción significativa del mercado.

### 6.3.4 Actualización de precios

Por la inflación (A2 del FODA): **actualización trimestral** del abono y los adicionales por IPC del
INDEC del trimestre anterior, con treinta días de aviso. El abono depende de unidades, no de montos,
así que el crecimiento nominal de las expensas no lo mueve. La implementación se mantiene firme
sesenta días desde la propuesta.

## 6.4 Forma de pago adoptada por el cliente

### 6.4.1 Implementación inicial: pago contra entregables

Cada pago se libera contra la aceptación del entregable, no del calendario. El cliente tiene diez días
hábiles para observarlo; si observa, se corrige sin costo, y si no, la aceptación es tácita.

| Cuota | Momento | Entregable asociado | Porcentaje | Importe |
|---|---|---|---:|---:|
| 1 | A la firma del contrato | Instancia parametrizada, usuarios creados y capacitación inicial iniciada | 30 % | $ 1.455.000 |
| 2 | Aceptación del entregable 1 | Consorcios, unidades y coeficientes cargados y validados; gastos y comprobantes en operación | 30 % | $ 1.455.000 |
| 3 | Aceptación del entregable 2 | Liquidación de expensas operativa y validada en paralelo contra la planilla durante un período completo | 25 % | $ 1.212.500 |
| 4 | Aceptación del entregable 3 | Reclamos, reservas, documentación, indicadores de gestión y funciones asistidas en operación | 15 % | $ 727.500 |
| | | **Total** | **100 %** | **$ 4.850.000** |

La tercera cuota se ata a la validación en paralelo de la liquidación, el proceso de mayor riesgo
operativo (§ 5.1.2): ni el cliente debería pagarla antes de verificarla ni el proveedor cobrarla sin
demostrarla.

### 6.4.2 Abono mensual

Se factura desde la aceptación del entregable 2, por mes adelantado con vencimiento el día 10, por
transferencia, sobre las unidades activas al primer día del mes. La mora devenga la tasa activa del
Banco de la Nación Argentina y, a los 60 días y con intimación previa de 15, habilita a suspender el
acceso.

### 6.4.3 Período de puesta a punto

Durante los **tres meses** posteriores al entregable 4, defectos, soporte y ajustes menores de
configuración son **sin cargo**, con respuesta en 24 horas hábiles para lo que impide operar y 72 para
el resto. La funcionalidad nueva se presupuesta como desarrollo a pedido.

### 6.4.4 Soporte y mantenimiento posteriores

El abono incluye corrección de defectos, actualizaciones, alojamiento, respaldos, monitoreo,
restauración y soporte funcional en horario hábil. Se presupuestan aparte las funcionalidades nuevas,
integraciones, migraciones adicionales, capacitación extra y personalizaciones.

### 6.4.5 Condiciones contractuales relevantes

| Cláusula | Contenido |
|---|---|
| **Plazo** | Doce meses con renovación automática, salvo aviso con sesenta días |
| **Propiedad intelectual** | El código es del proveedor (Ley 11.723); el cliente tiene licencia de uso no exclusiva mientras dure el contrato |
| **Propiedad de los datos** | **Exclusiva del cliente**; el proveedor los trata por cuenta y orden de aquel |
| **Portabilidad** | Al terminar, entrega de todos los datos en formato abierto en quince días y eliminación a los treinta días siguientes |
| **Confidencialidad** | Recíproca, por dos años posteriores a la terminación |
| **Datos personales** | El proveedor es encargado del tratamiento (Ley 25.326, § 5.3) |
| **Nivel de servicio** | 99 % mensual en horario hábil; cada punto de incumplimiento bonifica el 5 % del abono |
| **Responsabilidad** | Limitada a lo abonado en los últimos doce meses, salvo dolo o culpa grave |
| **Rescisión sin causa** | Con sesenta días de preaviso; la implementación no se reintegra |

## 6.5 Síntesis

| Concepto | Valor |
|---|---:|
| Costo de desarrollo del sistema | $ 72.630.000 |
| Precio para Grupo Delta, implementación inicial | $ 4.850.000 |
| Precio para Grupo Delta, abono mensual | $ 848.400 |
| Precio para Grupo Delta, primer año | $ 15.030.800 |
| Costo mensual por unidad funcional | $ 2.030 |
| Peso sobre los honorarios del cliente | 7,7 % |
| Punto de equilibrio del proveedor | 6 clientes de tamaño equivalente |
| Modelo de pago de la implementación | Cuatro cuotas contra aceptación de entregables |
| Actualización del abono | Trimestral por IPC del INDEC |
