# 10. Diagrama de Gantt

> **Requisito de la cátedra (3° Entrega, punto 10):** *"Elaboración del Diagrama de Gantt según los
> resultados del punto anterior."*

## 10.1 Base de la planificación

Este cronograma reemplaza al preliminar del punto 4.5 y se construye sobre los resultados del
dimensionamiento del punto 9, tal como exige la consigna. Refleja el **plan vigente**, que resulta
de recalibrar la razón de productividad al cierre de la iteración 1 (punto 9.14).

| Parámetro | Valor | Origen |
|---|---:|---|
| Esfuerzo vigente | 771 h | Punto 9.14 |
| Capacidad semanal del equipo | 24 h | 2 personas × 12 h |
| Semanas disponibles | 41 | 09/03/2026 a 18/12/2026 |
| Capacidad total | 984 h | 41 × 24 |
| Reserva de contingencia | 213 h, 21,6 % | Punto 9.14 |
| Reserva para refactorización | 10 % de cada iteración | Punto 8.6 |

### Diferencias respecto del cronograma preliminar y del plan inicial

| Aspecto | Preliminar (punto 4.5) | Plan inicial (punto 9.11) | Vigente (punto 9.14) | Motivo del cambio |
|---|---:|---:|---:|---|
| Esfuerzo total | 655 h | 770 h | 771 h | El dimensionamiento formal corrigió una subestimación del 17,6 %; la recalibración absorbió la ampliación de alcance |
| Alcance | 526 PF | 433 PF | 751 PF | El plan inicial difirió 93 PF; al recalibrar se reincorporaron 43 y se sumaron RF-27 a RF-33 |
| Razón de productividad | — | 1,6 h/PF | 1,6 y 0,7 h/PF | La iteración 1 midió 0,13 h/PF de reloj; se adoptó 0,7 para las iteraciones 2 y 3 |
| Duración de la iteración 1 | 6,2 semanas | 9,2 semanas | 9,2 semanas | 221 h medidas contra 110 h estimadas por analogía |
| Duración de la iteración 2 | 4,4 semanas | 8,1 semanas | 4,3 semanas | Suma los vencimientos escalonados, a la razón recalibrada |
| Duración de la iteración 3 | 8,0 semanas | 10,1 semanas | 13,9 semanas | Suma asambleas, pago en línea, asistente conversacional y lo reincorporado |
| Contingencia explícita | No prevista | 214 h | 213 h | Se mantiene cerca del 21,7 % del plan inicial |

Las duraciones de esta tabla son las del punto 9.12, que incluyen la parte de análisis y diseño de
cada iteración.

## 10.2 Estructura de descomposición del trabajo

