# 1. Análisis de la organización donde se implementará el sistema

> **Requisito de la cátedra (1° Entrega, punto 1):** *"Análisis de la organización donde se
> implementará el sistema: nombre de la organización, objetivos principales y secundarios,
> organigrama, matriz FODA, análisis de los principales procesos."*

## 1.1 Nombre y presentación de la organización

**Grupo Delta — Administración de Consorcios S.R.L.** Córdoba 1750, piso 4, oficina B, Rosario,
Santa Fe. Administra consorcios de propiedad horizontal desde hace 14 años y es representativa del
grueso del mercado de la ciudad.

| Indicador | Valor |
|---|---|
| Consorcios administrados | 11 |
| Unidades funcionales bajo administración | 418 |
| Unidades por edificio (mínimo / promedio / máximo) | 12 / 38 / 96 |
| Empleados | 5, incluido el socio gerente |
| Masa mensual de expensas administrada | aproximadamente $ 138.000.000 |
| Modelo de ingreso | porcentaje sobre el total liquidado de cada consorcio |
| Antigüedad promedio de los edificios | 27 años |
| Proveedores habituales | 34, registrados informalmente en una agenda de contactos |

Está inscripta en el **Registro Público de Administradores de Consorcios** de la Municipalidad de
Rosario (Ordenanza 9679), lo que le impone obligaciones de rendición e información a los
copropietarios que hoy cumple a mano. El mercado está atomizado: administradoras unipersonales,
estudios contables y tres o cuatro firmas grandes que ya ofrecen una aplicación propia. Grupo Delta
compite por trato personal, pero pierde licitaciones cuando el consorcio pide "una app para ver las
expensas".

## 1.2 Objetivos de la organización

**Objetivo principal.** Administrar consorcios de propiedad horizontal en Rosario cumpliendo la
normativa vigente, con un resultado económico sostenible a partir de los honorarios por unidad
funcional administrada.

**Objetivos secundarios:**

| Código | Objetivo secundario | Cómo lo mide hoy la organización |
|---|---|---|
| OS-1 | Liquidar las expensas de todos los consorcios antes del día 5 de cada mes | Fecha efectiva de envío, por consorcio |
| OS-2 | Reducir el índice de morosidad de la cartera por debajo del 12 % | Deuda vencida sobre masa liquidada |
| OS-3 | Retener los consorcios existentes y renovar los contratos anuales de administración | Consorcios perdidos por año |
| OS-4 | Incorporar entre 2 y 3 consorcios nuevos por año sin ampliar la planta de personal | Altas netas anuales sobre cantidad de empleados |
| OS-5 | Cumplir en tiempo y forma las obligaciones de rendición e información de la Ordenanza 9679 | Reclamos formales e intimaciones recibidas |
| OS-6 | Resolver los reclamos de mantenimiento en un plazo acorde a su urgencia | **No se mide:** no existe registro sistemático |
| OS-7 | Sostener una red de proveedores confiables y con precios competitivos | **No se mide:** la evaluación es subjetiva |

Que OS-6 y OS-7 no tengan indicador es un hallazgo en sí: la organización declara objetivos que no
puede verificar porque el proceso no genera el dato.

## 1.3 Organigrama

```mermaid
graph TD
    A["<b>Socio Gerente</b><br/>Administrador matriculado<br/>1 persona"]
    A --> B["<b>Área Administrativa</b> - 2 personas<br/>Atención a propietarios e inquilinos<br/>Recepción de reclamos<br/>Archivo y correspondencia<br/>Asambleas y actas"]
    A --> C["<b>Área Contable y Liquidaciones</b> - 1 persona<br/>Carga de gastos y comprobantes<br/>Liquidación mensual de expensas<br/>Cobranzas y morosidad<br/>Sueldos del personal de edificios"]
    A --> D["<b>Área de Mantenimiento y Proveedores</b> - 1 persona<br/>Coordinación de reparaciones<br/>Pedido y comparación de presupuestos<br/>Seguimiento de trabajos en curso"]
    A -.-> E(["Contador externo<br/><i>servicio tercerizado</i>"])
    A -.-> F(["Estudio jurídico<br/><i>servicio tercerizado</i>"])
```

*Ilustración 1 — Organigrama de Grupo Delta S.R.L.*

