# 14. Codificación

> **Requisito de la cátedra (Última entrega, punto 14):** *"Codificación. Elección del lenguaje de
> programación – Justificación. Elección de herramientas para la toma de decisiones. Justificación."*

## 14.1 Elección del lenguaje de programación

### Criterios de evaluación

Seis criterios salen de los puntos anteriores: **C1** un solo lenguaje en cliente y servidor, para no
duplicar esfuerzo (§ 5.5); **C2** tipado estático, para detectar en compilación errores de cálculo
(RT-01); **C3** aritmética decimal de precisión fija madura (§ 12.6); **C4** soporte de primera clase
en la plataforma de despliegue (§ 5.5); **C5** experiencia previa del equipo (§ 5.2.2); y **C6** un
mapeador objeto-relacional con migraciones versionadas (§ 8.3.5).

### Comparación

Escala: **✔** cumple · **~** parcialmente · **✘** no cumple.

| Lenguaje y entorno | C1 | C2 | C3 | C4 | C5 | C6 | Observaciones |
|---|:---:|:---:|:---:|:---:|:---:|:---:|---|
| **TypeScript** sobre entorno de ejecución de navegador y servidor | ✔ | ~ | ✘ | ✔ | ✔ | ✔ | Alternativa A del punto 4.2 |
| **C#** sobre plataforma de servidor con lenguaje compilado | ✘ | ✔ | ✔ | ~ | ~ | ✔ | Alternativa B del punto 4.3 |
| **Python** como lenguaje interpretado de propósito general | ✘ | ✘ | ✔ | ✔ | ~ | ✔ | No evaluado en el punto 4 |

TypeScript es el único que cumple C1 (mismos tipos y validaciones en la vista y en el servidor; los
otros dos lo suman como segundo lenguaje en el cliente) y C5 (nivel avanzado declarado en § 5.2.2).
Su tipado se borra en ejecución (C2 parcial), lo que se compensa validando con esquemas todo dato
externo. C# tiene `decimal` nativo pero no capa gratuita comparable (C4), y Python no tiene tipado
verificado.

### Decisión y justificación

> **Se adopta TypeScript**, sobre un entorno de renderizado en servidor que aloja interfaz y lógica en
> un mismo proyecto, conforme a la alternativa A del punto 4.2.

C5 es decisivo: con 24 horas semanales y fechas fijas, un lenguaje menos dominado consume el recurso
más escaso para ganar un solo criterio. C1 evita duplicar contratos entre capas; C4 arranca la
infraestructura en costo cero; C6 se cumple sin concesiones. **C3 no se cumple, y es el criterio más
importante**: TypeScript no tiene decimal nativo y el sistema administra dinero de terceros. Se
declara en lugar de disimularse, y la decisión se sostiene porque el defecto es *acotable por
diseño*, mientras que la brecha de C5 sería permanente.

#### Contención del incumplimiento de C3

1. Los importes se guardan en `NUMERIC` y viajan como decimal de precisión arbitraria del mapeador:
   **en ninguna capa un importe es punto flotante** (revisión del esquema y de los tipos generados).
2. Ninguna firma pública del dominio acepta ni devuelve el número nativo para dinero; el compilador
   lo rechaza (prueba de compilación negativa).
3. Hacia la interfaz los importes viajan como cadena y solo se formatean (prueba de extremo a extremo
   con más de quince dígitos significativos).
4. Una regla de análisis estático prohíbe la aritmética sobre expresiones monetarias, en cada envío.
5. Desarrollo guiado por pruebas obligatorio en liquidación, prorrateo, intereses e imputación, con
   coeficientes que suman 100 % sobre 96 unidades, ejecutable sin base gracias a § 12.1.

La medida 5 cierra el riesgo: la independencia del dominio permite ejercitar el cálculo económico a
costo bajo. El punto débil del lenguaje se compensa con la fortaleza del diseño.

### Bibliotecas y herramientas adoptadas

Versiones fijadas el 2026-09-09 y verificadas contra `package-lock.json` en cada integración.
Entorno: Node.js 22.21.0 LTS con npm 11.12.1. Next pasó a 15.5.28 por avisos críticos de seguridad;
Auth.js va en 5.0.0-beta.32 porque la estable no existe. La base es PostgreSQL 18.6 con `pgvector`
0.8.6, la versión que ofrece el servicio administrado, igual en desarrollo, verificación y
demostración. Las transitivas `postcss` 8.5.28 y `sharp` 0.35.4 se fuerzan para que
`npm audit --audit-level=high` cierre en cero.

