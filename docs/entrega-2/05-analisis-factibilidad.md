# 5. Análisis de factibilidad

> **Requisito de la cátedra (2° Entrega, punto 5):** *"Análisis de factibilidad: factibilidad
> operacional, factibilidad técnica, factibilidad legal, factibilidad económico-financiera (para la
> empresa donde se implementará el sistema). Elección de una alternativa – Justificación."*

## 5.0 Convenciones de la evaluación

| Parámetro | Valor adoptado |
|---|---|
| Moneda | Pesos argentinos, en moneda constante de **marzo de 2026** |
| Tipo de cambio de referencia | USD 1 = $ 1.450 |
| Horizonte de evaluación | 3 años |
| Tasa de descuento real | 12 % anual |
| Costo laboral horario cargado, personal administrativo de Grupo Delta | $ 9.000 |
| Honorarios de administración | 8 % sobre la masa liquidada |
| Fuente de los valores profesionales | Tabla de honorarios del Consejo Profesional de Ciencias Informáticas de la Provincia de Santa Fe, valores de referencia orientativos |

Los valores de partida salen de la cuantificación del punto 2.7 y del relevamiento del punto 1.

## 5.1 Factibilidad operacional

¿Puede y quiere la organización operar el sistema, y resuelve el problema planteado?

### 5.1.1 Capacidad de los usuarios

| Grupo de usuarios | Cantidad | Evaluación |
|---|---|---|
| Socio gerente | 1 | Sin barrera: usa planillas, correo y banca electrónica |
| Área Contable y Liquidaciones | 1 | Sin barrera: usuaria avanzada de planillas, la de mayor impacto y la que más gana |
| Área Administrativa | 2 | Sin barrera |
| Área de Mantenimiento | 1 | Uso móvil: cubierto por RNF-01 |
| Propietarios e inquilinos | 418 unidades | **Barrera real y parcial** (incluye adultos mayores): es el riesgo de adopción principal |

El sistema **no elimina los canales tradicionales**: la liquidación se sigue imprimiendo y enviando
por correo, y el reclamo telefónico lo carga la administrativa en nombre del vecino. La adopción
digital es meta (OBJ-5, 70 % de las unidades), no condición: **el beneficio principal (horas y
trazabilidad) se obtiene aunque ningún consorcista se registre**, porque depende de digitalizar el
proceso interno.

### 5.1.2 Impacto sobre los procesos y las personas

| Proceso | Resistencia esperada | Tratamiento |
|---|---|---|
| Liquidación de expensas | **Media-alta:** la responsable domina su planilla y teme perder control del cálculo | Dos períodos en paralelo, comparando hasta coincidir al centavo |
| Carga de gastos | Baja: es menos trabajo que hoy | — |
| Gestión de reclamos | **Media:** hace visible el trabajo pendiente | Presentarlo como descarga (evita reiteraciones), no como control |
| Rendición a copropietarios | Baja, y positiva en los consorcios | Comunicarlo como diferencial en las asambleas |
| Reservas | Baja | El encargado sigue cargando para quien no use la aplicación |

La liquidación es el punto crítico: el proceso más delicado y dependiente de una persona (D5). La
operación en paralelo duplica el trabajo dos meses, pero es la única forma de construir confianza
sobre un cálculo con dinero de terceros.

### 5.1.3 Estructura de soporte

No hace falta personal técnico. El soporte de los primeros tres meses es del equipo de desarrollo
(punto 6); la operación posterior no exige administrar infraestructura en la alternativa A, sí en B.

### 5.1.4 Conclusión

**Es operacionalmente factible.** Lo usa el personal actual sin perfiles nuevos, ataca las cinco
causas del punto 2 dentro del alcance de 2.6 y su beneficio principal no depende de la adopción de los
consorcistas. Condiciones: liquidación en paralelo durante la transición y capacitación (punto 17).

## 5.2 Factibilidad técnica