Es una estructura funcional plana con dos consecuencias para el proyecto. **No hay área de
sistemas**: la solución debe operar sin administrador de infraestructura ni soporte técnico interno,
lo que condiciona la elección tecnológica del punto 4. Y **las personas concentran el
conocimiento**: la liquidación depende de una sola persona, y su ausencia detiene los 11 consorcios.

## 1.4 Matriz FODA

| **Fortalezas** | **Debilidades** |
|---|---|
| **F1.** Catorce años de trayectoria y reputación en Rosario. | **D1.** Los procesos centrales corren sobre planillas de cálculo, sin control de versiones ni respaldo. |
| **F2.** Trato personal con los consorcistas, valorado en las renovaciones. | **D2.** Los comprobantes de gasto se archivan en papel y solo se muestran si un propietario los pide. |
| **F3.** Administrador matriculado e inscripto en el Registro Público municipal. | **D3.** Los reclamos entran por teléfono y mensajería, sin registro, estado, plazo ni responsable. |
| **F4.** Conocimiento profundo de la normativa de propiedad horizontal y de la operatoria bancaria. | **D4.** La morosidad se detecta al cierre del mes siguiente, con la deuda ya consolidada. |
| **F5.** Red consolidada de proveedores de confianza. | **D5.** La liquidación recae en una única persona. |
| **F6.** Estructura chica, que decide y ejecuta rápido. | **D6.** No hay indicadores de gestión: se decide por intuición y memoria. |
| | **D7.** Los proveedores están en una agenda, sin histórico de trabajos, costos ni desempeño. |
| | **D8.** La comunicación con los vecinos se dispersa entre carteleras, mensajería y correos. |

| **Oportunidades** | **Amenazas** |
|---|---|
| **O1.** La Ordenanza 9679 exige rendición detallada: la transparencia pasó de diferencial a obligación. | **A1.** Las administradoras grandes ya ofrecen aplicación, y los consorcios la piden en las licitaciones. |
| **O2.** Alta penetración de teléfonos inteligentes en todos los grupos etarios. | **A2.** La inflación desactualiza las expensas y aumenta la conflictividad. |
| **O3.** Infraestructura en la nube accesible, con capas gratuitas suficientes para este volumen. | **A3.** Las obligaciones de rendición más estrictas aumentan el riesgo de sanciones. |
| **O4.** Demanda creciente de transparencia por el peso de las expensas en el presupuesto familiar. | **A4.** La normativa de datos personales impone obligaciones sobre la información de los consorcistas. |
| **O5.** Consorcios vecinos insatisfechos con su administradora: hay mercado sin bajar honorarios. | **A5.** Escasez y rotación de proveedores de mantenimiento confiables. |

Los cruces que dan origen al proyecto:

| Cruce | Tipo | Estrategia |
|---|---|---|
| F1–F2 × O5 | Ofensiva | Captar consorcios insatisfechos con un servicio digital que hoy no se puede sostener con planillas. |
| **D1–D2–D3 × A1** | **Defensiva** | **Digitalizar los procesos centrales es condición para no perder la cartera.** Es el disparador directo del sistema. |
| D2 × O1–O4 | Reorientación | Convertir la obligación de rendir en diferencial, publicando cada comprobante al copropietario. |
| D4–D6 × A2 | Supervivencia | Sin indicadores de morosidad y gasto no se puede reaccionar a tiempo en contexto inflacionario. |
| D5 × F6 × O3 | Reorientación | Un sistema en la nube elimina la dependencia de la persona y de la máquina que concentran la liquidación. |
| D7 × A5 | Supervivencia | Registrar trabajos y costos por proveedor para sostener la red ante la rotación. |

## 1.5 Análisis de los principales procesos

Se relevaron los cinco procesos que concentran la operación. Los diagramas describen la **situación
actual**; los cuellos de botella alimentan el árbol de problemas del punto 2.

### 1.5.1 Liquidación mensual de expensas

```mermaid
flowchart TD
    S([Cierre del periodo]) --> A1[Reunir facturas en papel y transcribir cada gasto a la planilla]
    A1 --> A3{Faltan comprobantes?}
    A3 -->|Si| A4[Reclamar al proveedor o al encargado] --> A1
    A3 -->|No| A5[Liquidar sueldos del encargado y cargas sociales]
    A5 --> A6[Prorratear por coeficiente, sumar deuda anterior e intereses y generar un PDF por unidad]
    A6 --> A9{Cuadra el total con la suma de unidades?}
    A9 -->|No| A10[Revisar la planilla manualmente] --> A6
    A9 -->|Si| A11[Enviar por correo e imprimir para cartelera]
```

