# prompts.md — Quinde Blue · Tienda online de regalos personalizados

Registro de los prompts utilizados con un asistente de IA (Claude, de Anthropic) para crear la documentación técnica del proyecto (Entrega 1) y preparar el repositorio para trabajar con agentes de IA (Entrega 2), organizado según las secciones del [README](README.md).

| Campo | Detalle |
|---|---|
| Autor | Andrés Parra S. |
| Repositorio | [github.com/aparrauio/QBtienda](https://github.com/aparrauio/QBtienda) |
| Periodo | 20 de octubre al 6 de diciembre de 2026 |
| Herramienta | Claude, con herramientas de transcripción de audio, búsqueda web, navegador y edición de archivos |

## Proceso de creación

El README se construyó en siete etapas:

1. **Descubrimiento:** se transcribió la entrevista con la dueña de la marca, que es la fuente de los requisitos.
2. **Producto:** a partir de la transcripción se definieron el objetivo, las funcionalidades y la experiencia de usuario, y se analizó un sitio de referencia para la funcionalidad de cajas de regalo.
3. **Técnica:** primero se definió la arquitectura con los lineamientos del autor y se resolvieron las dudas técnicas. Después se trabajaron el modelo de datos, la API, las historias de usuario, los tickets y las pull requests.
4. **Cierre:** se completó la ficha del proyecto y se agregó el índice.
5. **Ajustes tras la revisión:** se analizó de forma imparcial el feedback de la revisión de la Entrega 1. El autor decidió qué mejoras aceptar, y se aplicaron primero en la carpeta local del repositorio y luego con push a una rama nueva.
6. **Ajuste de alcance de la v1:** el autor concentró la primera versión en lo esencial y movió a la fase 2 el visor 3D, "Crea tu propia caja" y el configurador de cajas. El documento se ajustó en todas sus secciones.
7. **Entrega 2, configuración para agentes:** se crearon las instrucciones para los agentes de IA (`AGENTS.md`, `CLAUDE.md` y `docs/convenciones.md`) y el `.gitignore`. Una revisión de todo el historial frente al borrador detectó huecos, y el autor decidió incluir en la v1 la medición del embudo y el origen de cada pedido (F13).

Desde la sección 3, cada sección se generó como **borrador aparte**. El autor la validaba y solo entonces se integraba al README. Las confirmaciones cortas de ese ciclo ("Está correcto, únelo al README") no se registran porque no generaron contenido nuevo.

Los prompts se numeran en orden cronológico y se transcriben textualmente.

## Relación entre prompts y secciones del README

| Sección del README | Partes creadas | Prompts |
|---|---|---|
| [0. Ficha del proyecto](#0-ficha-del-proyecto-e-índice) | 0.2 y 0.3 | P2 |
| | 0.1, 0.4 y 0.5 | P12 |
| | Índice enlazado | P13 |
| [1. Descripción general del producto](#1-descripción-general-del-producto) | Insumo: transcripción de la entrevista | P1 |
| | 1 (diagnóstico), 1.1, 1.2 (F1 a F11) y 1.3 | P2 |
| | 1.2 (F12 "Crea tu propia caja de regalo") y ajustes en 0.3, 1.1 y 1.3 | P3 |
| [2. Arquitectura del sistema](#2-arquitectura-del-sistema) | Definición de la arquitectura (antes de escribir) | P4 |
| | 2.1 a 2.6 | P5 |
| | Validación de la decisión Supabase frente a Hostinger | P6 |
| [3. Modelo de datos](#3-modelo-de-datos) | 3.1 y 3.2 | P7 |
| | Columna `idempotency_key` en `pedidos` | P10 |
| [4. Especificación de la API](#4-especificación-de-la-api) | Especificación OpenAPI y notas por endpoint; ajuste de nombres de endpoints en 2.2 a 2.5 | P8 |
| [5. Historias de usuario](#5-historias-de-usuario) | Historias de usuario 1, 2 y 3 | P9 |
| [6. Tickets de trabajo](#6-tickets-de-trabajo) | Tickets QB-12, QB-21 y QB-34 | P10 |
| | Dependencias descritas sin referencias a tickets no documentados | P11 |
| [7. Pull requests](#7-pull-requests) | Flujo de revisión, plantilla y pull requests 1, 2 y 3 | P11 |
| [9. Ajustes tras la revisión](#9-ajustes-tras-la-revisión-de-la-entrega-1) (varias secciones) | Análisis del feedback, sin modificar el documento | P14 |
| | Sincronización con GitHub y la carpeta local, y rama `feature/ajustes-feedback-entrega-1` | P15 |
| | 1.2, 1.3, 2.1 a 2.6, 3, 4, 5, 6 y 7: alcance del MVP, transferencia primero, cabos sueltos, casos de precio compartidos y nombre `README.md` | P16 |
| [10. Ajuste de alcance de la v1](#10-ajuste-de-alcance-de-la-v1) (varias secciones) | Resumen de las funcionalidades con el alcance vigente, sin modificar el documento | P17 |
| | 0.3, 1.1, 1.2, 1.3, 2.1 a 2.6, 3, 4 (ejemplo sin cajas), 5 (historias 1 y 3), 6 (tickets QB-12 y QB-34) y 7 (PR 1 y PR 3) | P18 |
| [11. Entrega 2: configuración para agentes](#11-entrega-2-configuración-para-agentes) (archivos nuevos y varias secciones) | Rama `feature/entrega-2-ap` | P19 |
| | Borrador de `AGENTS.md`, `CLAUDE.md` y `.gitignore` | P20 |
| | Revisión del historial frente al borrador, sin modificar el documento | P21 |
| | `.gitignore` ampliado; F13 en 1.1, 1.2, 1.3, 2.2 a 2.6, 3, 4 y 6; `AGENTS.md` y `docs/convenciones.md` | P22 |
| | Versión final de `AGENTS.md` | P23 |

---

## 0. Ficha del proyecto e índice

> **Partes del README creadas:** 0.2 Nombre del proyecto y 0.3 Descripción breve (P2) · 0.1 Nombre, 0.4 URL del proyecto y 0.5 Repositorio (P12) · Índice enlazado al inicio del documento (P13).

Las secciones 0.2 y 0.3 se crearon junto con la sección 1; ver el [Prompt 2](#prompt-2--descripción-general-del-producto).

#### Prompt 12 · Datos de la ficha del proyecto

```text
Nombre: Andrés Parra S.
URL del proyecto: https://github.com/aparrauio/QBtienda
Repositorio: https://github.com/aparrauio/QBtienda.git
```

**Qué generó:** se completaron las secciones 0.1, 0.4 y 0.5, y se ajustó el nombre de la carpeta raíz en la estructura de ficheros (2.3) para que coincidiera con el repositorio.

#### Prompt 13 · Índice enlazado

```text
Incluye un índice enlazado al inicio del documento
```

**Qué generó:** un índice con enlaces a todas las secciones y subsecciones del README, con anclas compatibles con GitHub.

---

## 1. Descripción general del producto

> **Partes del README creadas:** 1 (contexto y diagnóstico de cómo se vende hoy), 1.1 Objetivo, 1.2 Funcionalidades F1 a F11 y 1.3 Diseño y experiencia de usuario (P2) · Funcionalidad F12 "Crea tu propia caja de regalo" y sus ajustes en 0.3, 1.1 y 1.3 (P3). La fuente de todo el contenido es la transcripción de la entrevista (P1).

#### Prompt 1 · Transcripción de la entrevista con la clienta

```text
Transcribe el audio adjunto. Los dos interlocutores son: Andrés (voz masculina) y Gaby (voz femenina). Pon el contenido de la conversación en un archivo de texto, luego analizaremos esta información.
```

**Qué generó:** la transcripción de la entrevista de 18 minutos con la dueña de Quinde Blue, con las intervenciones separadas por persona y marcas de tiempo. Las necesidades, frases y prioridades de las secciones 1.1 y 1.2 salen de esta transcripción.

#### Prompt 2 · Descripción general del producto

```text
Listo, usando la información de la transcripción, vamos a generar un archivo md que responda las siguientes secciones:

[Se pegó la plantilla de las secciones 0 (Ficha del proyecto) y 1 (Descripción general del producto: 1.1 Objetivo, 1.2 Características y funcionalidades principales, 1.3 Diseño y experiencia de usuario, 1.4 Instrucciones de instalación)]

Llena las siguientes secciones: 0.2, 0.3, 1, 1.1, 1.2, 1.3,
```

**Qué generó:**
- el nombre y la descripción breve del proyecto (0.2 y 0.3);
- el diagnóstico de cómo se vende hoy;
- el objetivo con métricas de éxito (1.1);
- once funcionalidades priorizadas para el MVP, cada una vinculada a una frase de la entrevista (1.2);
- los principios de diseño, el recorrido del comprador y de la administradora, y la lista de pantallas (1.3).

#### Prompt 3 · Funcionalidad "Crea tu propia caja de regalo"

```text
Para las funcionalidades, quiero incluir también una sección de "Crea tu propia caja de regalo", en la que el usuario va agregando diferentes opciones a su caja de forma interactiva y la plataforma va calculando automáticamente el precio y solicitando los datos correspondientes. Puedes ver un ejemplo de esta funcionalidad aquí: https://happyboxstore.com/products/build-a-box. Revisa esta información y añádelo según corresponda en el documento.
```

**Qué generó:** se recorrió el configurador del sitio de referencia y se agregó la funcionalidad F12 adaptada a Quinde Blue: cinco pasos, fórmula de precio, capacidad de la caja, reglas de negocio y alcance de la fase 2. También se actualizaron la descripción breve (0.3), el valor para el cliente (1.1) y el recorrido y las pantallas (1.3).

---

## 2. Arquitectura del sistema

> **Partes del README creadas:** 2.1 Diagrama de arquitectura, 2.2 Componentes principales, 2.3 Estructura de ficheros, 2.4 Infraestructura y despliegue, 2.5 Seguridad y 2.6 Tests (P5, a partir de la arquitectura definida en P4). P6 validó una decisión técnica sin modificar el documento.

#### Prompt 4 · Definición de la arquitectura

```text
Revisa las instrucciones actualizadas del proyecto. Quiero que me ayudes a completar la parte 2. Arquitectura del Sistema. Antes de modificar el Readme, quiero que me ayudes a definir cuál es la mejor opción para la arquitectura de este sistema. Para esto, te voy a dar algunos lineamientos que me interesa seguir para este proyecto:

* quiero usar supabase como base de datos y autenticación
* la plataforma va a estar hosteada en Hostinger, el plan Unlimited hosting
* idealmente quisiera usar JavaScript tanto para el frontend como el backend. No quiero usar PHP ni MySQL
* en cuanto al framework de frontend, en especial para la tienda, estoy abierto a escuchar sugerencias. El objetivo es desarrollar una plataforma que cargue rápido, tenga buen rendimiento y sea lo suficientemente flexible para abordar cada uno de los requerimientos para el cliente final, en especial la personalización de productos y el aspecto visual del sitio
* para el backoffice, es importante que las partes más críticas sean fáciles de administrar. Con esto me refiero a la creación de páginas interactivas de productos y colecciones, categorías, la integración con el mini CRM, la gestión de promociones y lanzamientos y la gestión de la sección "detrás de la marca"
* es importante también la seguridad tanto para el comprador como para el dueño de la plataforma
* se debe tener un enfoque de simplificación del checkout. Es decir que no se tenga formularios extensos para llenar y que sea fácil definir direcciones de envío y detalles adicionales del pedido. Para los pagos en línea vamos a usar Payphone como pasarela de pago.

Toma en cuenta todos estos detalles y define cual sería la arquitectura recomendada. Aun no modifiques el documento, quiero que primero definamos este punto antes de avanzar
```

**Qué generó:** se verificaron los límites reales del plan de Hostinger (aplicaciones Node.js, procesos compartidos, sin procesos en segundo plano) y el flujo de integración de Payphone, que exige confirmar el pago desde el servidor. Se propuso la arquitectura: tienda en Astro con islas de React, panel en React con Refine, Supabase como base de datos, autenticación y archivos, y endpoints de servidor para pedidos y pagos. Quedaron cuatro decisiones abiertas para el autor.

#### Prompt 5 · Decisiones de arquitectura

```text
Te confirmo
1 - Astro
2 - typescript
3 - panel separado
4 - compra sin cuenta obligatoria
```

**Qué generó:** la sección 2 completa:
- 2.1: diagrama Mermaid de componentes, patrones aplicados, justificación, beneficios y riesgos.
- 2.2: componentes y flujo de pago con Payphone.
- 2.3: estructura del monorepo.
- 2.4: infraestructura, pipeline de despliegue, variables de entorno y respaldos.
- 2.5: prácticas de seguridad con ejemplos de código.
- 2.6: tests planificados.

#### Prompt 6 · Supabase frente a los recursos propios de Hostinger

```text
Una duda técnica sobre lo planteado. Dado que Hostinger incluye también su propia base de datos (puede ser MySQL o PostgreSQL) y la autenticación se podría mover, que crees que resulta mejor en cuanto a precios/seguridad/rapidez para el cliente: usar Supabase para el backend o los recursos propios del Hostinger?
```

**Qué generó:** una comparación de precio, seguridad, rapidez, esfuerzo de desarrollo y encaje con los lineamientos. Se verificó que el plan de Hostinger solo ofrece MySQL, porque PostgreSQL requiere un VPS. La decisión fue mantener Supabase, como ya proponía la sección 2; el autor pidió no modificar el README por esta consulta.

---

## 3. Modelo de datos

> **Partes del README creadas:** 3.1 Diagrama del modelo de datos y 3.2 Descripción de entidades principales (P7) · Columna `idempotency_key` de la tabla `pedidos` (P10).

#### Prompt 7 · Modelo de datos

```text
No cambies el README. Avancemos con la parte 3. Modelo de datos
```

**Qué generó:** un borrador aparte, que luego se integró al README, con:
- criterios de diseño (montos en centavos, copias de precios en los pedidos, contenido en bloques JSON);
- una vista general y cuatro diagramas Mermaid por área, con claves primarias, foráneas y únicas, más el ciclo de vida del pedido;
- los tipos enumerados;
- la descripción de las 29 tablas, con el tipo y las restricciones de cada atributo;
- un resumen de permisos (RLS) por tabla.

Al integrarlo, se corrigió el ejemplo de seguridad de la sección 2.5 para que usara el campo `estado` del modelo.

---

## 4. Especificación de la API

> **Partes del README creadas:** sección 4 completa, con la tabla de endpoints, el diagrama del flujo, las convenciones, la especificación OpenAPI 3.1 y las notas por endpoint (P8). También se actualizaron las referencias a los endpoints en las secciones 2.2, 2.3 y 2.5.

#### Prompt 8 · Especificación de la API

```text
De acuerdo, completa la sección 4 en borrador antes de unir con el README
```

**Qué generó:** la especificación OpenAPI 3.1 de los tres endpoints críticos del flujo de compra: crear pedido, confirmar el pago con Payphone y subir el comprobante de transferencia. Incluye esquemas, códigos de error y ejemplos realistas, y se validó con Redocly. Al integrarla, se actualizaron los nombres de los endpoints en la sección 2.

---

## 5. Historias de usuario

> **Partes del README creadas:** sección 5 completa: convenciones, personas, definición de terminado e historias de usuario 1, 2 y 3 (P9).

#### Prompt 9 · Historias de usuario

```text
Listo vamos con la sección 5. Historias de usuario. Las 3 que vamos a usar son: armar una caja de regalo, comprar sin cuenta con un checkout simple, y publicar una página de producto desde el panel.
```

**Qué generó:** las tres historias en formato *Como… quiero… para…*, con criterios de aceptación en formato Dado / Cuando / Entonces, reglas de negocio, alcance, dependencias, estimación, prioridad y métricas de éxito. La historia 2 se dividió en tres sub-historias por su tamaño. La historia 3 se apoyó en el benchmark de fichas de producto del proyecto.

---

## 6. Tickets de trabajo

> **Partes del README creadas:** sección 6 completa, con el ticket 1 (QB-12, base de datos), el ticket 2 (QB-21, backend) y el ticket 3 (QB-34, frontend) (P10). Ajuste de las dependencias (P11).

#### Prompt 10 · Tickets de trabajo

```text
Integra la sección 5 y avanza con la sección 6. Tickets de trabajo
```

**Qué generó:** tres tickets, uno por capa, cada uno con ficha, objetivo, alcance, archivos, detalle técnico, criterios de aceptación y tests:
- base de datos: tablas de pedidos y función `crear_pedido()`;
- backend: endpoint de confirmación de Payphone;
- frontend: isla "Crea tu propia caja".

Al revisar la consistencia, se agregó en la sección 3 la columna `idempotency_key`, que la API necesitaba para no duplicar pedidos.

---

## 7. Pull requests

> **Partes del README creadas:** sección 7 completa, con el flujo de revisión, la plantilla de pull request y las pull requests 1, 2 y 3, planificadas una por ticket (P11).

#### Prompt 11 · Pull requests y ajuste de los tickets

```text
Si haz el reemplazo por la descripción breve y júntalo al README. Luego escribe la parte 7
```

**Qué generó:** en la sección 6, las referencias a tickets no documentados se reemplazaron por descripciones breves de cada dependencia. Para la sección 7, como la entrega es solo documentación, se definieron el flujo de trabajo y la plantilla, y se documentaron las tres pull requests como planificadas. Cada una tiene título, rama, archivos que cambia, decisiones para el revisor, comandos para probar, y riesgos con su plan de reversión.

---

## 9. Ajustes tras la revisión de la Entrega 1

> **Partes del README modificadas:** 1.2 (alcance del MVP y prioridades), 1.3, 2.1 a 2.6, 3.1 y 3.2 (tablas de fase 2, contenido de estructura fija y modelo 3D), 4 (ejemplo sin cupón y otros endpoints), 5 (historias 2 y 3), 6 (ticket QB-21) y 7 (PR 2), además del índice y del nombre del archivo, que pasó a `README.md` (P16). P14 y P15 prepararon el trabajo sin modificar el documento.

#### Prompt 14 · Análisis imparcial del feedback

```text
[Se adjuntó el PDF con la revisión de la Entrega 1]

Tengo feedback acerca del estado del proyecto. El documento adjunto contiene observaciones y comentarios acerca del proyecto.

No quiero que modifiques ningún archivo, solo quiero que analices el contenido del feedback y me indiques qué cambios o mejoras sugiere el revisor y el impacto que tendría con el planteamiento actual del proyecto. Se lo más imparcial posible, de manera que cada oportunidad de mejora sea evaluada de forma honesta para decidir si se aceptan o se rechazan. Ordénalas de mayor a menor impacto.
```

**Qué generó:** ocho oportunidades de mejora ordenadas por impacto. Cada una incluye lo que sugiere el revisor, su impacto en el planteamiento actual, argumentos a favor y en contra, y una recomendación: aceptar, aceptar parcialmente o rechazar. No se modificó ningún archivo.

#### Prompt 15 · Sincronización con el repositorio y la carpeta local

Tres mensajes consecutivos:

```text
Antes de avanzar, puedes sincronizar desde aquí un repositorio de GitHub que contiene los mismos documentos que generamos aqui?
```

```text
Adicional al repo en GitHub, te acabo de dar acceso a la carpeta local. Cualquier cambio se escribe primero sobre estos archivos y luego hacemos push
```

```text
Haremos los cambios en esta rama nueva: feature/ajustes-feedback-entrega-1
```

**Qué generó:** se conectó el repositorio y se comprobó que la carpeta local, el clon de la sesión y GitHub estaban en el mismo commit, con archivos idénticos. Se acordó el flujo de trabajo (los cambios se escriben primero en la carpeta local y después se hace push) y se creó la rama nueva en ambas copias.

#### Prompt 16 · Decisiones sobre las mejoras

Respuesta del autor a las opciones que planteó el asistente sobre el alcance del MVP, las mejoras a aplicar y los extras:

```text
Alcance del MVP: La experiencia de usuario es lo más importante, por más que estemos en etapa MVP. El visor avanzado de productos se queda en fase 1. Todo lo demás lo podemos mover a la siguiente fase.
Mejoras a aplicar: Transferencia primero, Corregir cabos sueltos, Casos de precio compartidos
Extras: Renombrar a README.md
```

**Qué generó:**
- **Alcance:** el visor 3D se queda en la fase 1. Pasan a la fase 2 el editor por bloques (las fichas tienen estructura fija y se completan desde formularios), el código por correo y las direcciones guardadas, la importación de clientes, el staging separado y las promociones. Se mantuvieron el MFA y Turnstile.
- **Transferencia primero:** se reordenó la historia 2, y el ticket QB-21 y la PR 2 pasaron a la carga y revisión del comprobante de transferencia.
- **Cabos sueltos:** ejemplo de la API sin cupón, aprobación del pago con ticket propio, wireframes como bloqueo del ticket de frontend y tabla de otros endpoints del BFF.
- **Casos de precio compartidos:** archivo `casos-precio.json`, usado por los tests de TypeScript y de SQL.
- **Nombre del archivo:** `readme.md` pasó a `README.md`, lo que arregla el enlace desde este documento.

Se validaron los diagramas Mermaid, la especificación OpenAPI y los enlaces del índice. Luego se escribieron los cambios en la carpeta local y se subieron en el commit `127ea8a`.

---

## 10. Ajuste de alcance de la v1

> **Partes del README modificadas:** 0.3, 1.1, 1.2 (alcance de la v1, F4, F10 y F12), 1.3 (recorrido, pantallas y panel), 2.1 a 2.6, 3.1 y 3.2 (tablas y columnas de cajas marcadas como fase 2), 4 (ejemplo y esquema sin cajas), 5 (nueva historia 1 y ajustes en la historia 3), 6 (ticket QB-34 nuevo y ajustes en QB-12) y 7 (PR 3 nueva y ajustes en la PR 1), además del índice (P18). P17 sirvió para revisar el alcance antes de decidir.

#### Prompt 17 · Resumen de funcionalidades con el alcance vigente

```text
Dame un resumen de las principales funcionalidades de la aplicación con el actual alcance
```

**Qué generó:** un resumen de las funcionalidades de la v1 agrupadas en lo que ve el comprador, lo que gestiona Gaby desde el panel, la fase 2 y lo que queda fuera de alcance. No se modificó ningún archivo.

#### Prompt 18 · Ajuste de alcance de la v1

Dos mensajes consecutivos:

```text
Haremos los cambios en esta rama nueva: feature/ajustes-alcance
```

```text
Alcance para v1:
eliminar visor 3d de las páginas de producto
eliminar sección crea tu propia caja
configurador de cajas

todo esto pasa a fase 2. Toma esto en cuenta y ajusta el proyecto
```

**Qué generó:**
- **Alcance:** el visor 3D, "Crea tu propia caja" (F12) y el configurador de cajas pasaron a la fase 2. En la v1, la exploración interactiva usa una secuencia de fotos. F12 se mantiene documentada completa, marcada como fase 2.
- **Historia, ticket y PR del personalizador:** como la historia 1, el ticket de frontend (QB-34) y la PR 3 estaban dedicados a "Crea tu propia caja", se reemplazaron por el personalizador de productos (F3), que sigue en la v1 y es como compra hoy la mayoría de los clientes.
- **Base de datos y API:** el ticket QB-12 y la PR 1 dejaron de validar cajas y validan la personalización. El ejemplo de la API ya no incluye cajas y su total pasó a 4.400 centavos (3.826 de base imponible y 574 de IVA). Las tablas, columnas y valores ligados a las cajas y al visor 3D quedaron marcados como fase 2.

Se validaron los diagramas Mermaid, la especificación OpenAPI y los enlaces del índice. Luego se escribieron los cambios en la carpeta local y se subieron a la rama `feature/ajustes-alcance`.

---

## 11. Entrega 2: configuración para agentes

> **Archivos nuevos:** `AGENTS.md`, `CLAUDE.md`, `.gitignore` y `docs/convenciones.md` (P20 a P23). **Partes del README modificadas:** 1.1 (métrica de WhatsApp), 1.2 (F13 y alcance de la v1), 1.3 (aviso de consentimiento e indicadores por campaña), 2.2 (componente de analítica), 2.3, 2.4 (variables públicas de medición), 2.5 (CSP y medición con consentimiento), 2.6 (casos E2E de consentimiento), 3.1 y 3.2 (columna `pedidos.atribucion`), 4 (campo y esquema `atribucion`) y 6 (QB-12), todo en P22. P21 sirvió para revisar el borrador antes de decidir.

#### Prompt 19 · Rama de trabajo

```text
crea una nueva rama para lo que haremos hoy, se llama feature/entrega-2-ap
```

**Qué generó:** la rama `feature/entrega-2-ap`, creada desde `main` en la carpeta local del repositorio.

#### Prompt 20 · Borrador de AGENTS.md, CLAUDE.md y .gitignore

```text
Lo primero que haremos es escribir el archivo AGENTS.md, antes de escribirlo dame un borrador de máximo 40 líneas con estas secciones:
- Proyecto:
- Stack:
- Estructura prevista:
- Comandos:
- Convenciones: (nombres del dominio en español, camelCase, rutas REST bajo /api)
- Reglas: nunca leer ni modificar .env; nunca escribir credenciales en el código; ninguna funcionalidad se implementa sin una spec en docs/specs; ejecutar npm test antes de dar una tarea por terminada.
Crea también CLAUDE.md con una sola línea: @AGENTS.md
Y un .gitignore con node_modules/, .env y *.log.
Revisa que el documento tenga menos de 40 líneas y que .env esté en el .gitignore.
```

**Qué generó:** un borrador de `AGENTS.md` con las seis secciones pedidas, tomado del README (stack, estructura de carpetas, comandos y convenciones). Se crearon `CLAUDE.md`, con la línea `@AGENTS.md`, y el `.gitignore`, y se comprobó que `.env` quedara ignorado.

#### Prompt 21 · Revisión del historial frente al borrador

```text
Revisa nuevamente toda el historial del proyecto y compara contra el borrador propuesto, dime si encuentras algún hueco o algo importante que no esté registrado.
```

**Qué generó:** una lista de huecos, sin modificar ningún archivo. Entre ellos:
- **Límites de alcance:** el borrador no decía qué funcionalidades son de fase 2 y no deben implementarse.
- **Flujo de trabajo:** faltaba cómo trabajar un ticket (spec, tests primero, rama, PR) y que no se empieza una interfaz sin wireframes aprobados.
- **Reglas del dominio:** claves secretas solo en el servidor, precio calculado en el servidor, RLS en toda tabla nueva, límites de Hostinger y sin imágenes de producto generadas con IA.
- **`.gitignore`:** solo ignoraba `.env`, no sus variantes (`.env.local`, `.env.production`).
- **Medición:** la campaña de Navidad mostró que la venta real ocurre en WhatsApp, y el README no medía los contactos ni el origen de los pedidos.

Los detalles que no caben en `AGENTS.md` se propusieron para un archivo aparte, `docs/convenciones.md`.

#### Prompt 22 · Decisiones sobre los huecos

```text
2: si
11: incluye esto en la v1
```

**Qué generó:**
- **`.gitignore` ampliado:** ignora `.env` y sus variantes, salvo `.env.example`, además de las carpetas de compilación, los reportes de tests y los logs.
- **F13 · Analítica y atribución de ventas (v1):** GA4 y el píxel de Meta, cargados solo con el consentimiento del visitante (LOPDP); eventos del embudo, con el contacto por WhatsApp y el pedido creado como conversiones principales; los parámetros UTM de la visita se guardan en el pedido (`pedidos.atribucion`) y el mensaje de WhatsApp lleva una referencia de origen. Enviar las compras desde el servidor queda para la fase 2.
- **Borradores:** `AGENTS.md` ajustado a 39 líneas, con los límites de la fase 2, cómo trabajar un ticket y las reglas nuevas, y `docs/convenciones.md` con specs, calidad, base de datos, seguridad, privacidad y registro de prompts. Se definió que `npm test` incluya los tests pgTAP.

#### Prompt 23 · Versión final de AGENTS.md

```text
En agents.md quita esta línea: - GA4 y el píxel solo se cargan con consentimiento; nunca enviarles datos personales.
Todo lo demas aprobado
```

**Qué generó:** la versión final de `AGENTS.md` (38 líneas), sin la regla de analítica, que sigue documentada en el README (F13 y 2.5). Se escribieron `AGENTS.md`, `docs/convenciones.md` y este registro en la carpeta local y se subieron a la rama `feature/entrega-2-ap`.
