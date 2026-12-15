# 8. Definición de la metodología de desarrollo — Justificación

> **Requisito de la cátedra (3° Entrega, punto 8):** *"Definición de la metodología de desarrollo a
> utilizar – Justificación. Si la metodología seleccionada es estructurada, definir el tipo de
> prototipación."*

## 8.1 Criterios de selección

La metodología se elige contra las condiciones reales del proyecto:

| Condición | Implicancia metodológica |
|---|---|
| Equipo de **2 personas** con los cinco roles (§ 4.2) | Toda ceremonia que exija roles diferenciados es sobrecarga |
| **24 horas semanales** conjuntas (§ 4.5.1) | El tiempo de proceso se descuenta de la construcción |
| **Fechas fijas** de la cátedra | El alcance es la única variable ajustable |
| Núcleo **estable**, regulado por ley; periferia **incierta** (funciones asistidas, § 5.2.2) | El núcleo no requiere descubrimiento; la periferia, exploración temprana |
| **Cliente disponible pero no dedicado** | Es irreal exigir su presencia diaria |
| **Validación en paralelo** de la liquidación (§ 5.1.2) y **pago contra entregables** (§ 6.4.1) | Cada iteración debe producir algo funcional y demostrable |

## 8.2 Alternativas metodológicas evaluadas

| Metodología | Ajuste al proyecto | Decisión |
|---|---|---|
| **Cascada** | Viable por la estabilidad del núcleo, pero valida todo al final: incompatible con el pago contra entregables y con explorar las funciones asistidas | Descartada |
| **Scrum canónico** (Schwaber y Sutherland, 2020) | Con dos personas sus tres roles se superponen y sus cinco eventos consumen una porción desproporcionada de las 24 horas | Descartada en su forma completa |
| **Programación extrema** (Beck, 2004) | Sus prácticas técnicas encajan, pero la programación en pares consumiría media capacidad | Adoptada parcialmente |
| **Proceso unificado ágil** (Larman, 2004) | Iterativo y dirigido por casos de uso, con documentación más pesada de lo sostenible | Adoptada parcialmente |
| **Incremental con prácticas ágiles seleccionadas** | Une la estructura de fases de la entrega académica con validar y corregir cada incremento | **Adoptada** |

## 8.3 Metodología adoptada

> **Modelo iterativo e incremental, con tres iteraciones de construcción y un conjunto acotado de
> prácticas ágiles elegidas por su relación beneficio-costo para un equipo de dos personas.**

No se declara "Scrum" porque no se cumplirían sus reglas: lo que se adopta se enumera.

### 8.3.1 Estructura de iteraciones

Cada iteración produce un incremento **desplegado y demostrable**.

| Iteración | Alcance funcional | Requerimientos | Duración |
|---|---|---|---|
| **Iteración 1 — Núcleo** | Usuarios, roles y habilitaciones; consorcios, unidades y coeficientes; gastos, rubros, proveedores y comprobantes | RF-01 a RF-05, RF-10, RF-17, RF-26 | 6 semanas |
| **Iteración 2 — Liquidación** | Períodos, liquidación de expensas, emisión de documentos por unidad, pagos, imputación y morosidad | RF-07, RF-08, RF-09 | 6 semanas |
| **Iteración 3 — Servicios y análisis** | Reclamos, reservas, novedades, documentación, notificaciones, indicadores de gestión y funciones asistidas | RF-11 a RF-16, RF-18 a RF-25, RF-06, RF-12, RF-20 | 8 semanas |

El orden responde a la dependencia de datos (no se liquida sin unidades ni gastos), al riesgo (la
liquidación, lo más riesgoso, va apenas se puede, con margen para corregir) y al pago contra
entregables. Las funciones asistidas van al final a propósito: son lo más incierto y lo único cuya
ausencia no impide operar, así que, si el plazo se comprime, se reducen primero, por decisión
tomada de antemano.

### 8.3.2 Ciclo interno de cada iteración

```mermaid
flowchart LR
    A["Planificacion<br/>de la iteracion<br/><i>2 h</i>"] --> B["Construccion<br/>en ciclos semanales"]
    B --> C["Pruebas de la<br/>iteracion<br/><i>3 a 5 dias</i>"]
    C --> D["Demostracion<br/>al cliente<br/><i>1 h</i>"]
    D --> E["Retrospectiva<br/><i>30 min</i>"]
    E --> A
    C -->|Defectos| B
    D -->|Observaciones| A
```

*Ilustración 9 — Ciclo interno de cada iteración.*

### 8.3.3 Prácticas adoptadas y prácticas descartadas

**Se adoptan:** iteraciones de duración fija con incremento desplegable; planificación de 2 horas al
inicio; un único registro de pendientes priorizado por valor y riesgo; demostración de 1 hora con el
cliente al cierre, base de la aceptación y el pago; retrospectiva de 30 minutos; integración continua
(compilación, análisis estático y pruebas en cada envío); **revisión cruzada obligatoria** de todo
cambio, la práctica de mayor retorno en un equipo de dos; refactorización continua; propiedad
colectiva del código; y definición de terminado (§ 8.3.4). El **desarrollo guiado por pruebas** es
obligatorio en liquidación, prorrateo, intereses e imputación de pagos, y opcional en el resto.