### 5.2.1 Disponibilidad de la tecnología

Ambas alternativas usan tecnologías maduras, con documentación abierta y varias implementaciones
equivalentes. El riesgo técnico es bajo en todos los componentes salvo dos, de riesgo **medio**: el
índice vectorial para búsqueda semántica (extensión estándar del motor relacional, pero la pieza menos
habitual y menos conocida por el equipo) y los servicios de extracción y clasificación (dependen de
terceros; mitigado por RNF-14 y RNF-15).

### 5.2.2 Capacidad del equipo

| Competencia | Nivel | Brecha y plan |
|---|---|---|
| Desarrollo web con componentes y tipado estático | Avanzado | Ninguna |
| Modelado y consulta relacional | Avanzado | Ninguna |
| Mapeadores objeto-relacional, despliegue gestionado | Intermedio | Menor: se cubre en la iteración 1 y en el diseño |
| Administración de servidores y endurecimiento | **Básico** | **Significativa y permanente, solo en la alternativa B** |
| Búsqueda semántica e índices vectoriales | **Básico** | **Significativa**: prueba de concepto anticipada (punto 11) |
| Servicios de extracción y clasificación | Básico-intermedio | Moderada: prueba de concepto sobre comprobantes reales |

La brecha en administración de servidores es determinante: solo existe en B y no se cierra nunca.

### 5.2.3 Requerimientos técnicos de la organización

Ninguno requiere inversión: Grupo Delta tiene 4 computadoras y 3 teléfonos con navegador vigente,
fibra óptica de 300 Mb y una multifunción con escáner. No posee servidor ni personal técnico, y en la
alternativa A no los necesita.

### 5.2.4 Verificación de los requerimientos no funcionales críticos

| Requerimiento | ¿Alcanzable? | Fundamento |
|---|---|---|
| RNF-07: 100 unidades en menos de 30 segundos | Sí | El prorrateo es aritmética sobre 100 filas; los documentos se generan en diferido |
| RNF-08: disponibilidad del 99 % | Sí en A; con esfuerzo en B | En B depende de la operación del propio equipo |
| RNF-06: respuesta bajo 2 segundos en el 95 % | Sí | Del orden de 10⁴ a 10⁵ registros anuales, con índices |
| RNF-14: degradación ante falla de servicios externos | Sí | Condiciona el diseño del punto 12 |

### 5.2.5 Conclusión

**Es técnicamente factible en ambas alternativas.** La brecha en búsqueda semántica se resuelve con
pruebas de concepto; la de infraestructura solo evitándola, lo que favorece a A.

## 5.3 Factibilidad legal

### 5.3.1 Marco normativo aplicable a la actividad administrada

| Norma | Impacto sobre el sistema |
|---|---|
| **Ley 26.994, Código Civil y Comercial**, arts. 2037 a 2072 (propiedad horizontal) | La unidad funcional es el sujeto de la obligación de pago y su coeficiente la base del prorrateo; el certificado de deuda debe poder emitirse con el detalle que exige su ejecución |
| **CCyC art. 2067** (obligaciones del administrador) | Rendición documentada (RF-05, RF-10). Al cesar se entregan libros y documentación (inc. j): por eso un consorcio se archiva y no se borra (RN-22) |
| **CCyC art. 328** (conservación por diez años) | Nada con historia se borra: consorcios, espacios y documentos se archivan (RN-22); la bitácora se retiene ese plazo (punto 12, § 11.4) |
| **Ley 27.551** (locaciones) | Las expensas ordinarias son del inquilino y las extraordinarias del propietario: **cada gasto se clasifica** y cada usuario ve lo que le corresponde |
| **Ordenanza 9679** de Rosario | Fundamenta la rendición y el acceso del consorcista a comprobantes y liquidaciones |
| **Ley 11.723** (propiedad intelectual) | Titularidad del código y la documentación, instrumentada en el contrato del punto 6 |

