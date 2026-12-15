# 4. Propuesta de alternativas de solución

> **Requisito de la cátedra (1° Entrega, punto 4):** *"Propuesta de alternativas de solución (2).
> Incluir abstract, entorno tecnológico, recursos humanos y tecnología necesaria. Comparación de las
> alternativas propuestas. Por cada alternativa definir funciones incluidas y excluidas. Diagrama de
> Gantt preliminar (planificación temporal del sistema y recursos)."*

## 4.1 Requerimientos que debe satisfacer cualquier alternativa

Lo que el sistema debe hacer, con independencia de la tecnología. Cada requerimiento funcional se
justifica contra un objetivo del punto 3.

### 4.1.1 Requerimientos funcionales

| Código | Requerimiento | Objetivo |
|---|---|---|
| RF-01 | Registrar y administrar los consorcios de la cartera | OBJ-1.2 |
| RF-02 | Registrar las unidades con su coeficiente, validando que sumen exactamente 100 %, una a una o con el padrón completo desde una planilla | OBJ-1.2 |
| RF-03 | Administrar usuarios y roles, vincular personas a unidades como propietario o inquilino, con carga en lote e invitación | OBJ-5, OBJ-1.3 |
| RF-04 | Registrar gastos asociados a rubro, proveedor y período | OBJ-1.1, OBJ-4.3 |
| RF-05 | Adjuntar el comprobante digitalizado a cada gasto | OBJ-2.1 |
| RF-06 | Extraer los datos del comprobante desde su imagen o PDF, con confirmación humana obligatoria | OBJ-1.1 |
| RF-07 | Liquidar las expensas prorrateando el total por coeficiente | OBJ-1 |
| RF-08 | Publicar la liquidación por unidad, descargable, con hasta tres vencimientos con recargo por consorcio | OBJ-1, OBJ-2.2 |
| RF-09 | Registrar e imputar pagos, calcular deuda e intereses por mora e informar cómo pagar fuera de la pasarela | OBJ-4.1 |
| RF-10 | Consultar gastos y comprobantes por consorcio, período y rubro | OBJ-2.2 |
| RF-11 | Registrar reclamos con estado, responsable y fecha | OBJ-3.1 |
| RF-12 | Clasificar rubro y urgencia del reclamo y sugerir un proveedor | OBJ-3.2 |
| RF-13 | Seguir el historial de un reclamo hasta su cierre | OBJ-3.1 |
| RF-14 | Notificar por correo los cambios de estado de reclamos y las liquidaciones publicadas | OBJ-3.3 |
| RF-15 | Administrar espacios comunes con sus reglas y horario, y aplicar las sugerencias leídas de los documentos | OBJ-5.2 |
| RF-16 | Reservar espacios validando reglas y evitando superposiciones | OBJ-5.2 |
| RF-17 | Registrar proveedores con histórico de trabajos y costos | OBJ-4.3 |
| RF-18 | Publicar novedades y comunicados | OBJ-5.1 |
| RF-19 | Cargar reglamentos, actas y contratos del consorcio | OBJ-5.1 |
| RF-20 | Consultar la documentación en lenguaje natural, con cita del documento y fragmento de origen | OBJ-5.3 |
| RF-21 | Panel de indicadores de gestión para el administrador | OBJ-4 |
| RF-22 | Morosidad por consorcio y por unidad, con su evolución mensual | OBJ-4.1 |
| RF-23 | Gasto por rubro con desvíos respecto del promedio histórico | OBJ-4.2 |
| RF-24 | Proveedores ordenados por costo acumulado y recurrencia | OBJ-4.3 |
| RF-25 | Tiempo medio de resolución de reclamos por tipo y urgencia | OBJ-4.4 |
| RF-26 | Bitácora de auditoría de toda operación que modifique datos económicos | Seguridad |
| RF-27 | Consultar y operar en lenguaje natural sobre lo que cada rol ya puede ver y hacer, con confirmación explícita de toda escritura | OBJ-5.3 |
| RF-28 | Cobro en línea de expensas por pasarela de pagos externa con redirección, imputando el saldo al confirmar | OBJ-4.1 |
| RF-29 | Convocar asambleas con orden del día fijo, aviso a todos los propietarios y evento de calendario | OBJ-5 |
| RF-30 | Otorgar poderes para representar una unidad, con tope de unidades por apoderado | OBJ-5 |
| RF-31 | Conducir la asamblea: asistencia por unidad, quórum y voto por unidad con doble mayoría en vivo | OBJ-5 |
| RF-32 | Labrar el acta, firmarla electrónicamente (presidente, secretario y dos propietarios) y publicarla | OBJ-5.1 |
| RF-33 | Notificar a los ausentes las decisiones tomadas por mayoría de presentes y registrar sus oposiciones en plazo | OBJ-5 |

