# Propuestas Consolidadas — Live Demo Presentación Final

**Curso:** Optimizaciones y Desempeño — Sesión 10
**Propósito:** Documento consolidado con todas las propuestas de cambio de comportamiento para la live demo (Segmento D).
**Fecha de consolidación:** 2026-06-25

> **Nota general:** Todas las propuestas son cambios quirúrgicos de comportamiento observable en la API, implementables en 2-3 minutos, en un solo archivo y sin cambios de esquema de base de datos. El código real no se pre-escribe ni se pre-stagea; cada grupo rehearsa únicamente la mecánica (ubicación del handler, build/deploy, apertura de PR). El instructor selecciona un candidato y especifica el comportamiento exacto durante la sesión.

---

## Grupo 1

**Equipo:** Gabriela Navarro, Diego Sican, Sandra Soria
**Repositorio:** `sandra381/course_project_S2_2026`
**Archivo afectado:** `infra/modules/compute/handler_api.py`
**Contexto del proyecto:** API serverless (Lambda + Python) para gestión de jobs y vendedores. Todos los handlers viven en un solo archivo Python.

---

### Candidato 1.1 — Límite configurable en `GET /jobs`

| Campo | Detalle |
|---|---|
| **Endpoint** | `GET /jobs` |
| **Handler** | `handler_api.py` → bloque `elif method == "GET" and path == "/jobs":` (línea ~269) |
| **Comportamiento actual** | El endpoint siempre devuelve un máximo fijo de resultados porque tiene un `LIMIT 20` hardcodeado directamente en la consulta SQL. No existe forma de que el cliente solicite una cantidad diferente de resultados. |
| **Cambio propuesto** | Hacer que la cantidad de elementos devueltos sea configurable desde el cliente. Se lee un query parameter de la URL y se usa ese valor como parámetro del `LIMIT` en el SQL existente, reemplazando el número fijo. Si no se envía el parámetro, se mantiene el comportamiento por defecto (20). |
| **Líneas de código** | ~2-3 |
| **Verificación** | `curl "https://<endpoint>/jobs?limit=3"` → el array `"jobs": [...]` contiene exactamente 3 elementos (o menos si hay menos de 3 jobs en total), en contraste con la llamada sin parámetro que devuelve hasta 20. |

---

### Candidato 1.2 — Bloquear doble-encolado en `POST /jobs/enqueue`

| Campo | Detalle |
|---|---|
| **Endpoint** | `POST /jobs/enqueue` |
| **Handler** | `handler_api.py` → bloque `elif method == "POST" and "/jobs/enqueue" in path:` (línea ~361) |
| **Comportamiento actual** | El endpoint acepta el mismo `job_id` las veces que sea sin revisar su estado actual — siempre responde `202 enqueued`, incluso cuando el job ya está `COMPLETADO` o `PROCESANDO`. El Lambda Worker ya protege la integridad del dato descartando mensajes duplicados, pero el cliente recibe una respuesta de éxito engañosa que no refleja la realidad. |
| **Cambio propuesto** | Validar el estado del job antes de encolarlo. Se agrega el campo `estado` al `SELECT` que ya existe en el handler y, justo después de validar que el job exista, se agrega una condición que rechaza la solicitud con `400` si el estado no es `PENDIENTE`. Así el cliente recibe feedback inmediato y honesto sobre si su solicitud fue válida. |
| **Líneas de código** | ~2-3 |
| **Verificación** | Llamar el endpoint dos veces seguidas con el mismo `job_id`: la primera llamada (job en `PENDIENTE`) devuelve `202`; la segunda llamada inmediata (job ya en `PROCESANDO`) devuelve `400` con mensaje descriptivo. |

---

### Candidato 1.3 — Promedio agregado en `GET /seller/history`