### 5.3.2 Protección de datos personales

Se tratan nombre, documento, domicilio, teléfono, correo y **situación de deuda**, el dato más
sensible. La Ley 25.326 (Congreso de la Nación Argentina, 2000) se cumple así: finalidad determinada
y sin cesiones; consentimiento con aviso de privacidad al alta; rectificación autogestionada de los
datos de contacto; exportación de los datos propios y baja documentada; medidas de seguridad de los
puntos 12 y 18; y asistencia a Grupo Delta, responsable del tratamiento, para registrar la base ante
la autoridad de aplicación.

**Listado de morosos.** La nómina nominada de deudores **solo la ven el administrador y el consejo
de propietarios**; al resto se le muestra el dato agregado (monto total adeudado y unidades en mora).
Difundirla en cartelera o en la aplicación sería un tratamiento sancionatorio no consentido.

### 5.3.3 Tratamiento por parte de servicios de terceros

La plataforma y la base de datos, el correo transaccional y los servicios de inteligencia artificial
procesan datos fuera de Grupo Delta. La ley lo admite con condiciones, que se instrumentan así:
proveedores con cláusulas de tratamiento por cuenta del responsable; **minimización** (a la IA se
envía el comprobante o el texto del reclamo, nunca la nómina de propietarios ni la deuda); registro
de cada invocación; desactivación por consorcio con vuelta al proceso manual (RNF-14); aviso de
privacidad que lo informa; y **ninguna decisión automatizada**: ninguna salida de un servicio
automático impacta un dato económico sin validación de una persona. Esto sostiene a la vez el
cumplimiento legal y la confianza del cliente.

### 5.3.4 Licenciamiento del software utilizado

Todas las dependencias tienen licencias permisivas de código abierto con uso comercial; un
inventario verificado antes de cada entrega descarta licencias recíprocas fuertes.

### 5.3.5 Conclusión

**Es legalmente factible.** Tres exigencias se incorporaron como requisitos: distinguir expensas
ordinarias y extraordinarias, restringir la nómina de morosos y validar por una persona toda salida
automática con efecto económico.

## 5.4 Factibilidad económico-financiera para Grupo Delta

Desde la perspectiva de **la organización cliente**, como pide la consigna; el negocio del equipo
desarrollador está en el punto 6. Método de evaluación de proyectos de Sapag Chain y Sapag Chain
(2014).

### 5.4.1 Situación de partida

| Concepto | Valor mensual | Valor anual |
|---|---:|---:|
| Masa de expensas administrada | $ 138.000.000 | $ 1.656.000.000 |
| Honorarios de administración, 8 % | $ 11.040.000 | $ 132.480.000 |
| Unidades funcionales | 418 | |
| Honorario promedio por unidad | $ 26.411 | $ 316.932 |

### 5.4.2 Costos para Grupo Delta

| Concepto | Momento | Importe |
|---|---|---:|
| Implementación inicial: parametrización, migración de datos de los 11 consorcios y capacitación | Año 0 | $ 4.850.000 |
| Horas internas dedicadas a la migración y validación, 40 h a $ 9.000 | Año 0 | $ 360.000 |
| **Total inversión inicial** | | **$ 5.210.000** |
| Abono mensual del servicio, según el esquema del punto 6 | Años 1 a 3 | $ 848.400 |
| **Costo operativo anual** | | **$ 10.180.800** |
| Abono adicional por unidades incorporadas, $ 1.800 por unidad | Desde el año 2 | Según crecimiento |

El abono incluye alojamiento, respaldos, actualizaciones y soporte.

### 5.4.3 Beneficios cuantificados

**B1 — Ahorro de horas administrativas**, sobre la línea de base del punto 2.7:

| Actividad | Horas mensuales actuales | Horas mensuales estimadas con el sistema | Ahorro |
|---|---:|---:|---:|
| Liquidación de expensas de los 11 consorcios | 38,0 | 10,0 | 28,0 |
| Atención de reclamos reiterados | 20,0 | 8,0 | 12,0 |
| Búsqueda de comprobantes en el archivo | 8,0 | 0,5 | 7,5 |
| **Total** | **66,0** | **18,5** | **47,5 h/mes** |

Valorizado a $ 9.000 la hora: **$ 427.500 mensuales, $ 5.130.000 anuales**.

**B2 — Menor gestión de cobranza.** Con la deuda por unidad al día, 10 horas mensuales menos:
**$ 1.080.000 anuales**.

**B3 — Menos honorarios incobrables.** La incobrabilidad baja de 1,5 % a 0,8 % por detección temprana
(OBJ-4.1): 0,7 puntos sobre $ 138.000.000 mensuales son $ 966.000 recuperados por mes, y su 8 % de
honorarios, **$ 927.360 anuales**.

**B4 — Crecimiento sin ampliar la planta.** Las 47,5 horas liberadas (aproximadamente el 30 % de una
jornada) permiten unas 100 unidades más; a $ 26.411 por unidad son $ 31.693.200 anuales. **Se computa
el 50 %**, porque el resto depende de la gestión comercial: **$ 14.750.000 anuales desde el año 2**,
con un segundo tramo igual en el año 3.

### 5.4.4 Beneficios no cuantificados

No entran al flujo, para no inflarlo: la retención de consorcios (perder uno promedio de 38 unidades
cuesta $ 12.043.416 anuales, pero la atribución sería arbitraria), el menor riesgo de sanciones, el
fin de la dependencia de una persona y la mejor posición competitiva.

### 5.4.5 Flujo de fondos incremental

Valores en miles de pesos constantes de marzo de 2026.

| Concepto | Año 0 | Año 1 | Año 2 | Año 3 |
|---|---:|---:|---:|---:|
| B1 Ahorro de horas administrativas | — | 5.130 | 5.130 | 5.130 |
| B2 Menor gestión de cobranza | — | 1.080 | 1.080 | 1.080 |
| B3 Reducción de incobrables | — | 927 | 927 | 927 |
| B4 Honorarios por crecimiento | — | — | 14.750 | 29.500 |
| **Total beneficios** | — | **7.137** | **21.887** | **36.637** |
| Inversión inicial | (5.210) | — | — | — |
| Abono del servicio | — | (10.181) | (10.181) | (10.181) |
| Abono adicional por crecimiento | — | — | (2.160) | (4.320) |
| **Total costos** | **(5.210)** | **(10.181)** | **(12.341)** | **(14.501)** |
| **Flujo neto** | **(5.210)** | **(3.044)** | **9.546** | **22.136** |
| Flujo descontado al 12 % | (5.210) | (2.718) | 7.610 | 15.756 |
| **Flujo acumulado sin descontar** | (5.210) | (8.254) | 1.292 | 23.428 |

### 5.4.6 Indicadores de rentabilidad

| Indicador | Valor | Lectura |
|---|---|---|
| **Valor Actual Neto (12 %)** | **$ 15.438.000** | Positivo: el proyecto crea valor para Grupo Delta |
| **Tasa Interna de Retorno** | **≈ 78 % anual** | Muy superior al costo de oportunidad del 12 % |
| **Período de recupero** | **22 meses** | Se recupera la inversión promediando el segundo año |
| **Relación beneficio-costo descontada** | 1,45 | Cada peso invertido retorna 1,45 |

**El año 1 es deficitario en $ 3.044.000**, y es esperable: la inversión y el abono se pagan desde
el mes uno y el crecimiento de cartera llega después de un ciclo comercial. Es el 2,3 % de los
honorarios anuales de $ 132.480.000, financiable.

### 5.4.7 Análisis de sensibilidad

Sobre las dos variables más inciertas: el ahorro de horas y la conversión de capacidad en cartera.