| Código | Paquete de trabajo | Horas | Requerimientos |
|---|---|---:|---|
| **1** | **Análisis preliminar** | **108** | |
| 1.1 | Relevamiento de la organización y de los procesos | 34 | Punto 1 |
| 1.2 | Análisis de problemas y de objetivos | 26 | Puntos 2 y 3 |
| 1.3 | Definición de requerimientos y de alternativas | 30 | Punto 4 |
| 1.4 | Estudio de factibilidad y definición de precio | 18 | Puntos 5 y 6 |
| **2** | **Análisis y diseño** | **123** | |
| 2.1 | Modelo de datos y diccionario | 32 | Punto 7 |
| 2.2 | Dimensionamiento y planificación | 16 | Puntos 9 y 10 |
| 2.3 | Análisis de riesgos | 10 | Punto 11 |
| 2.4 | Diseño de la arquitectura | 24 | Punto 12 |
| 2.5 | Prototipo de interfaz desechable y validación con el cliente | 26 | Punto 8.4.1 |
| 2.6 | Diseño del módulo de indicadores | 15 | Punto 12 |
| **3** | **Iteración 1 — Núcleo** | **143** | |
| 3.1 | Cimientos: proyecto, esquema, migraciones e integración continua | 22 | — |
| 3.2 | Autenticación, roles y habilitaciones por consorcio | 28 | RF-03, RNF-03, RNF-04 |
| 3.3 | Consorcios, unidades y coeficientes | 27 | RF-01, RF-02 |
| 3.4 | Personas y ocupaciones | 17 | RF-03 |
| 3.5 | Rubros, proveedores y gastos | 26 | RF-04, RF-17 |
| 3.6 | Comprobantes y almacenamiento de archivos | 16 | RF-05, RF-10 |
| 3.7 | Bitácora de auditoría | 7 | RF-26, RN-15 |
| **4** | **Iteración 2 — Liquidación** | **68** | |
| 4.1 | Períodos, control de estado y anulación de la última liquidación | 6 | RN-03, RN-06 |
| 4.2 | Motor de liquidación: prorrateo, ordinarias y extraordinarias, cuadratura | 17 | RF-07, RN-01 a RN-07 |
| 4.3 | Generación de documentos por unidad | 10 | RF-08 |
| 4.4 | Pagos e imputación | 11 | RF-09, RN-08 |
| 4.5 | Estado de cuenta y cálculo de intereses | 7 | RF-09 |
| 4.6 | Validación en paralelo contra la planilla del cliente | 4 | Punto 5.1.2 |
| 4.7 | Vencimientos escalonados y recargos | 13 | RF-08, RN-25, RN-26 |
| **5** | **Iteración 3 — Servicios y análisis** | **217** | |
| 5.1 | Pruebas de concepto de las funciones asistidas | 6 | Punto 8.4.3 |
| 5.2 | Reclamos con estados, historial y responsables | 12 | RF-11, RF-13 |
| 5.3 | Espacios comunes y reservas | 9 | RF-15, RF-16 |
| 5.4 | Novedades, documentación y notificaciones | 10 | RF-14, RF-18, RF-19 |
| 5.5 | Panel de indicadores de gestión | 15 | RF-21 a RF-25 |
| 5.6 | Extracción asistida de comprobantes | 7 | RF-06 |
| 5.7 | Triage asistido de reclamos | 4 | RF-12 |
| 5.8 | Consulta documental en lenguaje natural | 6 | RF-20 |
| 5.9 | Asambleas: convocatoria, conducción y votación | 43 | RF-29, RF-31, RN-16 a RN-19 |
| 5.10 | Poderes, actas y oposiciones | 34 | RF-30, RF-32, RF-33, RN-20, RN-21 |
| 5.11 | Pago en línea mediante pasarela externa | 17 | RF-28, RF-09 |
| 5.12 | Asistente conversacional | 15 | RF-27 |
| 5.13 | Sugerencias de configuración desde los documentos | 11 | RF-15, RF-19 |
| 5.14 | Importación del padrón y de ocupantes, archivado y bajas | 19 | RF-02, RF-03, RN-22 |
| 5.15 | Exportación, notificaciones y precisión de la asistencia | 9 | Punto 9.14 |
| **6** | **Cierre** | **112** | |
| 6.1 | Pruebas integrales y corrección de defectos | 42 | Punto 15 |
| 6.2 | Auditoría de seguridad externa y remediación | 22 | Punto 18 |
| 6.3 | Manuales de usuario | 18 | Punto 16 |
| 6.4 | Capacitación y puesta en marcha | 14 | Punto 17 |
| 6.5 | Poster y puesta en sociedad | 16 | Cátedra |
| | **Total** | **771** | |

Las horas de las iteraciones son las de construcción y pruebas. El punto 9.12 imputa a cada
iteración también su parte del análisis y del diseño; aquí esa parte se agrupa en los paquetes 1 y
2, para no contarla dos veces. Las iteraciones 2 y 3 están a la razón recalibrada del punto 9.14.

## 10.3 Diagrama de Gantt definitivo