| Campo | Detalle |
|---|---|
| **Endpoint** | `GET /seller/history` |
| **Handler** | `handler_api.py` → bloque `elif method == "GET" and path == "/seller/history":` (línea ~611) |
| **Comportamiento actual** | El endpoint devuelve la lista completa de reportes individuales de un vendedor, donde cada reporte tiene su propio campo `clientes_atendidos`. Sin embargo, no incluye ningún resumen estadístico ni promedio calculado sobre esa lista — el cliente tendría que calcularlo por su cuenta. |
| **Cambio propuesto** | Calcular el promedio de `clientes_atendidos` sobre todos los reportes obtenidos y agregarlo como un nuevo campo `"promedio_clientes"` a nivel raíz de la respuesta JSON. Se incluye manejo del caso de lista vacía para evitar división por cero (retorna `0` o `null`). |
| **Líneas de código** | ~4-5 |
| **Verificación** | `curl "https://<endpoint>/seller/history?nombre=<vendedor>"` → la respuesta incluye un campo nuevo `"promedio_clientes"` con el valor numérico del promedio, junto con la lista de reportes existente. |

---
---

## Grupo 2

**Equipo:** (no especificado en documento)
**Archivo afectado:** `src/index.py`
**Contexto del proyecto:** API serverless (Lambda + Python) para gestión de reservas. Usa DynamoDB para almacenamiento y S3 para archivos procesados. El handler principal maneja todas las rutas y un consumer asíncrono procesa mensajes de SQS.

---

### Candidato 2.1 — Filtrar reservas por estado

| Campo | Detalle |
|---|---|
| **Endpoint** | `GET /reservations` |
| **Handler** | `src/index.py` → función `handler()` → bloque `route_key == "GET /reservations"` |
| **Comportamiento actual** | El endpoint hace un scan de DynamoDB con un límite de 20 registros y devuelve todas las reservas encontradas sin ningún tipo de filtro. No importa si las reservas están confirmadas, pendientes o canceladas — todas se mezclan en la respuesta. |
| **Cambio propuesto** | Implementar un query parameter `?status=` que permita filtrar las reservas por su estado. Al recibir el parámetro, se agrega una condición de filtro al scan de DynamoDB (FilterExpression) para que solo devuelva reservas cuyo campo `estado` coincida con el valor solicitado. Sin el parámetro, el comportamiento actual se mantiene intacto. |
| **Líneas de código** | ~5 |
| **Verificación** | `curl "https://<endpoint>/reservations?status=confirmed"` → solo aparecen reservas con `"estado": "confirmed"` en la respuesta. |

---

### Candidato 2.2 — Enriquecer objeto del async consumer

| Campo | Detalle |
|---|---|
| **Endpoint** | `POST /reservations/enqueue` (producer) + SQS → Lambda consumer |
| **Handler** | `src/index.py` → función `async_consumer()` |
| **Comportamiento actual** | El consumer asíncrono recibe mensajes de SQS y los escribe en S3 como JSON tal cual vienen, sin agregar ningún tipo de metadata de procesamiento. No hay forma de saber cuándo fue procesado un mensaje con solo mirar el objeto en S3. |
| **Cambio propuesto** | Enriquecer el objeto JSON antes de escribirlo a S3, agregando un campo `"processed_at"` con un timestamp ISO 8601 que indica el momento exacto en que el consumer procesó el mensaje. Esto permite auditoría y trazabilidad del procesamiento asíncrono. |
| **Líneas de código** | ~1 |
| **Verificación** | `curl -X POST "https://<endpoint>/reservations/enqueue"` → esperar unos segundos → inspeccionar el objeto resultante en S3 y confirmar que contiene el campo `"processed_at"` con un timestamp válido. |

---

### Candidato 2.3 — Health check combinado

| Campo | Detalle |
|---|---|
| **Endpoint** | `GET /` |
| **Handler** | `src/index.py` → función `handler()` → bloque `route_key == "GET /"` |
| **Comportamiento actual** | El endpoint raíz retorna `{"status": "ok"}` de forma estática sin verificar si las dependencias del sistema (DynamoDB, S3) están realmente alcanzables. Puede reportar "ok" incluso cuando la base de datos está caída. |
| **Cambio propuesto** | Convertir el health check en una verificación real de dependencias. Se intenta acceder a DynamoDB (verificando `table_status`) y a S3 (ejecutando `head_bucket`). Si ambos responden correctamente se retorna HTTP `200` con detalle por servicio; si alguno falla se retorna HTTP `503` (Service Unavailable) indicando qué dependencia está inaccesible. |
| **Líneas de código** | ~10 |
| **Verificación** | `curl "https://<endpoint>/"` → `{"status":"ok","dynamodb":"reachable","s3":"reachable"}` con código 200. Si algún servicio estuviera caído: código 503 con el campo correspondiente en "unreachable". |