### 4.1.2 Requerimientos no funcionales

| Código | Requerimiento | Categoría |
|---|---|---|
| RNF-01 | Diseño adaptable a computadoras, tabletas y teléfonos | Usabilidad |
| RNF-02 | Compatible con las dos últimas versiones de los navegadores mayoritarios | Compatibilidad |
| RNF-03 | Autorización por rol **y por consorcio** en cada operación | Seguridad |
| RNF-04 | Contraseñas con derivación de clave resistente a fuerza bruta | Seguridad |
| RNF-05 | Comunicación cifrada en tránsito | Seguridad |
| RNF-06 | Respuesta inferior a 2 segundos en el 95 % de las consultas | Rendimiento |
| RNF-07 | Liquidación de un consorcio de 100 unidades en menos de 30 segundos | Rendimiento |
| RNF-08 | Disponibilidad mensual igual o superior al 99 % en horario hábil | Disponibilidad |
| RNF-09 | Respaldo diario con retención de 30 días y restauración probada | Continuidad |
| RNF-10 | Mensajes de error comprensibles, sin detalles técnicos | Usabilidad |
| RNF-11 | Pantallas del consorcista conformes a WCAG 2.1 nivel AA | Accesibilidad |
| RNF-12 | Auditoría de solo agregado, inalterable desde la aplicación | Seguridad |
| RNF-13 | Tratamiento de datos personales conforme a la Ley 25.326 | Legal |
| RNF-14 | Ante la caída de un servicio externo, la función degrada a su equivalente manual sin bloquear el sistema | Robustez |
| RNF-15 | Proveedor de inteligencia artificial reemplazable sin tocar la lógica de negocio | Mantenibilidad |

## 4.2 Alternativa A — Aplicación web integrada sobre plataforma en la nube gestionada

**Abstract.** Aplicación web única a medida, para administrador y consorcista, en un entorno que
reúne interfaz y lógica de negocio en un mismo proyecto, desplegada sobre una plataforma en la nube
gestionada. Base relacional y almacenamiento de objetos como servicio; tareas periódicas con el
planificador de la plataforma; funciones de inteligencia artificial como servicio externo detrás de
una interfaz propia. La organización no administra servidores, sistemas operativos ni parches: el
despliegue se dispara desde el repositorio.

**Entorno tecnológico:**

| Capa | Tecnología |
|---|---|
| Interfaz | Biblioteca de componentes declarativa con tipado estático, renderizado en servidor |
| Lógica de negocio | En el servidor, en el mismo proyecto, con acciones de servidor y manejadores de ruta |
| Datos | Mapeador objeto-relacional tipado con migraciones; motor relacional como servicio con índices vectoriales |
| Archivos | Almacenamiento de objetos para comprobantes y documentación |
| Autenticación | Biblioteca de sesiones con control de acceso por roles |
| Correo y tareas | Servicio transaccional con capa gratuita; planificador de la plataforma |
| Servicios de IA | Extracción documental, clasificación y vectores semánticos detrás de una interfaz propia |
| Despliegue | Plataforma gestionada con integración continua desde el repositorio |

**Recursos humanos:** líder de proyecto (parcial), analista funcional, diseñador de interfaz, dos
programadores y un tester. Los cinco roles los asume un equipo real de **dos personas** (distribución
en el punto 10); A es viable con esa dotación porque un único entorno cubre interfaz y servidor.

**Tecnología necesaria en la organización:** ninguna. Bastan los equipos actuales con navegador y
conexión; los consorcistas usan su teléfono o computadora.

**Costos de infraestructura:**