```mermaid
gantt
    title Cronograma vigente - Flay - Proyecto Final 2026
    dateFormat YYYY-MM-DD
    axisFormat %d/%m
    todayMarker off

    section Hitos
    Abstracts                        :milestone, m0, 2026-04-13, 0d
    1ra entrega                      :milestone, m1, 2026-05-11, 0d
    2da entrega                      :milestone, m2, 2026-06-29, 0d
    Puesta en sociedad               :milestone, m3, 2026-10-19, 0d
    3ra entrega                      :milestone, m4, 2026-10-26, 0d
    Limite de prototipo              :milestone, m5, 2026-12-18, 0d

    section 1 Analisis preliminar
    1.1 Relevamiento organizacion    :done, a11, 2026-03-09, 14d
    1.2 Problemas y objetivos        :done, a12, after a11, 11d
    1.3 Requerimientos y alternativas :done, a13, after a12, 13d
    1.4 Factibilidad y precio        :a14, 2026-05-12, 26d

    section 2 Analisis y diseno
    2.1 Modelo de datos              :b21, 2026-06-08, 16d
    2.2 Dimensionamiento y plan      :b22, after b21, 8d
    2.3 Analisis de riesgos          :b23, after b22, 5d
    2.4 Diseno de arquitectura       :b24, 2026-06-24, 12d
    2.5 Prototipo de interfaz        :b25, after b24, 13d
    2.6 Diseno de indicadores        :b26, after b25, 8d

    section 3 Iteracion 1 Nucleo
    3.1 Cimientos del proyecto       :c31, 2026-07-13, 6d
    3.2 Autenticacion y roles        :c32, after c31, 8d
    3.3 Consorcios y unidades        :c33, after c32, 8d
    3.4 Personas y ocupaciones       :c34, after c33, 5d
    3.5 Rubros proveedores y gastos  :c35, after c34, 8d
    3.6 Comprobantes y archivos      :c36, after c35, 5d
    3.7 Bitacora de auditoria        :c37, after c36, 2d
    Demostracion iteracion 1         :milestone, c3f, after c37, 0d
    Recalibracion de la razon        :milestone, c3r, after c37, 0d

    section 4 Iteracion 2 Liquidacion
    4.1 Periodos y estados           :d41, after c37, 2d
    4.2 Motor de liquidacion         :crit, d42, after d41, 5d
    4.3 Documentos por unidad        :d43, after d42, 3d
    4.4 Pagos e imputacion           :d44, after d43, 3d
    4.5 Estado de cuenta e intereses :d45, after d44, 2d
    4.7 Vencimientos y recargos      :d47, after d45, 4d
    4.6 Validacion en paralelo       :crit, d46, after d47, 1d
    Demostracion iteracion 2         :milestone, d4f, after d46, 0d

    section 5 Iteracion 3 Servicios
    5.1 Pruebas de concepto IA       :e51, after c37, 2d
    5.2 Reclamos                     :e52, after d46, 4d
    5.3 Espacios y reservas          :e53, after e52, 3d
    5.4 Comunicacion y documentos    :e54, after e53, 3d
    5.5 Panel de indicadores         :crit, e55, after e54, 4d
    5.6 Extraccion de comprobantes   :e56, after e55, 2d
    5.7 Triage de reclamos           :e57, after e56, 1d
    5.8 Consulta documental          :e58, after e57, 2d
    5.9 Asambleas y votacion         :crit, e59, after e58, 13d
    5.10 Poderes actas y oposiciones :e510, after e59, 10d
    5.11 Pago en linea               :e511, after e510, 5d
    5.12 Asistente conversacional    :e512, after e511, 4d
    5.13 Sugerencias de configuracion :e513, after e512, 3d
    5.14 Importacion y archivado     :e514, after e513, 6d
    5.15 Exportacion y notificaciones :e515, after e514, 3d
    Demostracion iteracion 3         :milestone, e5f, after e515, 0d

    section 6 Cierre
    6.5 Poster y puesta en sociedad  :f65, 2026-09-28, 18d
    Redaccion de la 3ra entrega      :f66, 2026-10-05, 19d
    6.1 Pruebas integrales           :f61, after e515, 12d
    6.2 Auditoria de seguridad       :f62, after f61, 6d
    6.3 Manuales de usuario          :f63, after f62, 5d
    6.4 Capacitacion y puesta en marcha :f64, after f63, 4d
    Reserva de contingencia          :f67, after f64, 6d
```

*Ilustración 9 — Diagrama de Gantt definitivo, plan vigente.*

## 10.4 Camino crítico

```mermaid
flowchart LR
    A["2.1 Modelo<br/>de datos"] --> B["2.4 Diseno de<br/>arquitectura"]
    B --> C["3.1 Cimientos"]
    C --> D["3.2 Autenticacion<br/>y roles"]
    D --> E["3.3 Consorcios<br/>y unidades"]
    E --> F["3.5 Gastos"]
    F --> G["4.2 Motor de<br/>liquidacion"]
    G --> H["4.3 Documentos<br/>por unidad"]
    H --> I["4.4 Pagos e<br/>imputacion"]
    I --> J["4.6 Validacion<br/>en paralelo"]
    J --> K["5.5 Panel de<br/>indicadores"]
    K --> P["5.9 Asambleas<br/>y votacion"]
    P --> L["6.1 Pruebas<br/>integrales"]
    L --> M["6.2 Auditoria<br/>de seguridad"]
    M --> N["Prototipo<br/>18/12/2026"]

    style G fill:#ffd9d9
    style J fill:#ffd9d9
    style P fill:#ffd9d9
```