**Se descartan:** la reunión diaria (se reemplaza por dos sincronizaciones semanales de 15 minutos);
la estimación por puntos de historia (el punto 9 ya estima en horas); y la programación en pares como
norma, que queda solo para la liquidación y el control de autorización.

### 8.3.4 Definición de terminado

Un requerimiento está terminado cuando cumple **todas** estas condiciones:

1. El código está integrado a la rama principal y revisado por el otro integrante.
2. Las pruebas automatizadas correspondientes pasan y la verificación automática del repositorio está
   en verde.
3. La autorización por rol y por consorcio está verificada, conforme a RNF-03 y RN-12.
4. La funcionalidad opera correctamente en teléfono, según RNF-01.
5. Los mensajes de error son comprensibles para el usuario final, según RNF-10.
6. Está desplegado en el entorno de demostración y es accesible.
7. Si modifica datos económicos, registra en la bitácora de auditoría, según RN-15.
8. La documentación asociada está actualizada.

La condición 3 está porque exponer datos de un consorcio a otro es el defecto de seguridad más
probable y más grave; verificarlo en cada requerimiento, y no al final, es la forma de evitarlo.

### 8.3.5 Gestión de la configuración

Repositorio único con la rama principal siempre desplegable; una rama por requerimiento integrada por
solicitud con revisión obligatoria; mensajes que citan el requerimiento (`RF-07`); versionado
semántico con etiqueta por iteración; entornos local, de demostración (automático desde la rama
principal) y de producción (manual desde una etiqueta); y migraciones versionadas, sin cambios
manuales sobre la base.

## 8.4 Estrategia de prototipación

La metodología es iterativa, pero se define igual el tipo de prototipación, porque el prototipo es un
entregable y conviven tres tipos con propósitos distintos.

### 8.4.1 Prototipo de interfaz — desechable, de baja y media fidelidad

Valida navegación y disposición con el cliente **antes** de construir: bocetos primero y maquetas
navegables sin lógica después, en la etapa de diseño. Cubre el panel del administrador, la carga de
gasto, la liquidación, el estado de cuenta, los reclamos y el panel de indicadores, y se valida en dos
sesiones (responsable de liquidaciones y socio gerente). **Se descarta**: una maqueta arrastra
decisiones tomadas para comunicar, no para funcionar.

### 8.4.2 Prototipo del sistema — evolutivo

Código de producción desde la iteración 1, desplegado por incrementos y aceptado al cierre de cada
iteración. **Evoluciona hasta ser el sistema**: es el prototipo del punto 13.

### 8.4.3 Pruebas de concepto exploratorias — desechables

Para las brechas de § 5.2.2, **antes** de comprometer la funcionalidad:

| Prueba de concepto | Qué se verifica | Criterio de aceptación | Momento |
|---|---|---|---|
| Extracción de datos de comprobantes | Precisión sobre 30 comprobantes reales de Grupo Delta, de proveedores y formatos variados | Al menos el 80 % de los campos correctos sin corrección humana | Antes de la iteración 3 |
| Búsqueda semántica sobre reglamentos | Pertinencia de los fragmentos recuperados sobre un reglamento de copropiedad real, con 20 preguntas frecuentes | Al menos el 85 % de las preguntas con el fragmento correcto entre los tres primeros resultados | Antes de la iteración 3 |

Si una no alcanza su criterio, el requerimiento se reduce o posterga con evidencia y de antemano
(punto 11).

## 8.5 Justificación de la elección

1. **Es la única compatible con el pago contra entregables** de § 6.4.1, que exige un sistema
   operativo por partes.
2. **Ubica el riesgo alto temprano y el incierto tarde:** la liquidación en la iteración 2, con dos
   iteraciones de margen; las funciones asistidas en la 3, donde reducirlas no compromete el sistema.
3. **Descarta lo que no se puede sostener:** adoptar pocas prácticas y cumplirlas es más útil que
   enunciar muchas y cumplir la mitad.
4. **Respeta el plazo fijo variando el alcance:** si la capacidad no alcanza, lo que se recorta está
   decidido y es lo de menor valor.
5. **Se ajusta a la disponibilidad del cliente:** una hora cada seis a ocho semanas es sostenible.

## 8.6 Riesgos de la metodología

| Riesgo | Mitigación | Se trata en |
|---|---|---|
| Con iteraciones largas, un error de comprensión se detecta tarde | Demostraciones parciales informales a mitad de iteración, sin formalidad de aceptación | Punto 11 |
| La revisión cruzada se vuelve un trámite cuando ambos integrantes están apurados | Lista de verificación de revisión con los ocho puntos de la definición de terminado | Punto 15 |
| La deuda técnica se acumula por priorizar funcionalidad | Se reserva el 10 % de la capacidad de cada iteración para refactorización | Punto 10 |
| El cliente no dispone del tiempo comprometido para las demostraciones | Las fechas se acuerdan al inicio del proyecto y se confirman con dos semanas de anticipación | Punto 11 |