---
---

## Grupo 3

**Equipo:** (no especificado en documento)
**Stack:** Lambda + zip (Node.js). Pipeline CD: `terraform-apply.yml` (empaqueta código + aplica `aws_lambda_function`)
**Archivo afectado:** `infra/modules/compute/src/index.js`
**Contexto del proyecto:** Sistema de tickets para soporte interno (TickeT). Tiene roles de colaborador y agente. Los tickets tienen prioridades (alta/media/baja), SLAs con deadline, y se gestionan a través de una cola. El frontend es una SPA que consume la API.

---

### Candidato 3.1 — Ordenamiento por prioridad en `GET /tickets/me`

| Campo | Detalle |
|---|---|
| **Endpoint** | `GET /tickets/me` |
| **Handler** | `index.js` → función `handleListMyTickets` (línea 488) |
| **Comportamiento actual** | El endpoint devuelve los tickets del colaborador en el orden cronológico que provee el GSI1 de DynamoDB (`ScanIndexForward: false` → más recientes primero). Las prioridades (alta, media, baja) aparecen mezcladas sin orden lógico. El frontend agrupa por status (activos, vencidos, cerrados) pero dentro de cada grupo mantiene el orden del backend — es decir, prioridades intercaladas. |
| **Cambio propuesto** | Aplicar un sort estable por prioridad en el backend antes de retornar los resultados. Se define un mapa de pesos `{alta: 0, media: 1, baja: 2}` y se ejecuta `.sort((a,b) => weight[a.prioridad] - weight[b.prioridad])` sobre el array `enriched`. Como el `Array.prototype.sort` de JS es estable desde ES2019, cuando el frontend aplique su sort por status, el orden por prioridad se preserva dentro de cada bloque. Resultado visual: en `/mis-tickets` los tickets rojos (alta) quedan arriba, amarillos (media) en medio, y verdes (baja) al final dentro de cada sección — sin cambiar ni una línea del frontend. |
| **Líneas de código** | ~5 |
| **Verificación** | Pre-deploy: `curl .../tickets/me \| jq '.items \| map(.prioridad)'` → `["media","alta","baja","alta","media","baja"]` (mezclado). Post-deploy: → `["alta","alta","media","media","baja","baja"]` (ordenado). Visual: refrescar la página y ver que los tags de color se agrupan correctamente. |

---

### Candidato 3.2 — Campo derivado `sla_remaining_min`

| Campo | Detalle |
|---|---|
| **Endpoint** | `GET /tickets/me` y `GET /tickets/queue` |
| **Handler** | `index.js` → `handleListMyTickets` (línea 488) y `handleQueue` (línea 531) |
| **Comportamiento actual** | Cada ticket incluye `fecha_limite` (timestamp ISO 8601) y `sla_etiqueta` ("1 hora", "4 horas", "1 día" según prioridad). Sin embargo, calcular cuántos minutos faltan para que venza el SLA queda completamente del lado del frontend. No hay un valor centralizado y consistente calculado en el servidor. |
| **Cambio propuesto** | Agregar un campo nuevo `sla_remaining_min` (tipo number) a cada ticket en la respuesta, calculado on-read como `Math.round((Date.parse(fecha_limite) - Date.now()) / 60000)`. Valor positivo = minutos restantes; valor negativo = minutos desde que venció el SLA (ej: -15 significa "venció hace 15 min"). Se implementa como un helper `withSlaRemaining = (t) => ({...t, sla_remaining_min: ...})` aplicado con `.map()` a cada array antes del return. Como se calcula dinámicamente, llamar al mismo endpoint segundos después muestra un valor decreciente, confirmando que no es caché. Se aplica en ambos handlers por separado (no existe mapper común). |
| **Líneas de código** | ~6 |
| **Verificación** | Pre-deploy: `jq '.items[0].sla_remaining_min'` → `null`. Post-deploy: → `47` (minutos restantes). Re-correr 1 min después → `46` (confirma cálculo dinámico). En `/tickets/queue`: tickets vencidos muestran valores negativos. |

---

### Candidato 3.3 — Validación de longitud de `title` en `POST /tickets`

