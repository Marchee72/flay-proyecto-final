# 17. Presentación del cronograma de capacitación

> **Requisito de la cátedra (Última entrega, punto 17):** *"Presentación del cronograma de capacitación."*

La capacitación es parte de la implementación inicial (§ 6.3.1) y del paquete 6.4 de § 10.2. Se
dicta en la puesta en marcha, una vez firmado el contrato; por eso el cronograma se expresa en
semanas desde esa fecha y no en fechas del calendario. Lo que sigue es el plan: todavía no se dictó.

## 17.1 Objetivos de la capacitación

| # | Objetivo | Meta verificable |
|---|---|---|
| 1 | Operación autónoma dentro del primer mes | La primera liquidación real la ejecuta el cliente, sin intervención del equipo |
| 2 | Desconcentrar el conocimiento de la liquidación | Al menos tres personas capaces de liquidar (OBJ-1.3, causa C1.3) |
| 3 | Confianza en el cálculo | Diferencia de $ 0,00 contra la planilla de referencia en la primera liquidación |
| 4 | Adopción por los consorcistas | Más del 40 % de las unidades con cuenta activa a los 90 días, camino al 70 % de OBJ-5 |

El objetivo 2 es el de más valor: revierte la debilidad D5 del FODA de § 1.4, la dependencia de una
sola persona para liquidar.

## 17.2 Destinatarios, perfiles y modalidad

| Destinatario | Personas | Modalidad | Horas |
|---|---:|---|---:|
| Socio gerente | 1 | Presencial | 5 |
| Responsable de liquidaciones | 1 | Presencial, intensiva | 11 |
| Área administrativa | 2 | Presencial, grupal | 13 |
| Mantenimiento | 1 | Presencial, sobre el teléfono | 3 |
| **Personal de Grupo Delta** | **5** | **En la sede del cliente** | **15 de dictado** |
| Consorcistas | hasta 418 | Autogestionada, con guía y charla en asamblea | — |

Cada sesión dedica un 20 % a la explicación y un 80 % a la práctica sobre el sistema, en un entorno
cargado con los datos ficticios de § 13.4. Las horas de cada destinatario son las de las sesiones de § 17.3 a las que asiste; como las sesiones son grupales, suman más que las 15 horas de dictado.

## 17.3 Cronograma

| Semana | Sesión | Duración | Asistentes | Contenido |
|---|---|---:|---|---|
| 0 | Preparación | — | Equipo | Manuales (punto 16), guía de cartelera y entorno de práctica |
| 1 | S1 · Fundamentos | 1 h | Todo el personal | Ingreso, contraseñas, consorcio activo, navegación, Bandeja y asistente |
| 1 | S2 · Estructura | 2 h | Gerente y administración | Consorcios, padrón y coeficientes (RN-01), importación, ocupantes e invitaciones |
| 1 | S3 · Gastos | 2 h | Liquidaciones y administración | Carga manual y asistida, confirmación humana (RN-14), ordinario y extraordinario |
| 2 | S4 · Liquidación | 4 h, en dos días | Liquidaciones y administración | Cierre del período, liquidación, cuadratura y redondeo (RN-07), expensas por unidad, anulación (RN-06) |
| 2 | S5 · Cobranzas | 2 h | Liquidaciones y administración | Registro de pagos, imputación (RN-08), estado de cuenta y morosidad (RN-13), vencimientos |
| 2 | S6 · Reclamos y reservas | 2 h | Administración y mantenimiento | Reclamos con sugerencia y responsable (RN-11), espacios y reservas (RN-10) |
| 3 | S7 · Indicadores | 2 h | Gerente y liquidaciones | Los seis indicadores de § 12.9 y las decisiones que soportan |
| 3 | Complementario | 3 h | Gerente, administración y consejo | Asambleas y acta, pago en línea, sugerencias desde documentos, archivado |
| 4 a 5 | Primera liquidación asistida | 1 semana | Liquidaciones | El cliente opera; el equipo observa, con la planilla en paralelo |
| 8 a 9 | Segunda liquidación supervisada | 1 semana | Liquidaciones | El cliente opera solo; soporte remoto |
| 1 a 12 | Consorcistas | — | Vecinos | Invitaciones, guía en cartelera y charla de 15 minutos en cada asamblea ordinaria |

Las siete sesiones suman las 15 horas incluidas en la implementación. El módulo complementario cubre
lo que se incorporó después de la iteración 3 (§ 9.14) y se cotiza como capacitación adicional
(§ 6.3.1).

## 17.4 Contenido detallado por sesión formativa

El contenido de cada sesión sigue, pantalla por pantalla, el manual del punto 16: S1 y S2 recorren
§ 16.2.1 a § 16.2.3; S3, § 16.3.1; S4, § 16.2.5; S5, § 16.2.6 y § 16.2.12; S6, § 16.2.7, § 16.2.8 y
§ 16.3.3; S7, § 16.2.10; y el complementario, § 16.2.9 y § 16.3.6. S4 es la más larga porque es
la crítica: se dicta a tres personas para cumplir OBJ-1.3, y en ella cada asistente cierra, liquida,
anula y vuelve a liquidar un período del entorno de práctica.

## 17.5 Acompañamiento en la puesta en marcha

El acompañamiento sube de a un escalón:

1. **Primera liquidación asistida.** El cliente liquida el primer mes real de dos consorcios de
   distinto tamaño y el equipo solo observa y responde. Al terminar se compara contra la planilla con
   `npm run validar:planillas`, la misma verificación de SC-005.
2. **Segunda liquidación supervisada.** El cliente liquida solo, con soporte remoto de guardia.
3. **Puesta a punto.** Tres meses de soporte correctivo sin cargo (§ 6.4.3): 24 h de respuesta ante
   un incidente bloqueante y 72 h ante una consulta.

## 17.6 Estrategia de adopción y capacitación de consorcistas

No es posible capacitar en persona a 418 unidades. La adopción se apoya en la invitación por correo,
que lleva al vecino a elegir su contraseña sin intervención de la administración; en la guía rápida
de § 16.5, en la cartelera de cada edificio; en una charla de 15 minutos dentro de las asambleas
ordinarias; y en un diseño pensado para el teléfono, sin nada que instalar (RNF-01).

## 17.7 Evaluación de resultados de la capacitación

Se mide al cabo de los dos primeros meses de operación, contra las metas de § 17.1: cuántas personas
liquidan solas, si la primera liquidación del cliente coincidió al centavo con la planilla, cuántas
consultas de soporte hubo el primer mes (meta: menos de 20) y qué porcentaje de unidades activó su
cuenta (indicador de OBJ-5). Al final de S7 una encuesta anónima releva la claridad del material y la
seguridad de cada asistente para liquidar.

## 17.8 Material de apoyo pedagógico

Los manuales por rol (punto 16), la guía rápida de cartelera (§ 16.5), el entorno de práctica con los
datos ficticios de § 13.4 y las ayudas dentro de cada pantalla: los mensajes de cada campo y los
avisos que dicen qué pasó y qué hacer (RNF-10).