| Concepto | Costo mensual estimado |
|---|---|
| Plataforma de despliegue | USD 0 en capa gratuita, USD 20 al superarla |
| Base de datos administrada | USD 0 hasta el volumen previsto, USD 19 en el plan siguiente |
| Almacenamiento de comprobantes | USD 0 en capa gratuita, luego por consumo |
| Correo transaccional | USD 0 hasta 3.000 envíos mensuales |
| Servicios de IA | USD 0 en capa gratuita para el volumen previsto |
| Dominio propio | USD 15 anuales |
| **Total** | **USD 0 a 45 mensuales según el volumen** |

El volumen previsto (418 unidades, 11 consorcios, alrededor de 900 gastos y 70 reclamos mensuales)
entra en las capas gratuitas.

**Funciones incluidas:** todos los requerimientos de § 4.1.1, en catorce módulos: usuarios y roles
(RF-03); consorcios y unidades (RF-01, RF-02); gastos y comprobantes (RF-04 a RF-06, RF-10);
liquidación (RF-07, RF-08); pagos y morosidad (RF-09, RF-28); reclamos (RF-11 a RF-13); reservas
(RF-15, RF-16); proveedores (RF-17); comunicación y documentación (RF-18 a RF-20); asambleas (RF-29
a RF-33); asistente conversacional (RF-27); notificaciones (RF-14); indicadores (RF-21 a RF-25); y
auditoría (RF-26).

**Funciones excluidas:**

| Función excluida | Motivo |
|---|---|
| Procesamiento directo de tarjetas de crédito/débito en la aplicación | Requiere certificación PCI-DSS; el cobro en línea se delega enteramente en la pasarela externa mediante redirección sin almacenar ni manipular datos de tarjetas (RF-28) |
| Aplicación móvil nativa | El diseño adaptable cubre el caso de uso. Una aplicación nativa duplicaría el esfuerzo de construcción y mantenimiento sin resolver un problema identificado |
| Contabilidad completa e integración impositiva | Excede el alcance de un sistema de administración de consorcios y exige competencia contable que el equipo no tiene |
| Liquidación de sueldos del personal de edificios | Se mantiene en el sistema de liquidación de haberes actual; el sistema registra el gasto resultante |
| Firma digital con certificado de las actas de asamblea | El acta se firma con firma electrónica (Ley 25.506, art. 5): cada firmante confirma su identidad con su credencial y el sistema conserva la huella del documento firmado y la bitácora (RF-32). La firma digital con certificado exige un certificador licenciado y un dispositivo por firmante; queda como evolución posterior |
| Asamblea a distancia o híbrida | La reunión es presencial: el sistema acompaña la sala, no reemplaza la deliberación |
| Predicción de expensas y puntaje predictivo de morosidad | La organización no tiene histórico digitalizado suficiente para entrenar y validar un modelo. Queda como evolución posterior, una vez acumulados 18 a 24 meses de datos en el sistema |
| Múltiples idiomas | La cartera y el mercado objetivo son de habla hispana |
| Conciliación bancaria automática | Depende de convenios de acceso a extractos por consorcio |

## 4.3 Alternativa B — Cliente web independiente con servicio de aplicación propio sobre servidor dedicado

**Abstract.** Aplicación de página única en el navegador, separada de un servicio de aplicación
con interfaz REST, ambos sobre un servidor virtual privado que administra el propio equipo, con la
base relacional en ese servidor, los comprobantes en su sistema de archivos y las tareas periódicas
con el planificador del sistema operativo. Da control total sobre el entorno, la ubicación de los
datos y las versiones, a cambio de asumir toda la administración de la infraestructura.

**Entorno tecnológico:**

| Capa | Tecnología |
|---|---|
| Interfaz | Aplicación de página única con enrutamiento del lado del cliente |
| Servicio de aplicación | Plataforma de servidor con lenguaje compilado y tipado, interfaz REST |
| Datos | Mapeador objeto-relacional de la plataforma; motor relacional empresarial en el servidor |
| Archivos | Sistema de archivos del servidor, con respaldo programado externo |
| Autenticación | Testigos de acceso firmados por el servicio de aplicación |
| Correo y tareas | Servidor de correo propio o retransmisión contratada; planificador del sistema operativo |
| Servicios de IA | Igual que la alternativa A |
| Despliegue | Contenedores sobre servidor virtual privado, servidor web inverso y certificados manuales |