| Campo | Detalle |
|---|---|
| **Endpoint** | `POST /tickets` |
| **Handler** | `index.js` → función `validateCreateTicketBody` (línea 196) |
| **Comportamiento actual** | La validación existente solo verifica que `title` sea un string no-vacío después de `trim()` (usa el helper `requireNonEmptyString`). Strings de 1 caracter, 200 caracteres o incluso 10,000 caracteres se persisten sin problema. El frontend ya valida 5-120 caracteres con Zod (`schema.ts`, líneas 28-32), pero la API directa no tiene ese guardrail — cualquier cliente que llame la API directamente (curl, Postman, otro servicio) puede crear tickets con títulos absurdamente cortos o largos. |
| **Cambio propuesto** | Agregar validación de longitud en el backend: rechazar si `title.trim().length < 5` o `> 120` con HTTP `400` y body `{ error: "invalid payload", details: ["\"title\" must be between 5 and 120 characters"] }`. Se reutiliza el helper `badRequest(message, details)` existente (línea 127) para mantener el shape uniforme del resto de errores 4xx del archivo. Se agrega justo después del `requireNonEmptyString("title", body)` existente y antes de las validaciones de `category`, `area`, `priority`. Bordes válidos (exactamente 5 o 120 chars) siguen retornando `201 Created`. |
| **Líneas de código** | ~5 |
| **Verificación** | `curl -X POST .../tickets -d '{"title":"ab",...}'` → `400 {"error":"invalid payload","details":["\"title\" must be between 5 and 120 characters"]}`. Con título `"problema impresora"` → `201` normal. Valores válidos para otros campos: `category ∈ {incidente, solicitud, mejora}`, `area ∈ {RRHH, IT, Legal, Finanzas}`, `priority ∈ {alta, media, baja}`. |

---
---

## Grupo 5

**Equipo:** Sistema de Reserva de Parqueos
**Stack:** Node.js con Express, validación con Zod, PostgreSQL, S3 para almacenamiento de objetos
**Prefijo de rutas:** `/api` (configurado en `app.ts`)
**Contexto del proyecto:** Sistema de reserva de espacios de parqueo con roles de usuario y admin. Las reservas tienen un `confirm_deadline` de ~1 minuto. El backend está modularizado en `backend/src/modules/` con archivos de rutas separados por dominio. Ya existe un patrón de validación con Zod y un helper `badRequest()`.

---

### Candidato 5.1 — Campo derivado de tiempo en detalle de reserva

| Campo | Detalle |
|---|---|
| **Endpoint** | `GET /api/reservations/:id` |
| **Handler** | `reservations.routes.ts` → `reservationsRouter.get('/:id', ...)` |
| **Comportamiento actual** | El endpoint devuelve los campos crudos de la reserva (incluyendo `status` y `confirm_deadline`) junto con datos enriquecidos de `space` y `vehicle`. No expone ningún valor derivado del tiempo — el cliente tiene que calcular por su cuenta si la reserva está por vencer, cuánto tiempo le queda, o cuánto tiempo ha pasado desde que se creó. |
| **Cambio propuesto** | Agregar un campo calculado en el servidor a partir de columnas existentes. Ejemplos posibles: segundos restantes hasta `confirm_deadline`, un booleano `is_expired` que indique si ya venció, o la antigüedad de la reserva en segundos. Como el `confirm_deadline` se fija a ~1 minuto, el valor cambia visiblemente entre llamadas sucesivas, demostrando que es un cálculo dinámico y no un valor estático. El campo es aditivo: no rompe clientes existentes que ignoran campos desconocidos. |
| **Líneas de código** | Pocas líneas |
| **Verificación** | `curl -H "Authorization: Bearer $TOKEN" $INGRESS/api/reservations/<id>` → observar nuevo campo en JSON. Repetir la llamada un par de veces y ver cómo el valor cambia con el tiempo. |

---

### Candidato 5.2 — Filtro por query parameter en "Mis reservas"