| Escenario | Supuesto | VAN | TIR | Recupero |
|---|---|---:|---:|---:|
| **Optimista** | Ahorro de horas 20 % superior; el crecimiento se atribuye al 70 % | $ 27.900.000 | 118 % | 17 meses |
| **Base** | Los supuestos de 5.4.3 | $ 15.438.000 | 78 % | 22 meses |
| **Pesimista** | Ahorro de horas 30 % inferior; el crecimiento se atribuye al 30 % | $ 2.190.000 | 20 % | 33 meses |
| **Crítico** | Se elimina íntegramente B4: la capacidad liberada no se convierte en cartera nueva | **($ 12.180.000)** | Negativa | No se recupera |

**Hallazgo central: si Grupo Delta no convierte en cartera la capacidad liberada, el proyecto no se
justifica por sí solo.** Los ahorros, $ 7.137.000 anuales, no cubren el abono de $ 10.181.000. El
sistema es condición necesaria y no suficiente; se traslada al punto 11 como riesgo y al punto 6 como
argumento del esquema de precios.

### 5.4.8 Conclusión

**Es económicamente factible en los escenarios base y pesimista**, con VAN positivo y recupero en 22
meses, condicionado a convertir la capacidad liberada en cartera nueva, algo monitoreable con los
propios indicadores del sistema.

## 5.5 Elección de la alternativa y justificación

### 5.5.1 Resultado de las cuatro factibilidades

| Factibilidad | Alternativa A | Alternativa B |
|---|---|---|
| Operacional | Factible | Factible: no hay diferencia para el usuario |
| Técnica | Factible sin brechas críticas | Factible **con una brecha permanente**: administración de infraestructura |
| Legal | Factible, con la salvedad de que los datos se alojan en la nube del proveedor | Factible, con mayor control sobre la localización de los datos |
| Económico-financiera | VAN $ 15.438.000, recupero 22 meses | VAN inferior: mayor costo operativo y mayor esfuerzo de construcción |

### 5.5.2 Decisión

> **Se adopta la Alternativa A: aplicación web integrada sobre plataforma en la nube gestionada.**

### 5.5.3 Justificación

1. **Es la única que no exige una capacidad que nadie tiene.** Grupo Delta no tiene área de sistemas
   (punto 1.3) y el equipo tiene nivel básico en administración de servidores; B impone 6 a 8 horas
   mensuales permanentes que nadie puede sostener. Es una restricción estructural, no una preferencia.
2. **El costo arranca en cero y crece con el uso**, determinante para esta escala y para un proyecto
   sin presupuesto; B cobra desde el primer día, antes de tener una función utilizable.
3. **Ahorra esfuerzo de construcción**, el recurso más escaso con 24 horas semanales y plazos fijos:
   evita la duplicación entre contrato, servidor y cliente, y esas horas van a liquidación,
   indicadores y funciones asistidas.
4. **Su desventaja, ceder control sobre el entorno y la ubicación de los datos, es acotada:** según
   § 4.4.3 solo invertiría la decisión una exigencia de radicación local que no existe. Se mitiga con
   la región más próxima, cláusulas de tratamiento y respaldos exportables.
5. **Favorece la continuidad**: con costo cero el prototipo sigue publicado después de la instancia
   académica.

### 5.5.4 Condiciones que acompañan la decisión

| Condición | Verificación | Punto donde se trata |
|---|---|---|
| Ninguna función crítica del negocio puede depender exclusivamente de un servicio de terceros | Prueba de degradación por cada servicio externo | 12 y 15 |
| Los datos deben poder exportarse íntegramente en formato abierto en cualquier momento | Procedimiento de exportación probado antes de la puesta en marcha | 12 y 18 |
| La brecha en búsqueda semántica debe resolverse con prueba de concepto antes de comprometer RF-20 | Prueba de concepto sobre un reglamento de copropiedad real | 11 |