**Recursos humanos:** los mismos cinco roles, con dos diferencias. Se **agrega la administración de
infraestructura** (aprovisionamiento, endurecimiento, parches, certificados, respaldos y monitoreo),
que el equipo absorbe con 6 a 8 horas mensuales durante toda la vida del sistema. Y se **duplica el
esfuerzo de integración**: cada funcionalidad exige definir, implementar y consumir el contrato de la
interfaz por separado.

**Tecnología necesaria en la organización:** ninguna para los usuarios; el equipo de desarrollo debe
contratar y administrar el servidor, con un responsable para incidentes fuera de horario.

**Costos de infraestructura:**

| Concepto | Costo mensual estimado |
|---|---|
| Servidor virtual privado (4 vCPU, 8 GB de memoria) | USD 24 a 40 desde el primer día |
| Licencia del motor de base de datos | USD 0 en edición gratuita, con límite de tamaño |
| Almacenamiento y respaldos externos | USD 5 a 10 |
| Retransmisión de correo | USD 0 a 15 |
| Servicios de IA | USD 0 en capa gratuita |
| Dominio y certificados | USD 15 anuales |
| **Total** | **USD 30 a 65 mensuales desde el mes uno** |

**Funciones incluidas y excluidas:** idénticas a las de A. Es deliberado: las alternativas difieren
en arquitectura y operación, no en alcance; con alcances distintos se estaría eligiendo qué hacer y
no cómo hacerlo.

## 4.4 Comparación de las alternativas

### 4.4.1 Comparación cualitativa

| Criterio | Alternativa A | Alternativa B |
|---|---|---|
| Costo de infraestructura el primer año | USD 0 a 45 mensuales, con arranque en cero | USD 30 a 65 mensuales desde el mes uno |
| Tiempo hasta el primer entregable | Menor: un proyecto, despliegue automático | Mayor: aprovisionar y asegurar el servidor primero |
| Esfuerzo por funcionalidad | Menor: lógica e interfaz comparten proyecto y tipos | Mayor: contrato, implementación y consumo por separado |
| Carga operativa permanente | Prácticamente nula | 6 a 8 horas mensuales, indefinidamente |
| Control sobre el entorno y los datos | Limitado a lo que expone la plataforma y sus regiones | Total, incluso en territorio nacional |
| Dependencia del proveedor | Moderada | Baja |
| Escalabilidad | Automática, con costo por consumo | Manual |
| Adecuación a dos personas sin área de sistemas | Alta | Baja |
| Continuidad tras la entrega académica | Alta: el costo cero lo mantiene publicado | Baja: el servidor deja de pagarse |

### 4.4.2 Comparación cuantitativa — matriz de decisión ponderada

Pesos según su incidencia en los objetivos y en las restricciones reales (dos personas, sin
presupuesto de infraestructura, plazos fijos). Escala de 1 a 5.

| Criterio | Peso | Alt. A | Ponderado A | Alt. B | Ponderado B |
|---|---:|---:|---:|---:|---:|
| Costo total de propiedad | 20 % | 5 | 1,00 | 2 | 0,40 |
| Tiempo de construcción | 20 % | 5 | 1,00 | 3 | 0,60 |
| Carga operativa | 15 % | 5 | 0,75 | 2 | 0,30 |
| Mantenibilidad | 15 % | 4 | 0,60 | 4 | 0,60 |
| Escalabilidad | 10 % | 4 | 0,40 | 3 | 0,30 |
| Control del entorno y de los datos | 10 % | 3 | 0,30 | 5 | 0,50 |
| Curva de aprendizaje | 10 % | 4 | 0,40 | 3 | 0,30 |
| **Total** | **100 %** | | **4,45** | | **3,00** |

### 4.4.3 Análisis de sensibilidad

Aun llevando "control del entorno y de los datos" al 30 %, el escenario más favorable a B, A conserva
la ventaja: **3,95 contra 3,50**. B solo ganaría ante una exigencia normativa de radicar los datos en
el país, que hoy no existe para este dominio.

### 4.4.4 Recomendación preliminar

Se recomienda la alternativa A. La justificación formal, con el estudio de factibilidad, está en el
punto 5.

## 4.5 Diagrama de Gantt preliminar

### 4.5.1 Supuestos de planificación