| Campo | Detalle |
|---|---|
| **Endpoint** | `GET /api/me/reservations` |
| **Handler** | `me.routes.ts` → `meRouter.get('/reservations', ...)` |
| **Comportamiento actual** | El endpoint devuelve todas las reservas del usuario autenticado, ordenadas por fecha descendente. No acepta ningún parámetro de filtro — siempre devuelve el set completo sin posibilidad de acotar los resultados. Si un usuario tiene 50 reservas (activas, canceladas, confirmadas), todas se devuelven mezcladas. |
| **Cambio propuesto** | Aceptar un query parameter (por ejemplo `?status=cancelada` o un rango `?from=2026-01-01&to=2026-06-30`) y limitar las filas devueltas a las que cumplen el filtro, ejerciendo un `WHERE` real contra la base de datos PostgreSQL. Se agrega un esquema Zod para validar el query param y una condición `where` adicional a la consulta existente. El módulo admin ya usa exactamente este patrón, así que el equipo tiene referencia cercana dentro de su propio código. |
| **Líneas de código** | Pocas líneas |
| **Verificación** | Comparar `curl ".../api/me/reservations"` (sin filtro, devuelve todas) contra `curl ".../api/me/reservations?status=cancelada"` (con filtro). El conteo baja y todas las filas devueltas tienen `status: "cancelada"`. |

---

### Candidato 5.3 — Validación semántica en `POST /reservar`

| Campo | Detalle |
|---|---|
| **Endpoint** | `POST /api/reservar` |
| **Handler** | `reservations.routes.ts` → `reservarRouter.post('/', ...)` |
| **Comportamiento actual** | El endpoint valida que `reservation_date` tenga el formato correcto `YYYY-MM-DD`, pero acepta cualquier fecha semánticamente inválida — incluyendo fechas en el pasado. Un usuario puede "reservar" un parqueo para ayer y el sistema lo acepta sin objeción, creando un registro sin sentido. |
| **Cambio propuesto** | Agregar una validación semántica que rechace fechas anteriores a hoy devolviendo HTTP `400` con un cuerpo JSON descriptivo (ej: `{"error": "reservation_date must be today or in the future"}`). Se implementa como un guard que retorna `badRequest(...)` antes del `INSERT` — el helper `badRequest` y el middleware `validate` ya existen en el proyecto. Fechas válidas (hoy o futuras) siguen devolviendo `201 Created` sin cambios. |
| **Líneas de código** | Pocas líneas |
| **Verificación** | `curl -X POST .../api/reservar` con `reservation_date: "2020-01-01"` → HTTP `400` con mensaje descriptivo. Con `reservation_date: "2026-12-25"` → `201` normal. |

---

### Candidato 5.4 — Límite/paginación en historial admin

| Campo | Detalle |
|---|---|
| **Endpoint** | `GET /api/admin/reservations` |
| **Handler** | `admin.routes.ts` → `adminRouter.get('/reservations', ...)` |
| **Comportamiento actual** | El endpoint devuelve todas las filas que cumplen los filtros existentes, ordenadas por `reservation_date` descendente, sin ninguna cota de tamaño. Con suficientes reservas en el sistema, la respuesta puede crecer indefinidamente, impactando performance y experiencia del admin. |
| **Cambio propuesto** | Agregar un query parameter `limit` (y opcionalmente `offset` para paginación real, o un toggle `sort=asc/desc` para cambiar el orden) que controle cuántos registros se devuelven. Se agrega el parámetro al esquema Zod de query y un `.limit()` a la consulta existente de PostgreSQL. El valor por defecto (sin parámetro) puede mantenerse como "todos" para no romper compatibilidad, o definirse un default razonable. |
| **Líneas de código** | Pocas líneas |
| **Verificación** | `curl ".../api/admin/reservations?limit=5"` → máximo 5 filas. Comparar con respuesta sin `limit` (más filas). Para orden: comparar primer elemento con `?sort=asc` vs `?sort=desc`. |

---

### Candidato 5.5 — Endpoint de estado con verificación de DB y S3

