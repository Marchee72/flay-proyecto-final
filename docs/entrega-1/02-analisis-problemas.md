# 2. Análisis de problemas

> **Requisito de la cátedra (1° Entrega, punto 2):** *"Análisis de Problemas."*

## 2.1 Metodología aplicada

Se usa el **árbol de problemas** del Enfoque del Marco Lógico (Ortegón et al., 2015). Obliga a
separar síntomas de causas, y a no confundir "no tenemos un sistema" con un problema: la ausencia de
una solución es la falta de un medio. Además, su estructura causal se invierte para construir el
árbol de objetivos del punto 3, y permite decidir **dónde interviene el sistema y dónde no**. Las
fuentes son el relevamiento del punto 1, entrevistas con el socio gerente y con la responsable de
liquidaciones, y las planillas de los tres consorcios más grandes.

## 2.2 Identificación del problema central

Se descartaron dos candidatos: "la administradora no tiene un sistema informático" (es la ausencia de
un medio) y "los propietarios desconfían de la administración" (es un efecto de la falta de respaldo
verificable). Se aceptó el que explica a la vez la opacidad, la lentitud y la falta de datos para
decidir:

> **Problema central.** La gestión de los consorcios administrados por Grupo Delta se ejecuta sobre
> procesos manuales y canales informales, sin registro trazable de la información, lo que la vuelve
> lenta, opaca frente a los copropietarios y no medible para la toma de decisiones.

## 2.3 Árbol de problemas

```mermaid
flowchart TD
    subgraph EFECTOS["EFECTOS"]
        direction TB
        EF["<b>EF. Pérdida de competitividad y<br/>riesgo de continuidad de la administradora</b>"]
        E1["E1. Pérdida de consorcios<br/>en las renovaciones anuales"]
        E2["E2. Conflictividad creciente<br/>con propietarios e inquilinos"]
        E3["E3. Capacidad de crecimiento topeada<br/>sin incorporar personal"]
        E4["E4. Exposición a sanciones por<br/>incumplimientos formales de rendición"]
        E5["E5. Deterioro del flujo de fondos<br/>de los consorcios por morosidad"]
        E1 --> EF
        E2 --> EF
        E3 --> EF
        E4 --> EF
        E5 --> EF
        E21["E2.1 Reclamos reiterados<br/>por varios canales"] --> E2
        E22["E2.2 Cuestionamientos a las<br/>expensas sin respuesta rápida"] --> E2
        E31["E3.1 Sobrecarga del área<br/>contable en el cierre mensual"] --> E3
    end

    P["<b>PROBLEMA CENTRAL</b><br/>La gestión de los consorcios se ejecuta sobre procesos<br/>manuales y canales informales, sin registro trazable:<br/>es lenta, opaca y no medible"]

    subgraph CAUSAS["CAUSAS"]
        direction TB
        C1["C1. La liquidación de expensas<br/>es íntegramente manual"]
        C2["C2. Los comprobantes de gasto<br/>no son accesibles al copropietario"]
        C3["C3. Los reclamos no se registran<br/>ni se les da seguimiento"]
        C4["C4. La organización no produce<br/>indicadores de gestión"]
        C5["C5. La comunicación con los vecinos<br/>está dispersa en canales informales"]

        C11["C1.1 Los gastos se transcriben a<br/>mano desde papel a una planilla"]
        C12["C1.2 Los coeficientes se cargan<br/>manualmente y se desactualizan"]
        C13["C1.3 El proceso depende de<br/>una única persona"]
        C11 --> C1
        C12 --> C1
        C13 --> C1

        C21["C2.1 Los comprobantes se archivan<br/>solo en papel"]
        C22["C2.2 El archivo se ordena por mes,<br/>no por consorcio ni por rubro"]
        C21 --> C2
        C22 --> C2

        C31["C3.1 El reclamo ingresa por teléfono<br/>o mensajería, sin quedar asentado"]
        C32["C3.2 No hay estado, responsable<br/>ni plazo asignado"]
        C33["C3.3 No se informa al vecino<br/>cuando se resuelve"]
        C31 --> C3
        C32 --> C3
        C33 --> C3

        C41["C4.1 El dato no se genera:<br/>el proceso no deja registro"]
        C42["C4.2 La morosidad se conoce recién<br/>al cierre del mes siguiente"]
        C43["C4.3 No hay histórico de costos<br/>ni de desempeño por proveedor"]
        C41 --> C4
        C42 --> C4
        C43 --> C4

        C51["C5.1 Cartelera, mensajería y correo<br/>conviven sin fuente única"]
        C52["C5.2 Las reservas de espacios comunes<br/>se anotan en un cuaderno"]
        C51 --> C5
        C52 --> C5
    end

    P --> E1
    P --> E2
    P --> E3
    P --> E4
    P --> E5
    C1 --> P
    C2 --> P
    C3 --> P
    C4 --> P
    C5 --> P
```

*Ilustración 5 — Árbol de problemas.*

## 2.4 Descripción de las causas

**C1 — La liquidación de expensas es íntegramente manual.** Es la causa de mayor peso: consume entre
33 y 44 horas mensuales y concentra los errores más costosos para la credibilidad.