Dos personas a 12 horas semanales cada una (**24 horas semanales**), las fechas de la cátedra como
hitos fijos y tres iteraciones de construcción (punto 8). Es preliminar: el punto 10 lo refina con el
tamaño calculado en el punto 9.

### 4.5.2 Diagrama

```mermaid
gantt
    title Planificación preliminar - Proyecto Final 2026
    dateFormat YYYY-MM-DD
    axisFormat %d/%m
    todayMarker off

    section Hitos de cátedra
    Entrega de abstracts            :milestone, h0, 2026-04-13, 0d
    1ra entrega                     :milestone, h1, 2026-05-11, 0d
    2da entrega                     :milestone, h2, 2026-06-29, 0d
    Puesta en sociedad              :milestone, h3, 2026-10-19, 0d
    3ra entrega                     :milestone, h4, 2026-10-26, 0d
    Limite de prototipo             :milestone, h5, 2026-12-18, 0d

    section Analisis preliminar
    Relevamiento de la organizacion :a1, 2026-03-09, 18d
    Analisis de problemas y objetivos :a2, after a1, 12d
    Definicion de alternativas      :a3, after a2, 10d
    Redaccion de la 1ra entrega     :a4, after a3, 10d

    section Factibilidad
    Estudio de factibilidad         :b1, 2026-05-12, 20d
    Definicion de precio y pago     :b2, after b1, 12d
    Redaccion de la 2da entrega     :b3, after b2, 10d

    section Analisis y diseno
    Analisis de datos y modelo      :c1, 2026-06-30, 20d
    Calcula de tamano y planificacion :c2, after c1, 8d
    Analisis de riesgos             :c3, after c2, 6d
    Diseno de arquitectura          :c4, 2026-07-21, 14d
    Diseno de interfaz y prototipo  :c5, after c4, 14d

    section Iteracion 1 - Nucleo
    Usuarios consorcios y unidades  :d1, 2026-08-10, 14d
    Gastos y comprobantes           :d2, after d1, 14d
    Pruebas de la iteracion 1       :d3, after d2, 5d

    section Iteracion 2 - Liquidacion
    Liquidacion de expensas         :e1, after d3, 16d
    Pagos y morosidad               :e2, after e1, 10d
    Pruebas de la iteracion 2       :e3, after e2, 5d

    section Iteracion 3 - Servicios
    Reclamos y reservas             :f1, after e3, 14d
    Documentacion y notificaciones  :f2, after f1, 10d
    Indicadores de gestion          :f3, after f2, 12d
    Funciones asistidas por IA      :f4, after f3, 12d
    Pruebas de la iteracion 3       :f5, after f4, 7d

    section Cierre
    Preparacion del poster          :g1, 2026-09-28, 14d
    Redaccion de la 3ra entrega     :g2, 2026-10-05, 16d
    Pruebas integrales y correccion :g3, after f5, 12d
    Manuales y capacitacion         :g4, after g3, 10d
    Ajustes finales del prototipo   :g5, after g4, 10d
```

*Ilustración 7 — Diagrama de Gantt preliminar.*

### 4.5.3 Asignación preliminar de recursos

| Etapa | Rol predominante | Distribución en el equipo | Horas estimadas |
|---|---|---|---|
| Análisis preliminar | Analista funcional | Ambos integrantes | 60 |
| Factibilidad | Líder de proyecto y analista | Ambos integrantes | 45 |
| Análisis y diseño | Analista y diseñador | Integrante 1: datos y arquitectura. Integrante 2: interfaz | 90 |
| Iteración 1 | Programador | Ambos, con revisión cruzada de código | 110 |
| Iteración 2 | Programador | Ambos | 120 |
| Iteración 3 | Programador y tester | Integrante 1: indicadores y funciones asistidas. Integrante 2: reclamos, reservas y comunicación | 150 |
| Cierre | Tester e instructor | Ambos | 80 |
| **Total preliminar** | | | **655 horas** |

Es una estimación por analogía y juicio experto (Jones, 2007); el punto 9 la recalcula con un
método formal.

### 4.5.4 Camino crítico preliminar

Análisis de datos → diseño de arquitectura → iteraciones 1, 2 y 3 → pruebas integrales → ajustes
finales del prototipo. La liquidación (iteración 2) es la actividad de mayor riesgo de desvío,
porque concentra la lógica más compleja y todo lo posterior depende de ella; se trata en el punto 11.