| Actividad crítica | Horas | Por qué es crítica |
|---|---:|---|
| 4.2 Motor de liquidación | 17 | Concentra toda la lógica de negocio regulada. Un error aquí invalida el sistema y no se detecta con pruebas superficiales |
| 4.6 Validación en paralelo | 4 | Es condición de aceptación del entregable 3 y de su cobro. Depende de la disponibilidad del cliente, que no controlamos |
| 5.5 Panel de indicadores | 15 | Satisface el requisito obligatorio de la cátedra sobre toma de decisiones. No es negociable |
| 5.9 Asambleas y votación | 43 | Es el paquete más grande del plan vigente y aplica reglas legales (CCyC arts. 2059 y 2060) que no admiten aproximaciones |
| 6.2 Auditoría de seguridad externa | 22 | Depende de un tercero y su remediación no puede estimarse hasta conocer los hallazgos |

**Duración del camino crítico:** de 9/03/2026 a 12/12/2026, 39,7 de las 41 semanas disponibles. En
el calendario quedan 6 días de reserva al final, ubicados después de la última actividad y no
distribuidos entre las actividades, para que no se consuman silenciosamente. El resto de la reserva
de 213 horas es capacidad que el plan no compromete en los meses de análisis (abril y mayo), que
avanzan al ritmo de las entregas académicas.

El margen de calendario es menor que el del plan inicial, que dejaba 9 semanas al final. Es el costo
de haber ampliado el alcance al recalibrar, y por eso la política del punto 10.8 fija de antemano
qué se recorta si la reserva se consume.

## 10.5 Asignación de recursos

| Paquete | Integrante 1 | Integrante 2 | Modalidad |
|---|---|---|---|
| 1 Análisis preliminar | 50 % | 50 % | Trabajo conjunto |
| 2.1 Modelo de datos | 70 % | 30 % | Integrante 1 conduce |
| 2.4 Arquitectura | 70 % | 30 % | Integrante 1 conduce |
| 2.5 Prototipo de interfaz | 20 % | 80 % | Integrante 2 conduce |
| 3.1 Cimientos | 60 % | 40 % | Integrante 1 conduce |
| 3.2 Autenticación y roles | 50 % | 50 % | **Programación en pares**: superficie de seguridad |
| 3.3 a 3.7 | 50 % | 50 % | Trabajo paralelo con revisión cruzada |
| 4.2 Motor de liquidación | 50 % | 50 % | **Programación en pares**: núcleo del negocio |
| 4.3 a 4.5, 4.7 | 40 % | 60 % | Integrante 2 conduce |
| 5.2 a 5.4 | 30 % | 70 % | Integrante 2 conduce |
| 5.5 Indicadores | 80 % | 20 % | Integrante 1 conduce |
| 5.1, 5.6 a 5.8, 5.12, 5.13 Funciones asistidas | 80 % | 20 % | Integrante 1 conduce |
| 5.9, 5.10 Asambleas | 50 % | 50 % | Trabajo paralelo con revisión cruzada |
| 5.11 Pago en línea | 60 % | 40 % | Integrante 1 conduce |
| 5.14, 5.15 | 30 % | 70 % | Integrante 2 conduce |
| 6 Cierre | 50 % | 50 % | Trabajo conjunto |

Los dos paquetes marcados como programación en pares son los únicos donde se acepta consumir el doble
de capacidad, conforme al criterio del punto 8.3.3: la autorización por consorcio y el cálculo de
liquidación son los lugares donde un error tiene el costo más alto y la detección más tardía.

## 10.6 Curva de esfuerzo