| Componente | Herramienta | Versión | Licencia | Justificación |
|---|---|---|---|---|
| Entorno de ejecución y renderizado | Next.js sobre Node.js | Next 15.5.28 / Node 22.21.0 | MIT | Interfaz y lógica de servidor en un mismo proyecto mediante acciones de servidor y manejadores de ruta, conforme al punto 4.2 |
| Base de datos | PostgreSQL administrado, con extensión `pgvector` | PG 18.6 + pgvector 0.8.6 (`pgvector/pgvector:0.8.6-pg18`) | PostgreSQL License | `NUMERIC` de precisión arbitraria para C3, restricciones de exclusión para RN-09 y RN-10, disparadores para RN-15 e índice vectorial para RF-20, en un único motor |
| Mapeador objeto-relacional | Prisma | 6.7.0 | Apache-2.0 | Esquema tipado y migraciones versionadas (C6, punto 8.3.5) |
| Validación de esquemas | Zod | 4.6.7 | MIT | Compensa el borrado de tipos en ejecución (C2) |
| Autenticación | Auth.js | 5.0.0-beta.32 (`next-auth`) | ISC | Sesiones y control de acceso basado en roles, base de RNF-03 |
| Derivación de contraseñas | Argon2id | 2.0.2 (`@node-rs/argon2`) | MIT | Función resistente a fuerza bruta exigida por RNF-04 |
| Aritmética decimal | `decimal.js`, a través del tipo `Decimal` del mapeador | 10.4.3 | MIT | Contención del incumplimiento de C3 |
| Generación de documentos descargables | `@react-pdf/renderer` | 4.1.3 | MIT | Genera en el propio proceso, sin navegador sin interfaz |
| Gráficos del panel de indicadores | Recharts | 2.15.0 | MIT | Biblioteca de gráficos dentro de la aplicación, conforme a la decisión del punto 14.2 |
| Almacenamiento de objetos | Cloudflare R2, vía el SDK de S3 (`@aws-sdk/client-s3`) | 3.1152.0 | Apache-2.0 | Comprobantes y documentos de hasta 25 MB con subida directa del navegador al almacenamiento mediante una URL prefirmada de corta duración |
| Correo transaccional | Resend | 6.26.0 | MIT | Invitación de usuario de la iteración 1 y, más adelante, el despachador de RF-14 |
| Servicios de procesamiento automático | Gemini API (`@google/genai`) | 2.22.0 | Apache-2.0 | Proveedor elegido en el punto 14.3 tras las dos pruebas de concepto de § 8.4.3 |
| Extracción de texto de PDF | `unpdf` | 1.8.1 | MIT | Texto por página de los documentos del consorcio para la indexación de RF-20, en el propio proceso y sin depender del proveedor externo |
| Lectura de planillas y plantillas de importación | `exceljs` | 4.4.0 | MIT | Lectura de planillas `.xlsx` y generación de la plantilla de importación, RF-02/RF-03, en el propio proceso |
| Iconos de interfaz | Lucide (`lucide-react`) | 0.525.0 | ISC | Set abierto de trazo consistente 24px (urgencias, estados, navegación) |
| Pruebas automatizadas | Vitest y Playwright | Vitest 3.2.7 + `@vitest/coverage-v8` 3.2.7 / Playwright 1.63.0 + `@axe-core/playwright` 4.9.0 | MIT y Apache-2.0 | Vitest ejercita el dominio sin base de datos (punto 8.3.3) |
| Análisis estático y formato | ESLint y Prettier | ESLint 9.20.0 + Prettier 3.4.2 + `eslint-config-prettier` 10.0.1 + `@typescript-eslint` 8.20.0 | MIT | Verificación automática en cada envío (punto 8.3.5) y sede de la medida 4 de contención |
| Pasarela de pagos en línea | Mercado Pago Checkout Pro (Sandbox) vía API REST oficial | Cliente directo con `fetch` nativo sobre `api.mercadopago.com` | Licencia de servicio | RF-28 |

Ninguna licencia es recíproca fuerte (§ 5.3.4); el inventario, transitivas incluidas, se verifica
antes de cada entrega. La sala de asamblea usa **Ably** para avisos en tiempo real sin datos (plan
gratuito: 200 conexiones simultáneas y 6 millones de mensajes por mes; sin él, la sala consulta cada
3 s).

### Condición sobre la capa gratuita