*Ilustración 2 — Proceso actual de liquidación de expensas.*

Es el proceso central: define el ingreso de la organización. Lo hace una persona del Área Contable,
una vez por mes para cada uno de los 11 consorcios, con una planilla por consorcio y comprobantes en
papel. Lleva 3 a 4 horas por consorcio, es decir **entre 33 y 44 horas mensuales**. Los errores
frecuentes son de transcripción, coeficientes desactualizados tras subdivisiones, gastos omitidos y
diferencias de redondeo. **Cuello de botella:** un gasto tardío obliga a rehacer la transcripción y
el prorrateo completos.

### 1.5.2 Gestión de reclamos y reparaciones

```mermaid
flowchart TD
    S([Un vecino detecta un problema]) --> B1[Llama o escribe; la administrativa lo anota en papel o lo recuerda]
    B1 --> B3{Es urgente?}
    B3 -->|No| B5[Queda pendiente sin plazo definido]
    B5 -.->|Se pierde o el vecino reitera| B1
    B3 -->|Si| B4[Un proveedor de la agenda ejecuta el trabajo y entrega la factura, que se archiva para la liquidacion]
    B4 --> B8{El vecino volvio a preguntar?}
    B8 -->|Si| B9[Se le informa verbalmente]
    B8 -->|No| B10[No se informa la resolucion]
```

*Ilustración 3 — Proceso actual de gestión de reclamos.*

Entran 60 a 80 reclamos mensuales en la cartera, por teléfono y mensajería; los recibe el Área
Administrativa y los ejecuta Mantenimiento. **Cuello de botella:** no hay estado, responsable ni
plazo, y un reclamo no urgente puede quedar semanas sin atender sin que nadie lo advierta. El vecino
reitera por varios canales, se duplica el trabajo y se erosiona la confianza.

### 1.5.3 Rendición de gastos a los copropietarios

```mermaid
flowchart TD
    S([Un propietario cuestiona un importe y pide ver el comprobante]) --> C2[Se busca en el archivo fisico]
    C2 --> C3{Aparece?}
    C3 -->|No| C4[Se pide copia al proveedor] --> C5
    C3 -->|Si| C5[Se fotocopia o fotografia y se entrega en la oficina o por mensajeria]
```

*Ilustración 4 — Proceso actual de rendición de gastos.*

Es reactivo: solo ocurre si un propietario pregunta, y tarda de 15 minutos a 2 días según si el
comprobante aparece, porque el archivo físico está ordenado por mes y no por consorcio ni rubro. La
Ordenanza 9679 exige poner la documentación a disposición de los copropietarios; hoy se cumple
de forma reactiva y sin constancia.

### 1.5.4 Reserva de espacios comunes

En 6 de los 11 consorcios hay salón de usos múltiples, quincho o terraza reservables. Se reserva en
un cuaderno de portería o por mensaje al encargado. Sin agenda única hay reservas superpuestas, y las
reglas del reglamento interno (anticipación, depósito, cupo) se aplican de memoria y de forma
desigual; los conflictos entre vecinos terminan en la administración.

### 1.5.5 Alta de un consorcio nuevo

Ocurre 2 a 3 veces por año y lleva 2 a 3 semanas hasta la primera liquidación: se copia y adapta la
planilla de otro consorcio, se cargan unidades y coeficientes desde el reglamento de copropiedad, se
relevan propietarios e inquilinos y se abre la cuenta bancaria. **Cuello de botella:** la carga
manual de coeficientes desde el reglamento en papel; un error ahí se arrastra a todas las
liquidaciones futuras.

## 1.6 Síntesis del relevamiento

1. **La capacidad está topeada por el trabajo manual.** Entre 33 y 44 horas mensuales solo para
   liquidar, sobre una planta de 5 personas, explican por qué no se cumple OS-4 (crecer sin sumar
   personal).
2. **La organización no produce el dato que necesita para decidir.** OS-6 y OS-7 no tienen
   indicador, y la morosidad de OS-2 se conoce tarde.
3. **La brecha digital frente a la competencia es concreta:** ya se pierden licitaciones por no
   ofrecer acceso digital a las expensas.

Estas conclusiones se formalizan en el árbol de problemas del punto 2, siguiendo el método de
diagnóstico organizacional de Kendall y Kendall (2011).