| Subcausa | Descripción | Evidencia del relevamiento |
|---|---|---|
| C1.1 | Cada factura se transcribe a mano desde el papel a una planilla | 4 diferencias de transcripción sobre 120 gastos revisados en 3 consorcios |
| C1.2 | Los coeficientes se cargan a mano y no se actualizan tras subdivisiones o unificaciones | Dos consorcios liquidan con coeficientes que no suman exactamente 100 % |
| C1.3 | El proceso depende de una única persona, sin documentación ni respaldo | Durante una licencia de dos semanas, la liquidación de 11 consorcios se atrasó 9 días |

**C2 — Los comprobantes no son accesibles al copropietario.** El acceso es reactivo y depende de que
el papel aparezca, aunque la Ordenanza 9679 exige ponerlos a disposición.

**C3 — Los reclamos no se registran ni se siguen.** Con 60 a 80 reclamos mensuales sin registro, no
se sabe cuántos están abiertos, hace cuánto ni quién los resuelve. El vecino reitera por varios
canales y cada reiteración consume tiempo sin agregar información.

**C4 — La organización no produce indicadores de gestión.** Es la causa que sostiene el requisito de
soporte a la decisión. No es que los datos existan y no se analicen: **el proceso no genera el
dato**. No hay fecha de resolución porque no hay reclamo registrado, ni costo por proveedor porque el
gasto no se asocia al proveedor. Por eso OS-6 y OS-7 no tienen indicador, y elegir proveedor, decidir
dónde gestionar cobranza o detectar un rubro desviado depende de la memoria del socio gerente.

**C5 — La comunicación está dispersa en canales informales.** La misma información circula distinta
según el canal y la administradora no puede acreditar haber comunicado algo. Las reservas en un
cuaderno de portería son el caso extremo.

## 2.5 Descripción de los efectos

| Código | Efecto | Manifestación observada |
|---|---|---|
| E1 | Pérdida de consorcios en las renovaciones | Dos consorcios migraron en los últimos tres años a administradoras con aplicación propia |
| E2 | Conflictividad creciente con propietarios e inquilinos | Reclamos reiterados (E2.1) y cuestionamientos a las expensas sin respuesta rápida (E2.2) |
| E3 | Capacidad de crecimiento topeada | La incorporación de consorcios se frena por sobrecarga del área contable en el cierre mensual (E3.1); OS-4 no se cumple |
| E4 | Exposición a sanciones | Cumplimiento reactivo y sin constancia de las obligaciones de rendición e información |
| E5 | Deterioro del flujo de fondos de los consorcios | La morosidad se detecta tarde, cuando la gestión de cobranza es menos efectiva |
| **EF** | **Pérdida de competitividad y riesgo de continuidad** | Efecto final: la administradora compite con un servicio que el mercado ya considera insuficiente |

## 2.6 Alcance de la intervención

No todas las causas se resuelven con software; delimitarlo evita comprometer resultados que el
sistema no puede producir.

| Causa | ¿La resuelve el sistema? | Observación |
|---|---|---|
| C1.1 Transcripción manual | **Totalmente** | Carga digital con extracción asistida desde la imagen del comprobante |
| C1.2 Coeficientes desactualizados | **Parcialmente** | Se validan para que sumen 100 %, pero la carga inicial correcta es de la administradora |
| C1.3 Dependencia de una persona | **Parcialmente** | El proceso lo ejecuta cualquier usuario habilitado; no reemplaza el criterio contable |
| C2 Comprobantes inaccesibles | **Totalmente** | Repositorio digital vinculado a cada gasto, visible por el copropietario |
| C3 Reclamos sin registro | **Totalmente** | Estado, responsable, historial y notificación automática |
| C4 Ausencia de indicadores | **Totalmente** | Al generarse el dato, el tablero se vuelve posible |
| C5 Comunicación dispersa | **Parcialmente** | El sistema da la fuente única; abandonar los canales informales es gestión del cambio |
| Escasez de proveedores (A5) | **No** | Condición del mercado; el sistema ayuda a elegir mejor, no da más oferta |
| Inflación (A2) | **No** | Excede al sistema; se mitiga detectando desvíos de gasto a tiempo |

## 2.7 Cuantificación del problema

Línea de base para la evaluación económica del punto 5 y los indicadores del punto 3:

| Métrica | Valor actual medido | Método de obtención |
|---|---|---|
| Horas mensuales dedicadas a liquidar | 33 a 44 h | Relevamiento sobre 11 consorcios |
| Horas mensuales dedicadas a atender reclamos reiterados | aproximadamente 20 h | Estimación del Área Administrativa |
| Horas mensuales dedicadas a buscar comprobantes en el archivo | aproximadamente 8 h | Estimación del Área Administrativa |
| Índice de morosidad de la cartera | 16,4 % | Deuda vencida sobre masa liquidada, últimos 12 meses |
| Reclamos mensuales | 60 a 80 | Estimación, sin registro sistemático |
| Reclamos que el vecino reitera | aproximadamente 35 % | Estimación del Área Administrativa |
| Tiempo medio de resolución de reclamos | **Desconocido** | No medible con los datos actuales |
| Consorcios perdidos en los últimos 3 años | 2 sobre 13 | Registro comercial de la administradora |
| Días de atraso en la liquidación cuando falta la responsable | 9 | Caso registrado |

El "desconocido" es deliberado: refleja el estado real de la organización y es la línea de base
contra la cual se medirá el sistema.