Las capas gratuitas que sostienen el costo cero de § 5.5 **suelen excluir el uso comercial**. Si
Grupo Delta operara el sistema en producción correspondería un plan pago, ya previsto entre los
costos operativos del punto 6.

## 14.2 Elección de herramientas para la toma de decisiones

### Alternativas evaluadas

Se compararon una **herramienta externa de inteligencia de negocios** (tableros visuales sin
programar, pero un servicio más que contratar y asegurar, con la base expuesta a un tercero y costo
mensual); una **biblioteca de gráficos dentro de la aplicación, sobre vistas agregadas** (sin servicio
adicional, hereda la autorización y cuesta cero, pero cada indicador se programa); y la **exportación
a planilla** (familiar, pero reproduce el problema: el dato vuelve a una planilla sin trazabilidad).

### Decisión preliminar y su justificación

Conforme a § 12.9.1 se adopta la **biblioteca dentro de la aplicación**: el volumen (menos de 600.000
registros a cinco años, § 7.5) se agrega sin dificultad en la base; los indicadores **heredan el
filtro por consorcio**, mientras que una herramienta con acceso directo a la base sortearía ese
control y reabriría RT-04; es un servicio menos que operar (§ 5.5); y el dato no sale del sistema, sin
obligaciones adicionales bajo la Ley 25.326. La contrapartida —el usuario no arma sus tableros— es
aceptable: § 12.9 define seis indicadores atados a decisiones, no un entorno de exploración libre.

### Ratificación al iniciar el paquete 5.5

Se ratificó al construir los indicadores con **Recharts 2.15.0**: dibuja en el navegador lo que ya
autorizó el caso de uso, sin acceso a la base ni llamadas externas; los importes viajan como cadena y
se convierten a número solo para la escala; y cada gráfico lleva debajo una tabla con los mismos
datos (RNF-11).

## 14.3 Elección del proveedor de servicios de procesamiento automático

### Criterios

Fijados en el punto 4: capa gratuita suficiente para unos 900 comprobantes y 70 reclamos mensuales
(C1); reemplazable sin tocar el negocio (C2, RNF-15); términos que admitan el tratamiento por cuenta
del responsable y prohíban usar los datos (C3, § 5.3.3); imágenes y documentos además de texto (C4,
RF-06); vectores semánticos (C5, RF-20); y una jurisdicción compatible con § 5.3 (C6).

### Comparación

Al abrir la iteración 3 se compararon los tres candidatos multimodales con capa gratuita o costo
marginal (OpenAI no tiene capa gratuita):

| Criterio | Google — Gemini API | Mistral — La Plateforme | Anthropic — Claude API + Voyage AI |
|---|:---:|:---:|:---:|
| C1 Capa gratuita | ~ | ~ | ✘ |
| C2 Reemplazabilidad | ✔ | ✔ | ✔ |
| C3 Términos de tratamiento | ~ solo paga | ~ solo paga | ✔ |
| C4 Imágenes y documentos | ✔ | ✔ | ✔ |
| C5 Vectores | ✔ | ✔ | ~ con Voyage |
| C6 Jurisdicción | ~ EE. UU. | ✔ UE | ~ EE. UU. |

**Ningún candidato cumple C1 y C3 a la vez con su capa gratuita**: en Google y Mistral la gratuidad se
paga con los datos, justo lo que § 5.3.3 prohíbe. C1 se reinterpreta como *costo marginal compatible
con el precio del punto 6* —unos USD 5 mensuales para toda la cartera— y la decisión pasa a las dos
pruebas de concepto de § 8.4.3.

### Decisión y justificación

**Se elige Google — Gemini API, en su capa paga**, para las siete interfaces de § 12.8.2: un modelo
`flash` liviano para extraer, clasificar, responder y redactar, y `gemini-embedding-001` para los
vectores. El fundamento son las pruebas de concepto del 11 de septiembre de 2026:

| Prueba de concepto | Criterio | Resultado | Detalle |
|---|---|---|---|
| Extracción de comprobantes (30 archivos: 20 PDF digitales, 10 fotos y tickets con defectos) | ≥ 80 % de campos correctos sin corrección humana | **149 de 150 campos = 99,3 %** | Proveedor, CUIT, fecha e importe: 30 de 30. Rubro: 29 de 30; el fallo es una reja de portón clasificada como mantenimiento general en lugar de reparación extraordinaria de frentes, ambigüedad que la confirmación humana de RN-14 resuelve. Mediana 7,7 s por comprobante; 42.000 tokens de entrada en total |
| Búsqueda semántica (reglamento de 72 artículos, 20 preguntas) | ≥ 85 % con el artículo correcto entre los tres primeros | **20 de 20 = 100 %**, 19 en primer lugar | La línea de base léxica sin proveedor (TF-IDF) da 16 de 20; las cuatro que pierde son las preguntas formuladas con otras palabras que el reglamento («soy inquilino…», «se cortó el agua…»), que es exactamente lo que se compra con los vectores |