| Mes | Paquetes activos | Horas planificadas | Acumulado |
|---|---|---:|---:|
| Marzo 2026 | 1.1, 1.2 | 55 | 55 |
| Abril 2026 | 1.2, 1.3 | 35 | 90 |
| Mayo 2026 | 1.4 | 14 | 104 |
| Junio 2026 | 1.4, 2.1 a 2.4 | 64 | 168 |
| Julio 2026 | 2.2 a 2.6, 3.1 a 3.3 | 130 | 298 |
| Agosto 2026 | 3.3 a 3.7, 4.1, 4.2, 5.1 | 109 | 407 |
| Septiembre 2026 | 4.2 a 4.7, 5.2 a 5.8, 6.5 | 104 | 511 |
| Octubre 2026 | 5.8 a 5.12, 6.5 | 118 | 629 |
| Noviembre 2026 | 5.12 a 5.15, 6.1, 6.2 | 103 | 732 |
| Diciembre 2026 | 6.2 a 6.4 | 39 | 771 |

El pico se ubica en julio, cuando el prototipo de interfaz y el diseño de indicadores se superponen
con el inicio de la construcción. Supera la capacidad mensual promedio, de unas 104 horas, y se
absorbe con la conducción separada del punto 10.5: el prototipo lo conduce el integrante 2 y los
cimientos el integrante 1. De agosto a noviembre la carga se mantiene cerca de la capacidad, en el
período de mayor carga académica del cursado, lo que se registra como riesgo en el punto 11.

## 10.7 Hitos de control

| Hito | Fecha objetivo | Criterio de cumplimiento |
|---|---|---|
| Entrega de abstracts | 13/04/2026 | Dos abstracts presentados |
| Primera entrega | 11/05/2026 | Puntos 1 a 4 aprobados por la cátedra |
| Segunda entrega | 29/06/2026 | Puntos 5 y 6 aprobados |
| Prototipo de interfaz validado | 24/07/2026 | Aceptación del cliente sobre las seis pantallas principales |
| Demostración de la iteración 1 | 24/08/2026 | Alta de consorcio, unidades y gastos con comprobante, operativa de extremo a extremo |
| Recalibración de la razón | 24/08/2026 | Razón y alcance vigentes registrados en el punto 9.14 |
| Demostración de la iteración 2 | 13/09/2026 | Liquidación de un consorcio real coincidente con la planilla del cliente |
| Puesta en sociedad | 19 al 21/10/2026 | Poster expuesto y sistema demostrable |
| Tercera entrega | 26/10/2026 | Puntos 7 a 12 aprobados |
| Demostración de la iteración 3 | 15/11/2026 | Indicadores, funciones asistidas, asambleas y pago en línea operativos |
| Auditoría de seguridad superada | 03/12/2026 | Sin hallazgos de severidad alta pendientes |
| Entrega del prototipo | 18/12/2026 | Sistema desplegado, manuales entregados |

El hito del 13/09/2026 es el de mayor valor de control: si la liquidación de un consorcio real no
coincide con la planilla del cliente en esa fecha, el proyecto está en problemas y quedan trece
semanas para reaccionar. Está deliberadamente ubicado antes de que empiece la iteración más grande.

## 10.8 Política de gestión de desvíos

| Desvío acumulado | Acción |
|---|---|
| Hasta 40 h, menos del 20 % de la reserva | Se absorbe con la reserva; se registra en la retrospectiva |
| De 40 a 100 h | Se suspende la reserva de refactorización del 10 % y se aumenta la dedicación semanal a 30 h |
| De 100 a 160 h | Se difieren el asistente conversacional (RF-27, 15 h), la consulta documental en lenguaje natural (RF-20, 6 h) y el triage asistido (RF-12, 4 h) |
| Más de 160 h | Se difiere además la extracción asistida de comprobantes (RF-06, 7 h) y se reduce el panel de indicadores a los cuatro indicadores vinculados a objetivos del punto 3 |

El orden de recorte está fijado de antemano, de mayor a menor prescindibilidad, y respeta la
restricción de no afectar los requisitos obligatorios de la cátedra hasta el último escalón. Decidir
esto ahora, y no bajo la presión de la fecha, es lo que evita recortar lo equivocado.

## Referencias

- Kerzner, H. (2017). *Project Management: A Systems Approach to Planning, Scheduling, and
  Controlling* (12.ª ed.). Wiley.
- Project Management Institute. (2021). *Guía de los fundamentos para la dirección de proyectos*
  (Guía del PMBOK) (7.ª ed.). PMI.
- Pressman, R. S., & Maxim, B. R. (2020). *Ingeniería del software: un enfoque práctico* (9.ª ed.).
  McGraw-Hill.