| Campo | Detalle |
|---|---|
| **Endpoint** | `GET /status` (nuevo) |
| **Handler** | `health.routes.ts` (nuevo handler, reutilizando `pool` de `db/index.ts` y cliente S3 de `lib/s3.ts`) |
| **Comportamiento actual** | El sistema tiene `GET /health` que retorna `{"status":"ok"}` sin verificar nada real, y `GET /ready` que solo verifica la base de datos con `SELECT 1`. Ningún endpoint verifica el almacenamiento de objetos (S3). Si el bucket está inaccesible, el sistema reporta estar sano aunque las operaciones de archivos van a fallar. |
| **Cambio propuesto** | Crear un nuevo endpoint `GET /status` (o `/health/deep`) que verifique ambas dependencias: DB con `SELECT 1` y S3 con un `HeadBucket`. Retorna una respuesta estructurada con el estado individual de cada dependencia y un código HTTP acorde: `200` si todo está sano, `503` (Service Unavailable) si alguno falla. Este es el candidato más grande del grupo (~15-25 líneas) pero sigue siendo un feature aislado que no toca lógica de negocio existente. |
| **Líneas de código** | ~15-25 |
| **Verificación** | `curl $INGRESS/status` → `{"db":"ok","storage":"ok","status":"ok"}` con HTTP 200. Si algún servicio falla → HTTP 503 con el campo correspondiente marcando el error. |

---
---

## Grupo 7

**Equipo:** Pablo Pineda, Christian Martínez
**Proyecto:** TicketResolve
**Stack:** Lambda (Python), DynamoDB para almacenamiento, S3 para adjuntos, pipeline CD con Terraform
**Track:** VPC-required (AWS, `us-east-1`)
**Archivos afectados:** `Dev/src/api_tickets/service.py`, `Dev/src/api_tickets/lambda_function.py`
**Contexto del proyecto:** Sistema de gestión de tickets/incidentes con dashboard, asignación de agentes, SLAs por severidad, comentarios y adjuntos. La API está en `Dev/src/api_tickets/`. El pipeline empaqueta la Lambda con `scripts/package_lambdas.sh` y un cambio en `Dev/src/**` dispara `terraform-apply.yml`. Tres checks requeridos: `terraform fmt`, `terraform validate`, `terraform plan`. Staging se promueve por `workflow_dispatch` con gate de revisor.

---

### Candidato 7.1 — Campo derivado en detalle del ticket

| Campo | Detalle |
|---|---|
| **Endpoint** | `GET /api/v1/incidents/{id}` |
| **Handler** | `service.py` → función `get_ticket()` (bloque que ensambla y devuelve `meta`) |
| **Comportamiento actual** | El endpoint devuelve `{meta, events[], comments[], attachments[]}`. El objeto `meta` contiene los datos principales del ticket pero no incluye ningún conteo derivado ni estado calculado de un vistazo — para saber cuántos comentarios tiene un ticket, el cliente tendría que contar el array `comments` manualmente; para saber el estado del SLA, tendría que comparar `sla_deadline` contra la hora actual. |
| **Cambio propuesto** | Agregar un campo calculado al objeto `meta` derivado de datos que el handler ya tiene ensamblados en memoria. La variante más simple: `comment_count = len(comments)` — la lista de comentarios ya está construida, solo falta contarla y exponerla. Alternativa más rica: `sla_status` ("ON_TRACK" / "BREACHED") comparando `sla_deadline` contra `datetime.utcnow()`. Es puramente aditivo: no modifica ni elimina campos existentes del response. |
| **Líneas de código** | ~1-2 |
| **Verificación** | Pre-deploy: `curl .../api/v1/incidents/<id> \| jq '.meta.comment_count'` → `null` (campo no existe). Post-deploy: → número entero (ej: `3`). Contrastar ambos para demostrar el antes/después. |

---

### Candidato 7.2 — Parámetro de consulta en listado del dashboard

| Campo | Detalle |
|---|---|
| **Endpoint** | `GET /api/v1/incidents` |
| **Handler** | `lambda_function.py` (parseo de query con `get_query_params`) → `service.py` → `list_dashboard()` |
| **Comportamiento actual** | El dashboard acepta los parámetros `?assignee=` y `?status=` y devuelve `{items: [...]}` ordenado ascendentemente por SLA. No existe forma de limitar la cantidad de resultados devueltos, filtrar por severidad (P1/P2/P3/P4), ni invertir el orden. Si hay 100 tickets, se devuelven los 100 sin importar qué tan grande sea la respuesta. |
| **Cambio propuesto** | Leer un parámetro nuevo del query string y aplicarlo al conjunto de resultados antes de devolver. Opciones: `?limit=N` trunca `items` a los primeros N elementos; `?severity=P1` filtra para mostrar solo tickets de severidad P1; `?sort=desc` invierte el orden por SLA. Se parsea y valida el parámetro nuevo, y se aplica un slice, filter u order reversal al array de resultados. |
| **Líneas de código** | Pocas líneas |
| **Verificación** | `curl ".../api/v1/incidents?limit=1" \| jq '.items \| length'` → devuelve `1`. Sin parámetro → devuelve todos. Para severity: verificar que todos los items devueltos tengan la severidad solicitada. Para sort: verificar que el primer elemento cambia entre `?sort=asc` y `?sort=desc`. |