La capa gratuita no alcanzó ni para la prueba (la cuota diaria se agotó tres veces), lo que confirma
el uso de la capa paga: unos **USD 2 a 3 por mes** para 900 comprobantes. La latencia es variable
(mediana de 7,7 s, hasta 86 s bajo carga), por eso la extracción va por la cola y la persona confirma
cuando la propuesta está lista (RN-14). Y los comprobantes son ficticios: el 99,3 % es un techo, no
una estimación; la medición real es el indicador I-5 de campos corregidos. Con este resultado RF-06,
RF-12 y RF-20 se construyen completos y RT-02 y RT-03 quedan con su detonante verificado en negativo.
Los otros candidatos no se midieron: el primero superó ambos umbrales con margen, y cambiar de
proveedor cuesta una implementación por interfaz.

### Verificación de la reemplazabilidad

Las tres implementaciones de § 12.8.2 son exactamente tres archivos en
`src/infraestructura/asistencia/`: `gemini.ts` (el proveedor, con salida estructurada por
esquema, un reintento ante saturación y validación de toda respuesta), `determinista.ts` (para
pruebas, sin red: misma entrada, misma salida) y `nula.ts` (degradación: responde «no disponible»
sin lanzar). Las siete interfaces devuelven `{ disponible: true, valor }` o
`{ disponible: false, motivo }`, y `src/aplicacion/dependencias.ts` elige la implementación una
sola vez según el entorno. Una prueba cuenta los archivos, comprueba que cada uno expone las siete
interfaces y que la nula no lanza: reemplazar el proveedor es un cuarto archivo y una línea.

**Frontera de privacidad (RNF-13, § 5.3.2, § 7.8).** Ningún dato personal identificatorio —nombres,
correos, teléfonos, DNI/CUIL, identificadores de persona o usuario— ni enlace firmado sale hacia el
proveedor. El asistente no tiene herramientas que lean nóminas de personas, sus lecturas pasan por
proyecciones explícitas, y `sanitizarParaModelo()` (`src/dominio/asistencia/privacidad.ts`) limpia
todo lo que va al modelo, también en el acta y en la sugerencia de reclamos. Lo verifican, en cada
corrida, pruebas de dominio y pruebas canario que plantan datos personales.

## 14.4 Estándares de codificación

Definidos al abrir la iteración 1; rigen desde el primer requerimiento.

| Aspecto | Definición |
|---|---|
| Nomenclatura | Español en dominio y código de negocio (`Consorcio`, `liquidarPeriodo`, `coeficiente`); inglés solo para términos técnicos del framework (`route`, `middleware`). Archivos en minúsculas con guiones. Commits `RF-nn` + verbo. |
| Estructura de carpetas por capa | `src/app` (presentación) → `src/aplicacion` → `src/dominio` (+`contratos`) → `src/infraestructura`; transversal `src/compartido`. Dominio solo importa dominio/contratos/compartido (Principio III, FR-006/FR-012 de 001). |
| Manejo de errores | Mensajes comprensibles para usuario final (RNF-10): qué pasó, magnitud exacta y qué hacer. Nada de volcados técnicos en interfaz. Códigos de trazabilidad (`RF-`, regla `RN-`) en logs, no en pantalla. |
| Tratamiento de importes | Aritmética decimal de precisión fija en todo el sistema, conforme al punto 12.6. **Prohibido el uso de punto flotante para dinero**. Dominio: `Prisma.Decimal`, sin `number`; redondeo solo al final; serialización a interfaz como cadena. |
| Precisión de los coeficientes | Ocho decimales es la **capacidad** de la columna, no una obligación de escribir ocho: la suma tiene que dar exactamente `100.00000000` y un padrón de dos decimales la da igual. La pantalla usa los menos decimales que alcancen —tres unidades son `33.34 / 33.33 / 33.33`— y muestra los que el padrón tenga, sin ceros de relleno. |
| Sobrante de un reparto parejo | Va entero a la unidad de mayor coeficiente, la misma regla que el redondeo de una liquidación (§ 12.6). Se ofrece **sólo** si esa unidad no se mueve más de un **1 %** de su coeficiente: por encima de eso no es redondeo sino un padrón mal transcripto, y moverlo falsearía un dato del reglamento. Con 96 unidades y dos decimales, el sobrante sería `0.16 %` sobre una sola —un 15 % de lo suyo—, y por eso ahí la pantalla baja a más decimales en vez de ofrecer el ajuste. |
| Registro de eventos | JSON por línea con momento, usuario, consorcio, operación y resultado; sin datos personales fuera de lo necesario (Ley 25.326). Niveles info/aviso/error; el error incluye causa exacta y magnitud (p. ej. diferencia de coeficientes). |
| Comentarios | Solo el porqué no obvio y la referencia a regla (`RN-07 §7.2`, `RNF-06`). Nada de comentar el qué evidente. |
| Análisis estático y formato | Prettier + ESLint en cada envío (`verificar`): frontera de capas, sin aritmética monetaria (`flay/sin-aritmetica-monetaria`), sin cliente crudo fuera de infraestructura. `.editorconfig` `end_of_line = lf`. |