---

### Candidato 7.3 — Validación de entrada con HTTP 400

| Campo | Detalle |
|---|---|
| **Endpoint** | `POST /api/v1/incidents` o `POST /api/v1/incidents/{id}/comments` |
| **Handler** | `service.py` → `create_ticket()` o `add_comment()` |
| **Comportamiento actual** | Los endpoints de escritura validan sus campos requeridos existentes (`title`, `service`, `description` para tickets) y lanzan `ValidationError` → `400` si faltan. Sin embargo, no hay validaciones de contenido como longitud mínima, longitud máxima, ni conjuntos permitidos para campos que sí son requeridos. Un ticket con título de 1 caracter o una descripción vacía de un solo espacio pasan la validación actual. |
| **Cambio propuesto** | Agregar una nueva regla de validación semántica — por ejemplo: exigir longitud mínima en `title` (≥5 chars), limitar longitud máxima de `description`, o restringir `service` a un conjunto permitido. Cuando se viola la regla, se lanza `raise models.ValidationError("mensaje descriptivo")` que la infraestructura existente en `lambda_function.py` traduce automáticamente a HTTP `400`. Payloads válidos siguen retornando `201 Created`. **Nota importante:** la regla debe ser compatible con los payloads del smoke test del CD (`scripts/smoke_test.sh`) para que el `smoke-test-dev` posterior al merge siga verde. |
| **Líneas de código** | Pocas líneas |
| **Verificación** | `curl -X POST .../api/v1/incidents -d '<payload que viola la regla>'` → `400` con mensaje descriptivo. Mismo endpoint con payload válido → `201`. Mostrar ambos para demostrar el contraste. |

---
---

## Resumen General

| Grupo | # Candidatos | Stack | Archivo(s) principal(es) | Pipeline CD |
|---|---|---|---|---|
| **Grupo 1** | 3 | Python (Lambda) | `infra/modules/compute/handler_api.py` | No especificado |
| **Grupo 2** | 3 | Python (Lambda + SQS) | `src/index.py` | No especificado |
| **Grupo 3** | 3 | Node.js (Lambda) | `infra/modules/compute/src/index.js` | `terraform-apply.yml` |
| **Grupo 5** | 5 | Node.js (Express + PostgreSQL) | Múltiples en `backend/src/modules/` | `terraform-apply.yml` |
| **Grupo 7** | 3 | Python (Lambda + DynamoDB) | `Dev/src/api_tickets/service.py` | `terraform-apply.yml` + smoke test |

**Total de propuestas:** 17 candidatos

---

### Patrones comunes entre grupos

| Patrón de cambio | Descripción | Grupos |
|---|---|---|
| **Query param de filtrado/límite** | Agregar parámetro a un GET existente para limitar o filtrar resultados | 1, 2, 3, 5, 7 |
| **Campo derivado/computado** | Calcular un valor nuevo en el servidor a partir de datos existentes y agregarlo al response | 1, 3, 5, 7 |
| **Validación de entrada → HTTP 400** | Agregar regla de validación que rechaza inputs inválidos con error descriptivo | 1, 3, 5, 7 |
| **Health check / endpoint de estado** | Verificar conectividad real a dependencias (DB, S3) y reportar estado honesto | 2, 5 |
| **Enriquecimiento de datos** | Agregar metadata de procesamiento (timestamps, conteos) a objetos existentes | 2, 3 |

### Características compartidas de todas las propuestas

- Cambio quirúrgico en un solo archivo (salvo Grupo 5 candidato 5 que toca 2)
- Sin cambios de esquema de base de datos
- Implementables en 2-3 minutos
- Observable vía `curl` con contraste claro antes/después
- Ejercitan lógica real de la aplicación (no no-ops ni valores hardcodeados)
- Desplegables por el pipeline CD completo del equipo