## 14.5 Métricas de la construcción

Con las tres iteraciones cerradas, contra el plan vigente de § 9.14:

| Métrica | Planificado | Real | Desvío |
|---|---:|---:|---:|
| Esfuerzo de la iteración 1 | 221 h | ≈ 18 h † | −203 h (−92 %) |
| Esfuerzo de la iteración 2 | 104 h | ≈ 7 h † | −97 h (−93 %) |
| Esfuerzo de la iteración 3 | 334 h | ≈ 160 h † | −174 h (−52 %) |
| **Esfuerzo total de las iteraciones** | **659 h** | **≈ 185 h †** | **−474 h (−72 %)** |
| Razón de productividad | 1,6 h/PF (iteración 1), 0,7 h/PF (2 y 3) | ≈ 0,24 h/PF de reloj † | no comparable |
| Reserva de contingencia consumida | 213 h disponibles | 0 h | |
| Inicio de la construcción | 13/07/2026 | 09/09/2026 | +58 días |
| Fin de la iteración 3 | 15/11/2026 | 23/11/2026 | +8 días |

† Tiempo de reloj, no horas persona: el equipo no llevó parte de horas, así que por cada día de
trabajo se toma el lapso entre el primer y el último registro del repositorio, pausas incluidas. Se
informa como lo que es —una aproximación por arriba— porque la alternativa era no informar nada.
Además, lo planificado incluye análisis y diseño, que no dejan rastro en el repositorio: el desvío
está exagerado y la razón real no es comparable.

El desvío de la iteración 1 disparó la recalibración de § 9.14. No cambió la productividad sino el
modo de construir: la estimación supone dos estudiantes escribiendo código a mano, y la construcción
se hizo en sesiones continuas asistidas, con la especificación y las pruebas como entrada. Las
iteraciones 2 y 3 confirmaron que la razón recalibrada era prudente, y la reserva quedó entera. Las
demás métricas se cumplieron con margen: la liquidación de 100 unidades cierra en 1.155 ms en la peor
de cinco corridas (límite 30.000), los 96 documentos salen en 38 s (límite 10 min), el listado de
10.800 gastos responde con un p95 de 363 ms (límite 2.000) y la puerta de verificación completa corre
en 3 min 49 s local y 2 min 33 s en integración continua (límite 10 min). Correrla local contra la
base administrada encontró un defecto que la integración continua no podía ver: la cola comparaba el
reloj del proceso con el de la base.

## 14.6 Elección de la pasarela de pagos en línea (RF-28)

Para RF-28 se descartó la captura directa de tarjetas, que mete al sistema en el alcance completo de
PCI-DSS, y se adoptó **Mercado Pago Checkout Pro**, en entorno de prueba para el escenario
académico: el pago ocurre por redirección en la pasarela, así que el sistema nunca ve un número de
tarjeta; es el medio más difundido entre consorcistas y administradoras; y su entorno de prueba
simula pagos aprobados, rechazados y pendientes sin dinero real. Las credenciales van por
administradora, cifradas con AES-256-GCM; las notificaciones se validan con firma HMAC-SHA256 y una
ventana de 5 minutos contra la repetición; y la aprobación se constata siempre consultando la API de
la pasarela antes de imputar. Se consume detrás de la interfaz `ProcesadorDePagos`, con un doble
determinístico para las pruebas.
