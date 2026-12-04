# Ejercicio guiado 01: notas privadas del entrenador

> Ejercicio de aprendizaje. Lo construís vos, de punta a punta; los agentes de Claude Code te orientan y revisan, pero **no escriben la funcionalidad**.
> Preparado el 04/12/2026 sobre la rama `chore/initial-structure` (commit `ae259a5`). Las rutas `archivo:línea` corresponden a ese commit; si el código cambió, pedile a `explorer` que las vuelva a ubicar.

## Índice

1. [Objetivo y qué vas a aprender](#1-objetivo-y-qué-vas-a-aprender)
2. [Mapa de la arquitectura para esta funcionalidad](#2-mapa-de-la-arquitectura-para-esta-funcionalidad)
3. [Estado de partida](#3-estado-de-partida)
4. [Decisiones y excepciones aprobadas](#4-decisiones-y-excepciones-aprobadas)
5. [Etapa 0: prerrequisitos](#5-etapa-0-prerrequisitos)
6. [Etapa 1: la funcionalidad](#6-etapa-1-la-funcionalidad)
7. [Cierre](#7-cierre)
8. [Glosario](#8-glosario)
9. [Pendientes de decisión](#9-pendientes-de-decisión)

---

## 1. Objetivo y qué vas a aprender

**Funcionalidad.** Un entrenador escribe notas privadas sobre uno de sus alumnos (texto y fecha de creación) y ve la lista de sus notas sobre ese alumno, de la más nueva a la más vieja. Solo el entrenador que las escribió puede verlas: ni el alumno, ni otro entrenador, ni el módulo Admin. En Angular, una sección "Notas" en la ficha del alumno, con la lista y un formulario para agregar.

**Fuera del alcance:** editar o borrar notas, adjuntos y búsqueda.

**Conceptos que recorrés:**

- [ ] Monolito modular en un solo proyecto y comunicación entre módulos solo por `Contracts` (ADR-004).
- [ ] Minimal APIs con un archivo por caso de uso (`Request`, `Response`, `Handler`, `Map`) (ADR-002).
- [ ] EF Core con filtros globales nombrados (`DataScope`) y claves foráneas compuestas con `coach_id` (ADR-008).
- [ ] Migraciones code-first, compatibles hacia atrás (*expand/contract*).
- [ ] Autorización: políticas por rol, verificación del recurso concreto, 404 para lo ajeno y matriz de autorización.
- [ ] Errores como `ProblemDetails` con `code`.
- [ ] Tests de integración contra PostgreSQL real con Testcontainers.
- [ ] Contrato OpenAPI generado en el build y versionado.
- [ ] Angular 22 con cookie de sesión, XSRF, `httpResource`, Signal Forms, Material y rutas por rol.

---

## 2. Mapa de la arquitectura para esta funcionalidad

Recorrido de `POST /api/coach/athletes/{coachAthleteId}/notes`:

```mermaid
flowchart LR
    A["Angular<br/>athlete-notes + coach-api"] -->|"cookie __Host-cp.session<br/>+ cabecera X-XSRF-TOKEN"| B["Grupo /api<br/>autenticación + filtro antiforgery"]
    B --> C["Grupo /api/coach<br/>política Coach"]
    C --> D["Endpoint<br/>AddCoachAthleteNote.Map"]
    D --> E["Handler<br/>verifica relación propia y activa"]
    E --> F["AppDbContext<br/>filtro DataScope"]
    F --> G[("PostgreSQL 18<br/>esquema coaching")]
    G --> F
    F --> E
    E --> H["TypedResults<br/>201 o ProblemDetails"]
    H --> A
```

| Caja | Carpeta o archivo del repositorio |
|---|---|
| Angular (componente y servicio) | `web/src/app/features/coach/` (lo creás vos), `web/src/app/core/` |
| Cookie y XSRF en el cliente | [web/src/app/app.config.ts:22-26](../../web/src/app/app.config.ts#L22-L26), [web/src/app/core/api/antiforgery.ts](../../web/src/app/core/api/antiforgery.ts) |
| Cookie de sesión y políticas | [src/RunFitPlatform.Api/Shared/Security/SecurityServiceCollectionExtensions.cs](../../src/RunFitPlatform.Api/Shared/Security/SecurityServiceCollectionExtensions.cs) (cookie l.14 y 83-104, políticas l.128-133) |
| Grupo `/api` y filtro antiforgery | [src/RunFitPlatform.Api/Shared/Web/ApiRouteGroups.cs:20-31](../../src/RunFitPlatform.Api/Shared/Web/ApiRouteGroups.cs#L20-L31), [Shared/Web/AntiforgeryValidationFilter.cs:10-31](../../src/RunFitPlatform.Api/Shared/Web/AntiforgeryValidationFilter.cs#L10-L31) |
| Endpoint y handler | `src/RunFitPlatform.Api/Modules/Coaching/Features/Notes/` (lo creás vos) |
| Registro del módulo | [src/RunFitPlatform.Api/Modules/Coaching/CoachingModule.cs](../../src/RunFitPlatform.Api/Modules/Coaching/CoachingModule.cs), encadenado en [Program.cs:66-73](../../src/RunFitPlatform.Api/Program.cs#L66-L73) |
| `AppDbContext` y filtros | [src/RunFitPlatform.Api/Shared/Persistence/AppDbContext.cs](../../src/RunFitPlatform.Api/Shared/Persistence/AppDbContext.cs), [Shared/Persistence/QueryFilters.cs](../../src/RunFitPlatform.Api/Shared/Persistence/QueryFilters.cs), [Shared/Security/DataScope.cs](../../src/RunFitPlatform.Api/Shared/Security/DataScope.cs) |
| Entidades y configuración EF | `Modules/Coaching/Domain/` y `Modules/Coaching/Persistence/` (los creás vos) |
| Migraciones | [src/RunFitPlatform.Api/Persistence/Migrations/](../../src/RunFitPlatform.Api/Persistence/Migrations/) |
| `ProblemDetails` y códigos | [Shared/Web/ErrorCodes.cs](../../src/RunFitPlatform.Api/Shared/Web/ErrorCodes.cs), [Shared/Web/WebServiceCollectionExtensions.cs:21 y 46-56](../../src/RunFitPlatform.Api/Shared/Web/WebServiceCollectionExtensions.cs) |
| Contrato | [src/RunFitPlatform.Api/openapi/v1.json](../../src/RunFitPlatform.Api/openapi/v1.json) |
| Tests | [tests/RunFitPlatform.Api.UnitTests/](../../tests/RunFitPlatform.Api.UnitTests/), [tests/RunFitPlatform.Api.IntegrationTests/](../../tests/RunFitPlatform.Api.IntegrationTests/) |

---

## 3. Estado de partida

Relevado el 04/12/2026 con `explorer` y `test-runner`.

### Qué existe

| Área | Qué hay | Dónde |
|---|---|---|
| Arranque | Registro de opciones, persistencia, seguridad, web, email y los 7 módulos; grupos de rutas; health; OpenAPI y Scalar solo en Development | [Program.cs:43-77](../../src/RunFitPlatform.Api/Program.cs#L43-L77) |
| Identity | `AppUser : IdentityUser<Guid>` con `DisplayName`, `IsDisabled`, `LastSeenAt`; roles `Coach`, `Athlete`, `PlatformAdmin` sembrados | [Shared/Security/AppUser.cs:10](../../src/RunFitPlatform.Api/Shared/Security/AppUser.cs#L10), [Shared/Security/Roles.cs](../../src/RunFitPlatform.Api/Shared/Security/Roles.cs), [Modules/Accounts/Persistence/IdentityConfiguration.cs:26-31](../../src/RunFitPlatform.Api/Modules/Accounts/Persistence/IdentityConfiguration.cs#L26-L31) |
| Cookie | `__Host-cp.session`, 401/403 sin redirección, `RequireConfirmedEmail = true` | [SecurityServiceCollectionExtensions.cs:14, 69, 83-104](../../src/RunFitPlatform.Api/Shared/Security/SecurityServiceCollectionExtensions.cs) |
| Antiforgery | Cookie `__Host-cp.af`, cabecera `X-XSRF-TOKEN`, filtro en todo `/api` | [SecurityServiceCollectionExtensions.cs:15-16](../../src/RunFitPlatform.Api/Shared/Security/SecurityServiceCollectionExtensions.cs#L15-L16), [ApiRouteGroups.cs:21](../../src/RunFitPlatform.Api/Shared/Web/ApiRouteGroups.cs#L21) |
| Único endpoint | `GET /api/auth/antiforgery` (anónimo) | [Modules/Accounts/Features/Antiforgery/GetAntiforgeryToken.cs:11-34](../../src/RunFitPlatform.Api/Modules/Accounts/Features/Antiforgery/GetAntiforgeryToken.cs#L11-L34), registrado en [AccountsModule.cs:17](../../src/RunFitPlatform.Api/Modules/Accounts/AccountsModule.cs#L17) |
| Rate limiting | Políticas `login`, `password-recovery`, `invitation-acceptance`, `admin` | [WebServiceCollectionExtensions.cs:58-82](../../src/RunFitPlatform.Api/Shared/Web/WebServiceCollectionExtensions.cs#L58-L82), [RateLimitingOptions.cs](../../src/RunFitPlatform.Api/Shared/Web/RateLimitingOptions.cs) |
| `IDataScope` | Resuelve `UserId`, `CoachId`, `AthleteId`, `IsPlatformAdmin` por petición | [Shared/Security/DataScope.cs:13-55](../../src/RunFitPlatform.Api/Shared/Security/DataScope.cs#L13-L55) |
| Filtros nombrados | Solo las constantes `DataScope` y `NotArchived` | [Shared/Persistence/QueryFilters.cs:10-11](../../src/RunFitPlatform.Api/Shared/Persistence/QueryFilters.cs#L10-L11) |
| Esquemas | Constantes `identity`, `coaching`, `planning`, `training_log`, `billing`, `admin` | [Shared/Persistence/Schemas.cs:6-11](../../src/RunFitPlatform.Api/Shared/Persistence/Schemas.cs#L6-L11) |
| Códigos de error | `validation.failed`, `resource.not_found`, `auth.antiforgery_invalid`, etc. | [Shared/Web/ErrorCodes.cs:12-40](../../src/RunFitPlatform.Api/Shared/Web/ErrorCodes.cs#L12-L40) |
| Migraciones | Una sola: `20261105225033_InitialIdentity` (esquema `identity`) | [Persistence/Migrations/20261105225033_InitialIdentity.cs](../../src/RunFitPlatform.Api/Persistence/Migrations/20261105225033_InitialIdentity.cs) |
| Contrato | Solo `/api/auth/antiforgery` | [openapi/v1.json:7-20](../../src/RunFitPlatform.Api/openapi/v1.json#L7-L20) |
| Tests de arquitectura | Dependencias entre módulos, `Contracts`, Admin sin salud, `Domain` sin ASP.NET/EF, `Shared` sin módulos, sin ciclos | [UnitTests/Architecture/ModuleRulesTests.cs:59-135](../../tests/RunFitPlatform.Api.UnitTests/Architecture/ModuleRulesTests.cs#L59-L135) |
| Reglas de persistencia | Sin navegaciones entre módulos, todo con esquema, sin `IgnoreQueryFilters()` sin nombre, lista de excepciones de `DataScope` vacía | [UnitTests/Architecture/PersistenceRulesTests.cs:17-68](../../tests/RunFitPlatform.Api.UnitTests/Architecture/PersistenceRulesTests.cs#L17-L68) |
| Matriz de autorización | Enum de 6 actores, pero solo filas y casos de anónimo | [IntegrationTests/Authorization/AuthorizationMatrixTests.cs:20-112](../../tests/RunFitPlatform.Api.IntegrationTests/Authorization/AuthorizationMatrixTests.cs#L20-L112) |
| Fixture | Contenedor `postgres:18.6`, `MigrateAsync`, cliente con cookies y sin redirecciones, email en memoria | [IntegrationTests/Infrastructure/ApiFixture.cs:20-74](../../tests/RunFitPlatform.Api.IntegrationTests/Infrastructure/ApiFixture.cs#L20-L74) |
| Angular | `withXsrfConfiguration`, carga del token al iniciar, rutas por rol con carga diferida, mapeo de códigos de error | [app.config.ts:20-27](../../web/src/app/app.config.ts#L20-L27), [app.routes.ts:9-28](../../web/src/app/app.routes.ts#L9-L28), [core/errors/error-messages.ts](../../web/src/app/core/errors/error-messages.ts) |
| Aislamiento de features | ESLint prohíbe importar entre `features/*` | [web/eslint.config.js:8-29](../../web/eslint.config.js#L8-L29) |

### Qué no existe todavía

- Entidades de entrenador, alumno y relación: no hay `coach_profiles`, `athlete_profiles` ni `coach_athletes`. Coaching es solo [CoachingModule.cs](../../src/RunFitPlatform.Api/Modules/Coaching/CoachingModule.cs) vacío.
- Login, logout, `GET /api/auth/me`, invitaciones y el comando `admin create` ([Shared/Cli/CliCommands.cs:5](../../src/RunFitPlatform.Api/Shared/Cli/CliCommands.cs#L5) lo anuncia para el Hito 1).
- Ningún `HasQueryFilter`: `AppDbContext.DataScope` ([AppDbContext.cs:17](../../src/RunFitPlatform.Api/Shared/Persistence/AppDbContext.cs#L17)) no se usa y `IDataScope` no tiene `CoachAthleteIds`.
- Helpers de test para crear usuarios, loguearse o mandar XSRF.
- Guards de rol, pantalla de ingreso real, lista y ficha del alumno, `httpResource` y tipos generados desde OpenAPI en Angular.

### Comandos verificados

| Comando | Resultado el 04/12/2026 |
|---|---|
| `docker compose up -d` | PostgreSQL y Mailpit *healthy* |
| `dotnet tool restore` | ok (`dotnet-ef` 10.0.13) |
| `dotnet build` | ok |
| `dotnet test` | 145 tests en verde (130 unitarios + 15 de integración) |
| `dotnet format --verify-no-changes` | ok |
| `dotnet ef migrations list --project src/RunFitPlatform.Api` | 1 migración |
| `cd web && npm run lint && npm run format:check && npm test` | ok, 6 tests |
| `npm run e2e`, `dotnet run`, `docker build` | no verificados |

> `dotnet test --logger "console;verbosity=minimal"` **no** sirve con Microsoft.Testing.Platform: ejecuta 0 tests y termina con código 5. Usá `dotnet test` a secas. Ya se corrigió en `.claude/agents/test-runner.md`.

---

## 4. Decisiones y excepciones aprobadas

### Decisiones de diseño para este ejercicio

| Tema | Decisión | Cambia el diseño aprobado |
|---|---|---|
| Modelo de notas | Tabla nueva `coaching.coach_athlete_notes` (solo agregar), en lugar del campo único `coach_athletes.coach_notes` y de `PUT .../notes` | Sí: [data-model.md:60](../design/data-model.md) y [api-contracts.md:44](../design/api-contracts.md). Se actualizan en el paso F13 |
| Endpoints | `POST` y `GET` (paginado) en `/api/coach/athletes/{coachAthleteId}/notes` | Sí (ídem) |
| Longitud | 1 a 2.000 caracteres, sin contar espacios al inicio y al final | Agrega una fila a la tabla de límites de `api-contracts.md` |
| Relación terminada | Se puede listar, no se puede crear (422 `coaching.relationship_inactive`) | Código nuevo. En [technical-design.md:346](../design/technical-design.md) el ejemplo es `planning.relationship_inactive`; los códigos de coaching de l.346-350 son planificados, todavía no existen en el código |
| Recurso ajeno o inexistente | 404 con `coaching.coach_athlete_not_found` | Sigue `technical-design.md:347` |
| Filtro de las notas | `DataScope` de **entrenador** (`CoachId == scope.CoachId`): el alumno nunca las ve | No |
| Salud | Las notas no son datos de salud, pero pueden contener información sensible: nunca en logs, aviso en la UI y nunca expuestas en `Coaching/Contracts` | No |
| Logs de EF en Development | Se acepta que el texto aparezca en los parámetros SQL de la consola local (`EnableSensitiveDataLogging`, solo Development) | No ([CLAUDE.md](../../.claude/CLAUDE.md), sección Seguridad) |
| `Location` del 201 | Apunta a la colección `/api/coach/athletes/{coachAthleteId}/notes` | Excepción a la convención de [api-contracts.md:14](../design/api-contracts.md) (no hay GET por id). Se documenta en F13 |
| Datos en tests | Datos únicos por test (emails y entidades nuevas), sin limpiar tablas | Cierra el punto abierto de [testing-strategy.md:29](../design/testing-strategy.md) |
| Formularios | Signal Forms para Ingresar y Notas | Amplía [CLAUDE.md](../../.claude/CLAUDE.md) sección Frontend |
| Perfiles | Sin `coach_profiles` ni `athlete_profiles`. Las FK de `coach_athletes` apuntan a `identity.users` (con `ON DELETE RESTRICT`) y el nombre del alumno sale de Accounts por `Contracts`. Una FK no escribe en `identity`, así que no rompe la regla 7 de módulos, pero sí se aparta de [data-model.md:15-16](../design/data-model.md) | Plan *expand/contract* para el Hito 1: crear los perfiles con *backfill* para todos los usuarios, agregar las FK nuevas hacia los perfiles, desplegar y recién después quitar las FK hacia `users`, sin renombrar columnas |
| `DataScope` | Solo la rama de entrenador. La rama del alumno (`CoachAthleteIds`) queda para el Hito 1, con comentario explícito | No: [DataScope.cs:9-12](../../src/RunFitPlatform.Api/Shared/Security/DataScope.cs#L9-L12) ya lo difiere |
| E2E | Sin Playwright para notas (no está entre los flujos críticos de [testing-strategy.md:56-60](../design/testing-strategy.md)) | No |

### Excepciones temporales a CLAUDE.md

Cada excepción se marca en el código con un comentario `// EXCEPCIÓN TEMPORAL Ex` y se menciona en la descripción del PR.

| # | Regla que se aparta | Excepción | Vence |
|---|---|---|---|
| **E1** | "Usuarios de test creados por los flujos reales de invitación y login con cookies" ([CLAUDE.md](../../.claude/CLAUDE.md) sección Pruebas; [testing-strategy.md:30](../design/testing-strategy.md)) | Un único helper de test crea usuarios con `UserManager` (email confirmado), les asigna rol e inserta la relación. **El login sí es real**, con cookie y XSRF. | Cuando se mergee la aceptación de invitación (Hito 1) |
| **E2** | No hay forma de crear usuarios en local. Además, el seed escribe `identity` desde Coaching, lo que rompe "cada módulo modifica solo sus tablas" | Comando `dev seed` que solo corre en Development. La contraseña sale de User Secrets (`DevSeed:Password`), nunca del código | Igual que E1 |
| **E3** | "Tipos de la API generados desde `openapi/v1.json`; no los escribas a mano" | Tipos a mano en un único archivo `web/src/app/core/api/api-types.ts` | Cuando se decida el generador (Decisiones abiertas de CLAUDE.md) |
| **E4** | "No implementes funcionalidades de negocio hasta que la estructura inicial esté aprobada y mergeada" y "ramas desde `master`" | Rama `feat/coach-notes` desde `chore/initial-structure`, sin mergear | Al mergear la Fase 3 en `master` |

> Mientras rija E4, `revisar-pr` compara contra `master` y vas a ver también toda la Fase 3. Para revisar solo tu trabajo usá `git diff chore/initial-structure...HEAD`.

---

## Cómo está armado cada paso

- **Concepto:** qué es y por qué el proyecto lo hace así, con la fuente y un ejemplo real.
- **Tu tarea:** qué crear o modificar.
- **Terminado cuando:** criterio verificable.
- **Verificá:** comando y resultado esperado.
- **Pedile a un agente:** frase exacta para Claude Code. Los agentes revisan y explican; **no les pidas que escriban el paso por vos**.
- **Pistas:** de la más general a la más concreta. Abrí una sola por vez.
- **Para pensar:** preguntas de comprensión.

Las horas son **estimaciones**.

---

## 5. Etapa 0: prerrequisitos

### Paso 0.1. Entorno y rama (~0,5 h)

- [ ] Hecho

**Concepto.** Antes de tocar código, confirmá que partís de verde: si algo falla después, sabés que lo rompiste vos. Los comandos están en la sección Comandos de [CLAUDE.md](../../.claude/CLAUDE.md). La rama sale de `chore/initial-structure` por la excepción E4.

**Tu tarea.**
- [ ] `git switch chore/initial-structure && git switch -c feat/coach-notes`
- [ ] `docker compose up -d`, `dotnet tool restore`, `dotnet build`, `dotnet test`, `dotnet format --verify-no-changes`
- [ ] `cd web && npm ci && npm run lint && npm run format:check && npm test`

**Terminado cuando.** Todo está en verde y `git branch --show-current` muestra `feat/coach-notes`.

**Verificá.** `dotnet test` → 145 en verde. `npm test` → 6 en verde. `dotnet ef migrations list --project src/RunFitPlatform.Api` → solo `20261105225033_InitialIdentity`.

**Pedile a un agente.** "Usá test-runner para correr los tests de backend y de frontend y decime si está todo verde."

<details><summary>Pista 1</summary>Si los tests de integración fallan al arrancar, el problema suele ser Docker: los tests levantan su propio contenedor con Testcontainers.</details>
<details><summary>Pista 2</summary><code>docker compose ps</code> tiene que mostrar <code>postgres</code> y <code>mailpit</code> <em>healthy</em>. Testcontainers no usa ese PostgreSQL, pero sí necesita el daemon de Docker.</details>

**Para pensar.** ¿Por qué los tests de integración levantan un contenedor propio en lugar de usar el de `compose.yaml`?

---

### Paso 0.2. Recorrer la arquitectura con `explorer` (~0,5 h)

- [ ] Hecho

**Concepto.** El monolito modular ([ADR-004, architecture-decision-records.md:39](../architecture/architecture-decision-records.md)) junta todo en un proyecto, pero separa módulos por carpetas y lo verifica con tests de arquitectura. Ejemplo de cómo llega una petición: [Program.cs:66](../../src/RunFitPlatform.Api/Program.cs#L66) → [ApiRouteGroups.cs:20-31](../../src/RunFitPlatform.Api/Shared/Web/ApiRouteGroups.cs#L20-L31) → [GetAntiforgeryToken.cs:15-18](../../src/RunFitPlatform.Api/Modules/Accounts/Features/Antiforgery/GetAntiforgeryToken.cs#L15-L18).

**Tu tarea.** Hacé estas preguntas y anotá las respuestas con tus palabras:
- [ ] ¿Cómo se registra un endpoint y en qué grupo de rutas queda?
- [ ] ¿Qué hace el filtro antiforgery y a qué métodos se aplica?
- [ ] ¿Qué es la `FallbackPolicy` ([SecurityServiceCollectionExtensions.cs:128](../../src/RunFitPlatform.Api/Shared/Security/SecurityServiceCollectionExtensions.cs#L128))?
- [ ] ¿Qué reglas verifican `ModuleRulesTests` y `PersistenceRulesTests`?
- [ ] ¿Cómo descubre `AuthorizationMatrixTests` los endpoints?

**Terminado cuando.** Podés explicar las cinco respuestas sin mirar el código.

**Verificá.** No hay comando: comparé tus notas con las respuestas del agente.

**Pedile a un agente.**
- "Usá explorer para mostrarme cómo se registra el endpoint GetAntiforgeryToken desde Program.cs hasta el handler, con archivo:línea."
- "Usá explorer para explicarme qué verifica cada test de tests/RunFitPlatform.Api.UnitTests/Architecture."
- "Usá explorer para mostrarme cómo AuthorizationMatrixTests descubre los endpoints y cómo se agrega una fila."

<details><summary>Pista 1</summary>Seguí la cadena de llamadas desde <code>Program.cs</code>: cada módulo expone un método <code>Map&lt;Módulo&gt;Endpoints</code>.</details>
<details><summary>Pista 2</summary>La matriz enumera <code>EndpointDataSource</code>: cualquier endpoint que agregues aparece solo y el test falla si no tiene fila.</details>

**Para pensar.** Si un endpoint se registra fuera del grupo `/api`, ¿qué protecciones pierde?

---

### Paso 0.3. Login y logout (~1 h)

- [ ] Hecho

**Concepto.** La sesión es una cookie de ASP.NET Core Identity en el mismo origen, sin JWT ni tokens en `localStorage` ([ADR-005, architecture-decision-records.md:49](../architecture/architecture-decision-records.md); [auth-and-authorization.md:14-24](../design/auth-and-authorization.md)). El login también valida antiforgery ([auth-and-authorization.md:36](../design/auth-and-authorization.md)) y responde igual para usuario inexistente y contraseña incorrecta, para no revelar qué emails existen ([auth-and-authorization.md:46](../design/auth-and-authorization.md)). Contrato: [api-contracts.md:22 y 24](../design/api-contracts.md). Ejemplo de endpoint: [GetAntiforgeryToken.cs:11-34](../../src/RunFitPlatform.Api/Modules/Accounts/Features/Antiforgery/GetAntiforgeryToken.cs#L11-L34).

**Tu tarea.**
- [ ] `src/RunFitPlatform.Api/Modules/Accounts/Features/Session/Login.cs`: clase estática `Login` con `Request(Email, Password, RememberMe)`, anónimo y con la política de rate limiting de login.
  - Respuestas: 204; 200 `{ requiresTwoFactor: true }` si corresponde (el segundo factor **no** se implementa acá); 401 genérico.
  - Usuario inexistente, contraseña incorrecta, email sin confirmar, cuenta bloqueada y usuario con `IsDisabled` dan **el mismo 401**, sin 423 ni mensajes distintos.
  - Para `PlatformAdmin`, se ignora `RememberMe` (su sesión no puede durar 14 días; la de 8 h llega en el Hito 1).
- [ ] `src/RunFitPlatform.Api/Modules/Accounts/Features/Session/Logout.cs`: clase estática `Logout`, autenticado, 204.
- [ ] Registralos en [AccountsModule.cs:14-19](../../src/RunFitPlatform.Api/Modules/Accounts/AccountsModule.cs#L14-L19), en el grupo `Auth`.
- [ ] Agregá sus filas en [AuthorizationMatrixTests.cs:38-51](../../tests/RunFitPlatform.Api.IntegrationTests/Authorization/AuthorizationMatrixTests.cs#L38-L51) (login anónimo → 400, logout anónimo → 401). Sin estas filas falla `EveryEndpoint_HasARowInTheMatrix`.

**Terminado cuando.** `dotnet build` pasa, `openapi/v1.json` muestra `/api/auth/login` y `/api/auth/logout`, y `dotnet test` está en verde.

**Verificá.** `dotnet build` y después `git diff src/RunFitPlatform.Api/openapi/v1.json` (los dos paths nuevos). `dotnet test` → 145 en verde.

**Pedile a un agente.** "Usá security-reviewer para revisar mis endpoints de login y logout en Modules/Accounts/Features/Session."

<details><summary>Pista 1</summary>Identity ya trae lo que necesitás para verificar la contraseña con bloqueo por intentos fallidos. No la compares a mano.</details>
<details><summary>Pista 2</summary>Mirá <code>SignInManager&lt;AppUser&gt;</code>. <strong>Cuidado con el orden:</strong> si iniciás sesión y <em>después</em> mirás <code>IsDisabled</code>, la cookie ya se emitió. Primero verificá la contraseña sin iniciar sesión (con bloqueo por intentos fallidos), después rechazá a los deshabilitados y recién al final emití la cookie.</details>
<details><summary>Pista 3</summary><code>CheckPasswordSignInAsync(user, password, lockoutOnFailure: true)</code> devuelve un <code>SignInResult</code> (<code>Succeeded</code>, <code>IsLockedOut</code>, <code>IsNotAllowed</code>, <code>RequiresTwoFactor</code>) sin emitir cookie. Tipo de retorno posible: <code>Results&lt;NoContent, Ok&lt;…&gt;, UnauthorizedHttpResult&gt;</code>. Para la matriz: el login es anónimo, así que un POST sin token llega al filtro antiforgery y recibe <strong>400</strong>. El logout, en cambio, exige autenticación, y un anónimo recibe <strong>401</strong> antes del filtro.</details>

**Para pensar.**
- ¿Por qué el login responde lo mismo para un email inexistente que para una contraseña mal escrita?
- ¿Por qué el login, que es anónimo, también exige el token antiforgery?

---

### Paso 0.4. `GET /api/auth/me` (~0,75 h)

- [ ] Hecho

**Concepto.** Angular necesita saber quién es el usuario y qué roles tiene para mostrar la navegación correcta. El guard es solo UX; la seguridad está en la API. Contrato: [api-contracts.md:25](../design/api-contracts.md). La regla de módulos impide que Accounts dependa de otros ([ModuleRulesTests.cs:25-34](../../tests/RunFitPlatform.Api.UnitTests/Architecture/ModuleRulesTests.cs#L25-L34)), así que **`activeCoach` queda fuera** hasta el Hito 1.

**Tu tarea.**
- [ ] `Modules/Accounts/Features/Session/GetCurrentUser.cs`: devuelve `{ userId, email, displayName, roles, twoFactorEnabled }`.
- [ ] Agregá su fila en la matriz (anónimo → 401).

**Terminado cuando.** El endpoint aparece en `openapi/v1.json` y la matriz pasa.

**Verificá.** `dotnet build` y `dotnet test` → en verde.

**Pedile a un agente.** "Usá explorer para mostrarme cómo se resuelve el usuario actual en HttpDataScope (Shared/Security/DataScope.cs)."

<details><summary>Pista 1</summary>No hace falta ir a la base para los roles: ya están en la identidad de la petición. El email y el nombre sí salen del usuario.</details>
<details><summary>Pista 2</summary><code>UserManager&lt;AppUser&gt;</code> puede obtener el usuario a partir del <code>ClaimsPrincipal</code>.</details>

**Para pensar.** Si alguien modifica en el navegador la respuesta de `/me` para agregarse el rol `Coach`, ¿qué consigue?

---

### Paso 0.5. Helper de usuarios de test (E1) (~1 h)

- [ ] Hecho

**Concepto.** Los tests de integración tienen que ejercitar la sesión real: cookie, antiforgery y políticas ([testing-strategy.md:27-32](../design/testing-strategy.md)). Como la invitación todavía no existe, la **excepción E1** permite crear usuarios directamente, pero el login sigue siendo real. Ejemplo de cómo se lee la cookie XSRF en un test: [PlatformTests.cs:89-104](../../tests/RunFitPlatform.Api.IntegrationTests/Platform/PlatformTests.cs#L89-L104). Fixture: [ApiFixture.cs:34-74](../../tests/RunFitPlatform.Api.IntegrationTests/Infrastructure/ApiFixture.cs#L34-L74).

**Tu tarea.**
- [ ] `tests/RunFitPlatform.Api.IntegrationTests/Infrastructure/TestUsers.cs`, con el comentario `// EXCEPCIÓN TEMPORAL E1: vence al mergear la aceptación de invitación (Hito 1).`
  - Crear un usuario de un rol con email único y email confirmado.
  - Iniciar sesión con un `HttpClient` por el endpoint real y dejarlo listo para mandar POST: **todo cliente autenticado manda `X-XSRF-TOKEN`**. Si no, un 400 del filtro tapa el 201 o el 404 que querés probar.
  - (Desde el paso 0.9) crear una relación entrenador-alumno con el estado indicado.
- [ ] En `ApiFactory` ([ApiFixture.cs:63-74](../../tests/RunFitPlatform.Api.IntegrationTests/Infrastructure/ApiFixture.cs#L63-L74)), subí el límite de la política de login para el entorno de tests.

**Terminado cuando.** Un test de prueba crea un entrenador, se loguea y recibe la cookie `__Host-cp.session`.

**Verificá.** `dotnet test` en verde y sin respuestas 429.

**Pedile a un agente.** "Usá explorer para mostrarme cómo PlatformTests obtiene la cookie XSRF-TOKEN y cómo ApiFixture crea el HttpClient."

<details><summary>Pista 1</summary>Usá emails únicos (por ejemplo con un <code>Guid</code>) para no limpiar tablas entre tests: es la regla de "datos únicos por test".</details>
<details><summary>Pista 2</summary>El token antiforgery queda ligado a la identidad. Después del login, pedí <strong>otra vez</strong> <code>GET /api/auth/antiforgery</code> y reemplazá la cabecera <code>X-XSRF-TOKEN</code> del cliente.</details>
<details><summary>Pista 3</summary>Todos los tests comparten la misma IP, así que caen en la misma partición del rate limiter (<a href="../../src/RunFitPlatform.Api/Shared/Web/WebServiceCollectionExtensions.cs#L85">WebServiceCollectionExtensions.cs:85</a>). Con <code>builder.UseSetting(...)</code> en la fábrica podés subir <code>RateLimiting:Login:PermitLimit</code> hasta el máximo que valida <code>RateLimitingOptions</code>.</details>

**Para pensar.** ¿Qué riesgo concreto agrega E1 y por qué igual vale la pena mantener el login real?

---

### Paso 0.6. Tests de sesión y matriz con actores autenticados (~1 h)

- [ ] Hecho

**Concepto.** La matriz de autorización prueba cada endpoint con cada actor ([auth-and-authorization.md:91-104](../design/auth-and-authorization.md); [testing-strategy.md:34-38](../design/testing-strategy.md)). Hoy solo cubre anónimos ([AuthorizationMatrixTests.cs:14-17](../../tests/RunFitPlatform.Api.IntegrationTests/Authorization/AuthorizationMatrixTests.cs#L14-L17)). Los nombres siguen `Método_Escenario_Resultado` ([technical-design.md:251](../design/technical-design.md)).

**Tu tarea.**
- [ ] `tests/RunFitPlatform.Api.IntegrationTests/Accounts/SessionTests.cs`:
  - login válido (204 y cookie `__Host-cp.session`) y token XSRF nuevo después del login;
  - contraseña incorrecta (401) y email inexistente (mismo 401);
  - email sin confirmar (401), usuario con `IsDisabled` (401 **sin cookie**) y cuenta bloqueada después de N fallos (401 aunque la contraseña sea correcta);
  - sin token antiforgery (400 `auth.antiforgery_invalid`);
  - `me` después del login (roles) y logout seguido de `me` (401).
- [ ] `Login_OverRateLimit_Returns429`, con una fábrica aparte que mantenga el límite real (la del paso 0.5 lo sube).
- [ ] En `AuthorizationMatrixTests`, un `[Theory]` para actores autenticados (usa E1) y actualización del comentario de l.14-17.
- [ ] Anotá en el test que el actor Admin no tiene 2FA (sin claim `amr=mfa`): su 403 en `/api/coach` sale del rol y no prueba nada sobre 2FA, que llega en el Hito 1.

**Terminado cuando.** `dotnet test` da 145 más los nuevos, todos en verde.

**Verificá.** `dotnet test` → 0 fallos.

**Pedile a un agente.** "Usá test-runner para correr los tests de integración de Accounts y la matriz de autorización."

<details><summary>Pista 1</summary>Mirá cómo está armado <code>Endpoint_AsAnonymous_ReturnsExpectedStatus</code> y repetí la idea con un parámetro más: el actor.</details>
<details><summary>Pista 2</summary>Cada fila ya tiene un diccionario de estado esperado por actor. El nuevo <code>Theory</code> solo tiene que crear el cliente logueado que corresponde a cada actor.</details>

**Para pensar.** ¿Qué pasa con la matriz si mañana alguien agrega un endpoint y se olvida de la fila?

---

### Paso 0.7. Entidad `CoachAthlete` (~0,75 h)

- [ ] Hecho

**Concepto.** La relación entrenador-alumno es la frontera de los datos ([ADR-008, architecture-decision-records.md:75](../architecture/architecture-decision-records.md)): casi todo lo del alumno cuelga de ella. Tabla: [data-model.md:60](../design/data-model.md), **sin `coach_notes`**. Los ids son UUID v7 generados en la aplicación ([data-model.md:7](../design/data-model.md); ejemplo en [AppUser.cs:14-17](../../src/RunFitPlatform.Api/Shared/Security/AppUser.cs#L14-L17)). `Domain` no puede referenciar ASP.NET ni EF ([ModuleRulesTests.cs:108-119](../../tests/RunFitPlatform.Api.UnitTests/Architecture/ModuleRulesTests.cs#L108-L119)).

**Tu tarea.**
- [ ] `Modules/Coaching/Domain/CoachAthlete.cs`: `Id`, `CoachId`, `AthleteId`, `Status`, `StartedAt`, `EndedAt`, `CreatedAt`, `UpdatedAt`. Una forma de iniciar la relación y otra de terminarla, que reciban el instante actual.
- [ ] `Modules/Coaching/Domain/CoachAthleteStatus.cs`: `Active`, `Ended`.
- [ ] `tests/RunFitPlatform.Api.UnitTests/Coaching/CoachAthleteTests.cs`: iniciar y terminar.

**Terminado cuando.** Los tests unitarios pasan, incluido `Domain_DoesNotDependOnAspNetCoreOrEntityFramework`.

**Verificá.** `dotnet test` → en verde.

**Pedile a un agente.** "Usá explorer para mostrarme qué columnas define docs/design/data-model.md para coaching.coach_athletes."

<details><summary>Pista 1</summary>Que no se pueda crear una relación en un estado inválido: constructor privado y un método de fábrica.</details>
<details><summary>Pista 2</summary>El dominio no conoce <code>TimeProvider</code>; recibe un <code>DateTimeOffset</code>. Así lo podés testear sin reloj.</details>

**Para pensar.** ¿Qué debería pasar si se intenta terminar una relación que ya está terminada?

---

### Paso 0.8. Configuración de EF de `CoachAthlete` y filtro `DataScope` (~1 h)

- [ ] Hecho

**Concepto.** Dos defensas en profundidad contra mezclar datos de entrenadores ([auth-and-authorization.md:83-89](../design/auth-and-authorization.md); [data-model.md:100-111](../design/data-model.md)):

- **Filtro global nombrado `DataScope`:** toda consulta ve solo lo del entrenador actual.
- **Clave alternativa `(id, coach_id)`:** permite que las tablas hijas declaren FK compuestas.

Nombres de índices y restricciones: [technical-design.md:264-270](../design/technical-design.md); ejemplo real en [IdentityConfiguration.cs:11-21](../../src/RunFitPlatform.Api/Modules/Accounts/Persistence/IdentityConfiguration.cs#L11-L21).

**Tu tarea.**
- [ ] `Modules/Coaching/Persistence/CoachAthleteConfiguration.cs`, **con todos los nombres explícitos** (si no, EF genera `AK_…` y `IX_…`):
  - tabla `coach_athletes` en `Schemas.Coaching`;
  - clave alternativa `(id, coach_id)` llamada `ux_coach_athletes_id_coach_id`;
  - índices únicos parciales de [data-model.md:60](../design/data-model.md): `ux_coach_athletes_athlete_id_active` y `ux_coach_athletes_coach_id_athlete_id_active`, con filtro `status = 'active'`, sobre el valor **guardado**, no el nombre del enum;
  - `status` como `varchar(16)` guardado como `active` / `ended`, con `ck_coach_athletes_status` (`status IN ('active','ended')`). Opcional: `ck_coach_athletes_ended_at` (`ended_at` obligatorio si está terminada);
  - FK `coach_id` y `athlete_id` hacia `identity.users`, sin navegación, `OnDelete(Restrict)` y con nombre (`fk_coach_athletes_users_coach_id`, `fk_coach_athletes_users_athlete_id`).
- [ ] `Shared/Persistence/ICoachOwned.cs` (interfaz con `CoachId`), que implementa `CoachAthlete`.
- [ ] En `AppDbContext.OnModelCreating`, aplicá el filtro nombrado `QueryFilters.DataScope` a toda entidad `ICoachOwned`, solo con la rama de entrenador. Agregá un comentario: cuando llegue la rama del alumno (Hito 1), `coach_athletes` pasa al filtro "relación" de [data-model.md:107](../design/data-model.md), pero las notas tienen que **seguir** solo con la rama de entrenador. `ICoachOwned` no puede significar las dos cosas.
- [ ] Test en `PersistenceRulesTests.cs`: `EfModel_EveryCoachOwnedEntityHasDataScopeFilter`.

**Terminado cuando.**
- `dotnet build` y los tests unitarios pasan.
- `Migrations_AreAllAppliedAndMatchTheModel` ([PlatformTests.cs:39](../../tests/RunFitPlatform.Api.IntegrationTests/Platform/PlatformTests.cs#L39)) **falla**. Es lo esperado: falta la migración.

**Verificá.** `dotnet test` → solo falla `Migrations_AreAllAppliedAndMatchTheModel`.

**Pedile a un agente.** "Usá security-reviewer para revisar cómo apliqué el filtro DataScope en AppDbContext: quiero confirmar que no congela el alcance de la primera petición."

<details><summary>Pista 1</summary>Una <code>IEntityTypeConfiguration</code> no tiene acceso al contexto, y <code>Shared</code> no puede conocer entidades de Coaching. Por eso el filtro se aplica desde <code>AppDbContext</code>, buscando entidades que implementen una interfaz de <code>Shared</code>.</details>
<details><summary>Pista 2</summary><strong>Error crítico a evitar:</strong> EF arma el modelo una sola vez y lo cachea. Si el filtro captura un objeto <code>IDataScope</code> concreto, todas las peticiones usan el alcance de la primera. El filtro tiene que referenciar una propiedad <strong>del contexto</strong> (<code>AppDbContext.DataScope</code>, l.17), que EF reevalúa en cada instancia.</details>
<details><summary>Pista 3</summary>Como el tipo de la entidad se conoce recién en tiempo de ejecución, armá la expresión con <code>System.Linq.Expressions</code>: parámetro de la entidad, <code>Expression.Constant(this)</code> para el contexto y la sobrecarga de <code>HasQueryFilter</code> que recibe un nombre. Para el estado en minúsculas, <code>HasConversion</code> con dos funciones.</details>

**Para pensar.**
- ¿Cómo escribirías un test que demuestre que el filtro no quedó congelado con el primer entrenador?
- ¿Por qué hacen falta el filtro **y** la verificación explícita en el handler?

---

### Paso 0.9. Migración `AddCoachingCoachAthletes` (~0,75 h)

- [ ] Hecho

**Concepto.** Las migraciones son code-first, con historial único y nombre descriptivo. Se revisa el SQL y tienen que ser compatibles hacia atrás, porque el despliegue admite rollback ([data-model.md:117-131](../design/data-model.md); [CLAUDE.md](../../.claude/CLAUDE.md), Datos y persistencia). Ejemplo: [20261105225033_InitialIdentity.cs](../../src/RunFitPlatform.Api/Persistence/Migrations/20261105225033_InitialIdentity.cs).

**Tu tarea.** Seguí [la skill `nueva-migracion`](../../.claude/skills/nueva-migracion/SKILL.md) como lista de control, escribiendo vos cada paso:
- [ ] `dotnet ef migrations add AddCoachingCoachAthletes --project src/RunFitPlatform.Api --output-dir Persistence/Migrations`
- [ ] Leé la migración generada.
- [ ] `dotnet ef migrations script --idempotent --project src/RunFitPlatform.Api` y revisá el SQL.

**Terminado cuando.**
- El SQL tiene `CREATE SCHEMA` de `coaching`, la restricción única `(id, coach_id)`, los dos índices parciales con `WHERE status = 'active'`, el `ck_coach_athletes_status` y las FK hacia `identity.users` con `ON DELETE RESTRICT`, todo con los nombres pedidos en 0.8.
- `dotnet test` vuelve a verde.

**Verificá.** `dotnet ef migrations list --project src/RunFitPlatform.Api` → 2 migraciones. `dotnet test` → en verde.

**Pedile a un agente.** "Usá migration-reviewer para revisar mi migración AddCoachingCoachAthletes."

<details><summary>Pista 1</summary>Si el SQL no tiene lo que esperás, no edites la migración a mano: corregí la configuración, borrá la migración no commiteada y regenerala.</details>
<details><summary>Pista 2</summary>Buscá en el SQL los nombres <code>ux_coach_athletes_…</code>: si EF les puso otro nombre, te faltó <code>HasDatabaseName</code> o <code>HasName</code>.</details>

**Para pensar.** Si en el Hito 1 las FK tienen que apuntar a `coach_profiles` en lugar de `identity.users`, ¿cómo lo harías con *expand/contract* sin cortar el servicio?

---

### Paso 0.10. Contrato de Accounts y `GET /api/coach/athletes` (~1 h)

- [ ] Hecho

**Concepto.**
- Un módulo usa de otro solo su carpeta `Contracts` ([technical-design.md:226-229](../design/technical-design.md); test en [ModuleRulesTests.cs:74-95](../../tests/RunFitPlatform.Api.UnitTests/Architecture/ModuleRulesTests.cs#L74-L95)). Coaching necesita el nombre del alumno, que vive en Accounts.
- Un caso de uso es un archivo con `Request`, `Response`, `Handler` y `Map` ([ADR-002, architecture-decision-records.md:19](../architecture/architecture-decision-records.md); [technical-design.md:143-171](../design/technical-design.md)).
- Contrato del endpoint: [api-contracts.md:42](../design/api-contracts.md).

**Tu tarea.**
- [ ] `Modules/Accounts/Contracts/IAccountsQueries.cs`: interfaz que devuelve resúmenes de usuario (`UserSummary`: id, nombre, email) para un conjunto de ids.
- [ ] Implementación `internal` en `Modules/Accounts/AccountsQueries.cs`, registrada en `AddAccountsModule` ([AccountsModule.cs:12](../../src/RunFitPlatform.Api/Modules/Accounts/AccountsModule.cs#L12)).
- [ ] `Modules/Coaching/Features/Athletes/ListCoachAthletes.cs`: filtro opcional `status` y respuesta `[{ coachAthleteId, athleteName, email, status, startedAt }]`. Grupos, búsqueda y último registro quedan fuera (todavía no existen).
- [ ] Mapealo en `CoachingModule.MapCoachingEndpoints` sobre `routes.Coach` y agregá su fila en la matriz.

**Terminado cuando.** `ModuleRulesTests` sigue en verde y la fila de la matriz da: anónimo 401, alumnos 403, admin 403, entrenador 200.

**Verificá.** `dotnet build` (el path aparece en `openapi/v1.json`) y `dotnet test` → en verde.

**Pedile a un agente.**
- "Usá explorer para mostrarme el ejemplo de caso de uso de docs/design/technical-design.md y cómo se registra un endpoint en AccountsModule."
- "Usá security-reviewer para revisar ListCoachAthletes."

<details><summary>Pista 1</summary>Hacé una sola consulta a Accounts para todos los ids de la página, no una por alumno.</details>
<details><summary>Pista 2</summary>Filtrá <strong>explícitamente</strong> por <code>CoachId == scope.CoachId</code> también en las listas. El filtro <code>DataScope</code> es una red de seguridad, no un reemplazo de la verificación del handler (<a href="../design/auth-and-authorization.md">auth-and-authorization.md:83-89</a>).</details>

**Para pensar.** ¿Por qué Coaching no puede leer directamente `AppUser` con su propio `DbSet`, si `AppUser` vive en `Shared`?

---

### Paso 0.11. `GET /api/coach/athletes/{coachAthleteId}` y tests (~1 h)

- [ ] Hecho

**Concepto.** "El rol no alcanza": cada handler verifica el recurso concreto y lo ajeno devuelve **404, nunca 403**, para no revelar que existe ([auth-and-authorization.md:87](../design/auth-and-authorization.md)). Código del 404 por módulo: [technical-design.md:347](../design/technical-design.md). Contrato: [api-contracts.md:43](../design/api-contracts.md).

**Tu tarea.**
- [ ] `Modules/Coaching/Features/Athletes/GetCoachAthlete.cs`: busca la relación por id **y** por el `CoachId` del alcance. Si no existe, 404 con `coaching.coach_athlete_not_found`. Respuesta: `{ coachAthleteId, athleteName, email, status, startedAt, endedAt }`.
- [ ] `Modules/Coaching/CoachingErrorCodes.cs` con las constantes del módulo.
- [ ] `tests/RunFitPlatform.Api.IntegrationTests/Coaching/CoachAthletesTests.cs`: `List_AsCoach_ReturnsOnlyOwnAthletes`, `Get_AsOtherCoach_Returns404`, `Get_NonExistent_Returns404`, `List_AsAthlete_Returns403`.
- [ ] Fila en la matriz.

**Terminado cuando.** `dotnet test` está en verde.

**Verificá.** `dotnet test` → 0 fallos.

**Pedile a un agente.** "Usá test-runner para correr los tests de integración de Coaching."

<details><summary>Pista 1</summary>Mirá cómo <code>AntiforgeryValidationFilter</code> arma un <code>ProblemDetails</code> con <code>code</code> (<a href="../../src/RunFitPlatform.Api/Shared/Web/AntiforgeryValidationFilter.cs">l.23-26</a>).</details>
<details><summary>Pista 2</summary>El tipo de retorno puede ser <code>Results&lt;Ok&lt;Response&gt;, ProblemHttpResult&gt;</code>.</details>

**Para pensar.**
- ¿Qué gana un atacante si un endpoint devuelve 403 para lo ajeno y 404 para lo inexistente?
- ¿Por qué un alumno recibe 403 y no 404 en `/api/coach/...`?

---

### Paso 0.12. Comando `dev seed` (E2) (~1 h)

- [ ] Hecho

**Concepto.** Para probar Angular a mano necesitás un entrenador, un alumno y una relación en tu base local. Como todavía no hay invitación, la **excepción E2** lo resuelve con un comando que solo corre en Development. No puede vivir en `Shared/Cli`: [CliCommands](../../src/RunFitPlatform.Api/Shared/Cli/CliCommands.cs) corre antes de que exista el contenedor de servicios ([Program.cs:16](../../src/RunFitPlatform.Api/Program.cs#L16)), y `Shared` no puede tocar Coaching ([ModuleRulesTests.cs:121-128](../../tests/RunFitPlatform.Api.UnitTests/Architecture/ModuleRulesTests.cs#L121-L128)).

**Tu tarea.**
- [ ] `Modules/Coaching/DevTools/SeedDevelopmentData.cs`, con `// EXCEPCIÓN TEMPORAL E2: vence al mergear la aceptación de invitación (Hito 1).`
- [ ] Invocalo desde `Program.cs` después de construir la app y migrar ([Program.cs:60-62](../../src/RunFitPlatform.Api/Program.cs#L60-L62)) cuando los argumentos sean `dev seed`.
- [ ] Verificá `IsDevelopment()` **antes** de crear el *scope* o tocar la base. Fuera de Development termina con código distinto de 0 sin tocar nada.
- [ ] Idempotencia sin `IgnoreQueryFilters`: si los usuarios ya existen (buscados con `UserManager`), no hace nada. La relación se crea solo en la misma corrida que crea los usuarios.
- [ ] La contraseña sale de User Secrets (`dotnet user-secrets set "DevSeed:Password" "…" --project src/RunFitPlatform.Api`), nunca del código ni de `appsettings*.json`.
- [ ] Un test que cubra el rechazo fuera de Development.

**Terminado cuando.**
- `dotnet run --project src/RunFitPlatform.Api -- dev seed` crea los datos e imprime los emails (nunca contraseñas en logs).
- Con `ASPNETCORE_ENVIRONMENT=Production` sale con 1.

**Verificá.** Corré el comando dos veces: la segunda no duplica nada. En Mailpit no debería llegar ningún email.

**Pedile a un agente.** "Usá security-reviewer para revisar SeedDevelopmentData: quiero confirmar que no puede correr fuera de Development."

<details><summary>Pista 1</summary>El seed corre fuera de una petición HTTP: <code>HttpDataScope</code> resuelve anónimo y el filtro oculta <code>coach_athletes</code>, así que no podés "ver" si la relación ya existe. Por eso la idempotencia se decide por los usuarios (que buscás con <code>UserManager</code>, sin filtro) y nunca con <code>IgnoreQueryFilters</code>.</details>
<details><summary>Pista 2</summary>Creá un <em>scope</em> de servicios a partir de <code>app.Services</code> para obtener <code>UserManager</code> y <code>AppDbContext</code>.</details>

**Para pensar.** ¿Qué podría salir mal si este comando llegara a producción, y qué capas lo impiden?

---

### Paso 0.13. Angular: sesión, Ingresar y guard (~1 h)

- [ ] Hecho

**Concepto.**
- Angular y la API comparten origen. La cookie viaja sola y `HttpClient` agrega `X-XSRF-TOKEN` ([app.config.ts:22-26](../../web/src/app/app.config.ts#L22-L26)).
- Los guards son solo UX ([app.routes.ts:5-8](../../web/src/app/app.routes.ts#L5-L8)).
- Mensajes de error desde el `code` ([error-messages.ts:23-25](../../web/src/app/core/errors/error-messages.ts#L23-L25)).
- **E3:** tipos a mano en un único archivo.

**Tu tarea.**
- [ ] `web/src/app/core/api/api-types.ts` con `// TEMPORAL E3: reemplazar por tipos generados desde openapi/v1.json`.
- [ ] `web/src/app/core/auth/session.ts`: servicio con un *signal* del usuario actual (`GET /api/auth/me`), más login y logout.
- [ ] `web/src/app/core/auth/coach-guard.ts`: `coachGuard` (`CanMatchFn`) en la ruta `entrenador` de [app.routes.ts:15-18](../../web/src/app/app.routes.ts#L15-L18).
- [ ] `web/src/app/features/auth/login-page/login-page.ts` con Signal Forms, en lugar de `PendingPage` en [auth.routes.ts:7](../../web/src/app/features/auth/auth.routes.ts#L7).

**Terminado cuando.**
- `npm run lint`, `npm run format:check` y `npm test` pasan.
- Con la API corriendo y `npm start`, entrás con el usuario de `dev seed` y llegás a `/entrenador`.

**Verificá.** `cd web && npm run lint && npm run format:check && npm test`. A mano: `http://localhost:4200/ingresar`.

**Pedile a un agente.** "Usá explorer para mostrarme cómo se carga el token antiforgery al iniciar Angular (core/api/antiforgery.ts y app.config.ts)."

<details><summary>Pista 1</summary>Después del login y del logout cambia la identidad, así que hay que volver a pedir el token antiforgery.</details>
<details><summary>Pista 2</summary><code>loadAntiforgeryToken</code> usa <code>inject()</code> (<a href="../../web/src/app/core/api/antiforgery.ts">antiforgery.ts:14</a>), que solo funciona en contexto de inyección. Movelo a un servicio o pasale el <code>HttpClient</code>.</details>

**Para pensar.** Si el guard tiene un bug y deja pasar a un alumno a `/entrenador`, ¿qué ve ese alumno?

---

### Paso 0.14. Angular: lista y ficha del alumno (~1 h)

- [ ] Hecho

**Concepto.** Las lecturas se hacen con `httpResource` ([CLAUDE.md](../../.claude/CLAUDE.md), Frontend). Las features no se importan entre sí ([eslint.config.js:8-29](../../web/eslint.config.js#L8-L29)). El parámetro de ruta llega como `input` gracias a `withComponentInputBinding` ([app.config.ts:20](../../web/src/app/app.config.ts#L20)). Convención de servicios: [technical-design.md:276](../design/technical-design.md).

**Tu tarea.**
- [ ] `web/src/app/features/coach/coach-api.ts`: lectura de la lista y del detalle.
- [ ] `web/src/app/features/coach/athletes/athlete-list-page.ts` y `athlete-detail-page.ts`, con selector `cp-` y Material.
- [ ] Rutas `alumnos` y `alumnos/:coachAthleteId` en [coach.routes.ts:6-8](../../web/src/app/features/coach/coach.routes.ts#L6-L8).

**Terminado cuando.** Lint, Prettier y Vitest están en verde, y a mano ves la lista y entrás a la ficha del alumno de `dev seed`.

**Verificá.** `cd web && npm run lint && npm run format:check && npm test`.

**Pedile a un agente.** "Usá explorer para mostrarme un componente standalone existente en web/src/app y cómo se declaran las rutas de features/coach."

<details><summary>Pista 1</summary><code>httpResource</code> recibe una función: si depende de un <em>signal</em> (el id), se vuelve a pedir sola cuando cambia.</details>
<details><summary>Pista 2</summary>Mostrá los tres estados del recurso: cargando, error (mensaje desde el <code>code</code>) y valor.</details>

**Para pensar.** ¿Qué debería mostrar la ficha si la API responde 404 porque el alumno es de otro entrenador?

---

## 6. Etapa 1: la funcionalidad

### Paso F1. Entidad `CoachAthleteNote` (~0,5 h)

- [ ] Hecho

**Concepto.** Las reglas de negocio simples viven en el dominio. La validación de forma está en el `Request`, pero el dominio también se protege: un objeto de dominio nunca debería quedar en un estado inválido ([technical-design.md:143-171](../design/technical-design.md)). Toda tabla de negocio lleva `coach_id` ([data-model.md:7](../design/data-model.md)).

**Tu tarea.**
- [ ] `Modules/Coaching/Domain/CoachAthleteNote.cs` (implementa `ICoachOwned`): `Id`, `CoachId`, `CoachAthleteId`, `Body`, `CreatedAt`. Constante `BodyMaxLength = 2000`. Una fábrica que reciba la relación, el texto y el instante, y tome el `CoachId` de la relación.
- [ ] Regla: texto no vacío (recortado) y de 2.000 caracteres como máximo.
- [ ] **Sin `UpdatedAt`, a propósito:** la nota es inmutable y [data-model.md:7](../design/data-model.md) limita `updated_at` a las tablas mutables. En cambio, `CoachAthlete.UpdatedAt` (paso 0.7) lo asignan sus métodos de dominio con el instante recibido.
- [ ] `tests/RunFitPlatform.Api.UnitTests/Coaching/CoachAthleteNoteTests.cs`: copia el `CoachId` de la relación, rechaza texto vacío o solo con espacios y rechaza más de 2.000 caracteres.

**Terminado cuando.** Los tests unitarios están en verde.

**Verificá.** `dotnet test` → en verde.

**Pedile a un agente.** "Usá explorer para mostrarme cómo está modelada la entidad CoachAthlete que hice en la Etapa 0."

<details><summary>Pista 1</summary>¿El <code>CoachId</code> de la nota tiene que venir del usuario o de la relación? Pensá cuál de las dos fuentes no se puede manipular.</details>
<details><summary>Pista 2</summary>La regla de "relación activa" puede ser una propiedad de <code>CoachAthlete</code> (por ejemplo, si admite notas nuevas), consultada por la fábrica o por el handler.</details>

**Para pensar.** ¿Una nota puede contener datos de salud (por ejemplo, "lesión de rodilla")? ¿Qué implica eso para los logs y para el módulo Admin?

---

### Paso F2. Configuración de EF, filtro y FK compuesta (~0,75 h)

- [ ] Hecho

**Concepto.** La FK compuesta `(coach_athlete_id, coach_id)` → `coach_athletes(id, coach_id)` hace que **la base de datos** rechace una nota cuyo `coach_id` no coincida con el de la relación, aunque el código tenga un bug ([ADR-008, architecture-decision-records.md:81](../architecture/architecture-decision-records.md); patrón en [data-model.md:62](../design/data-model.md); [CLAUDE.md](../../.claude/CLAUDE.md), "FK compuestas"). El filtro `DataScope` de entrenador ya lo aplica `ICoachOwned` (paso 0.8).

**Tu tarea.**
- [ ] `Modules/Coaching/Persistence/CoachAthleteNoteConfiguration.cs`:
  - tabla `coach_athlete_notes` en `Schemas.Coaching`;
  - `body` obligatorio de hasta 2.000 caracteres, con `ck_coach_athlete_notes_body_not_blank` (`length(btrim(body)) > 0`);
  - `created_at` obligatorio, `timestamptz`;
  - FK compuesta hacia la clave alternativa de `coach_athletes`, con borrado restringido y nombre `fk_coach_athlete_notes_coach_athletes_coach_athlete_id_coach_id`;
  - índice `ix_coach_athlete_notes_coach_athlete_id_coach_id_created_at` sobre `(coach_athlete_id, coach_id, created_at DESC, id DESC)`. Empieza con las dos columnas de la FK, así EF no genera un índice redundante para ella, y sirve tanto al `WHERE` del handler como al orden estable de la lista.

**Terminado cuando.** `dotnet build` pasa y `EfModel_EveryCoachOwnedEntityHasDataScopeFilter` cubre la entidad nueva.

**Verificá.** `dotnet test` → solo falla `Migrations_AreAllAppliedAndMatchTheModel` (falta la migración).

**Pedile a un agente.** "Usá migration-reviewer para revisar CoachAthleteNoteConfiguration antes de generar la migración: quiero confirmar la FK compuesta y el índice."

<details><summary>Pista 1</summary>La FK no apunta a la clave primaria de <code>coach_athletes</code> sino a su clave alternativa.</details>
<details><summary>Pista 2</summary>Mirá <code>HasForeignKey</code> con un tipo anónimo de dos propiedades, combinado con <code>HasPrincipalKey</code>. Para el orden descendente del índice, <code>IsDescending</code>.</details>

**Para pensar.** Si el handler tuviera un bug y tomara el `CoachId` del usuario logueado en vez del de la relación, ¿qué haría la base de datos?

---

### Paso F3. Migración `AddCoachingCoachAthleteNotes` (~0,5 h)

- [ ] Hecho

**Concepto.** Igual que en el paso 0.9. Esta migración es puramente aditiva (solo `CREATE`), así que la versión anterior de la app sigue funcionando con el esquema nuevo ([data-model.md:128](../design/data-model.md)).

**Tu tarea.** Seguí [la skill `nueva-migracion`](../../.claude/skills/nueva-migracion/SKILL.md) como lista de control:
- [ ] `dotnet ef migrations add AddCoachingCoachAthleteNotes --project src/RunFitPlatform.Api --output-dir Persistence/Migrations`
- [ ] Revisá el SQL idempotente.

**Terminado cuando.** El SQL tiene la FK compuesta hacia `(id, coach_id)` y el índice con `created_at DESC`, y solo crea objetos.

**Verificá.** `dotnet ef migrations list --project src/RunFitPlatform.Api` → 3 migraciones. `dotnet test` → en verde.

**Pedile a un agente.** "Usá migration-reviewer para revisar mi última migración."

<details><summary>Pista 1</summary>En el SQL buscá <code>REFERENCES coaching.coach_athletes (id, coach_id)</code>, el <code>DESC</code> del índice y el <code>CHECK</code> del cuerpo. Si aparece un índice extra <code>(coach_athlete_id, coach_id)</code>, el índice de listado no empieza con las columnas de la FK.</details>

**Para pensar.** ¿Por qué esta migración es segura para un despliegue con rollback y cuál no lo sería?

---

### Paso F4. `POST /api/coach/athletes/{coachAthleteId}/notes` (~1 h)

- [ ] Hecho

**Concepto.**
- Validación de forma con la validación integrada de .NET 10: 400 `validation.failed` ([WebServiceCollectionExtensions.cs:30](../../src/RunFitPlatform.Api/Shared/Web/WebServiceCollectionExtensions.cs#L30)).
- Reglas de negocio en el handler: 422.
- Lo ajeno: 404.
- Resultados con `TypedResults`, sin excepciones para el flujo normal ([technical-design.md:329-361](../design/technical-design.md)).
- 201 con `Location` ([api-contracts.md:14](../design/api-contracts.md)), que apunta a la colección.
- Instantes con `TimeProvider` ([Program.cs:43](../../src/RunFitPlatform.Api/Program.cs#L43)).
- Nada de notas en los logs ([technical-design.md:371](../design/technical-design.md)).

**Tu tarea.** Seguí [la skill `nuevo-endpoint`](../../.claude/skills/nuevo-endpoint/SKILL.md) como lista de control, escribiendo vos cada paso:
- [ ] `Modules/Coaching/Features/Notes/AddCoachAthleteNote.cs`: `Request(Body)` con `IValidatableObject` que valide el texto **recortado** entre 1 y 2.000 caracteres (400 `validation.failed`). La regla del dominio queda como defensa: si salta, es un bug, no el flujo normal.
- [ ] Handler: relación propia (si no → 404 `coaching.coach_athlete_not_found`); relación activa (si no → 422 `coaching.relationship_inactive`); crear, guardar y devolver 201 con `{ id, body, createdAt }`.
- [ ] Agregá `RelationshipInactive` a `CoachingErrorCodes.cs` y registrá el endpoint en `CoachingModule`.

**Terminado cuando.** `dotnet build` regenera `openapi/v1.json` con el path y el cuerpo.

**Verificá.** `dotnet build` y `git diff src/RunFitPlatform.Api/openapi/v1.json`.

**Pedile a un agente.** "Usá security-reviewer para revisar el endpoint AddCoachAthleteNote."

<details><summary>Pista 1</summary>El orden de las verificaciones importa: primero "¿es tuya?" (404), después "¿está activa?" (422). Al revés, revelarías información sobre relaciones ajenas.</details>
<details><summary>Pista 2</summary><code>[ValidatableType]</code> sobre el <code>Request</code>. <code>StringLength</code> no atrapa el texto con solo espacios. Si lo dejás al dominio y este lanza una excepción, el resultado es un 500, no un 400. Por eso la validación de forma completa va en <code>Validate</code> de <code>IValidatableObject</code>.</details>
<details><summary>Pista 3</summary>Tipo de retorno posible: <code>Results&lt;Created&lt;Response&gt;, ProblemHttpResult&gt;</code>. Para el 422, <code>TypedResults.Problem</code> con <code>statusCode</code> y el <code>code</code> en <code>extensions</code>.</details>

**Para pensar.**
- ¿Qué pasa si otro entrenador hace POST con el id de una relación tuya?
- ¿Por qué devolvemos 404 y no 403?

---

### Paso F5. `GET /api/coach/athletes/{coachAthleteId}/notes` (~1 h)

- [ ] Hecho

**Concepto.** Las listas se paginan con `page` (desde 1) y `pageSize` (hasta 100), y responden `{ items, page, pageSize, totalCount }` ([api-contracts.md:12](../design/api-contracts.md)). Con la relación terminada se sigue pudiendo leer, porque el historial se conserva ([testing-strategy.md:46](../design/testing-strategy.md)).

**Tu tarea.**
- [ ] `Shared/Web/PagedResponse.cs`: `PagedResponse<T>(Items, Page, PageSize, TotalCount)`. Es la primera lista paginada del proyecto.
- [ ] `Modules/Coaching/Features/Notes/ListCoachAthleteNotes.cs`: `page = 1`, `pageSize = 20` (máximo 100), orden `CreatedAt` descendente y `Id` descendente. Relación ajena → 404.
- [ ] Registrá el endpoint en `CoachingModule`.

**Terminado cuando.** El path aparece en `openapi/v1.json` con los parámetros de paginación.

**Verificá.** `dotnet build` y `git diff src/RunFitPlatform.Api/openapi/v1.json`.

**Pedile a un agente.** "Usá security-reviewer para revisar ListCoachAthleteNotes."

<details><summary>Pista 1</summary>Primero verificá que la relación sea del entrenador. Una lista vacía no alcanza para distinguir "es tuya y no tiene notas" de "no es tuya".</details>
<details><summary>Pista 2</summary>El segundo criterio de orden (<code>Id</code>) hace que la paginación sea estable cuando dos notas tienen el mismo instante. Los UUID v7 ya son ordenables en el tiempo.</details>

**Para pensar.** ¿Qué pasaría con la paginación si se agregara una nota entre el pedido de la página 1 y el de la página 2?

---

### Paso F6. Autorización: matriz y `security-reviewer` (~0,5 h)

- [ ] Hecho

**Concepto.** Todo endpoint nuevo necesita su fila en la matriz; sin ella, CI falla ([CLAUDE.md](../../.claude/CLAUDE.md), Seguridad; [auth-and-authorization.md:91-104](../design/auth-and-authorization.md)).

**Tu tarea.**
- [ ] Dos filas en `AuthorizationMatrixTests` con el patrón `/api/coach/athletes/{coachAthleteId}/notes`:

  | Actor | POST | GET |
  |---|---|---|
  | Anónimo | 401 | 401 |
  | Alumno propio o ajeno | 403 | 403 |
  | Entrenador propio | 201 | 200 |
  | Entrenador ajeno | 404 | 404 |
  | Admin (sin 2FA) | 403 | 403 |

  El filtro antiforgery corre **dentro** del endpoint, después de la autorización. Por eso anónimos, alumnos y admin reciben 401 o 403 antes del filtro, y los clientes autenticados de la matriz tienen que mandar `X-XSRF-TOKEN`.

**Terminado cuando.** La matriz pasa y `security-reviewer` no reporta bloqueantes.

**Verificá.** `dotnet test` → en verde.

**Pedile a un agente.** "Usá security-reviewer para revisar el endpoint de notas: autorización, aislamiento entre entrenadores, filtro DataScope, que no se logueen notas y que Admin no pueda acceder."

<details><summary>Pista 1</summary>Si una fila de entrenador da 400 en lugar de 201 o 404, revisá que el cliente de ese actor mande la cabecera XSRF obtenida <em>después</em> del login.</details>

**Para pensar.** El módulo Admin puede depender de Coaching. ¿Qué impide hoy que lea las notas y cómo lo verificarías?

---

### Paso F7. Tests de integración de notas (~1 h)

- [ ] Hecho

**Concepto.** La prioridad de las pruebas es el aislamiento entre entrenadores y los permisos ([CLAUDE.md](../../.claude/CLAUDE.md), Pruebas; [testing-strategy.md:27-48](../design/testing-strategy.md)). Contra PostgreSQL real, con migraciones aplicadas desde cero ([ApiFixture.cs:34-42](../../tests/RunFitPlatform.Api.IntegrationTests/Infrastructure/ApiFixture.cs#L34-L42)).

**Tu tarea.** `tests/RunFitPlatform.Api.IntegrationTests/Coaching/CoachAthleteNotesTests.cs`:
- [ ] `Add_AsOwnCoach_Returns201WithLocation`
- [ ] `List_AsOwnCoach_ReturnsNewestFirstPaged`
- [ ] `Add_AsOtherCoach_Returns404AndInsertsNothing` (verificá que no quedó ninguna fila) y `List_AsOtherCoach_Returns404`
- [ ] `Add_ToOtherCoachEndedRelationship_Returns404`: prueba que el 404 va antes que el 422
- [ ] `TwoCoachesInSequence_EachSeesOnlyOwnNotes`: dos entrenadores seguidos contra la misma fábrica, para probar que el filtro no quedó congelado
- [ ] `Add_AsAthleteOfRelationship_Returns403` y `List_AsAthleteOfRelationship_Returns403`
- [ ] `Add_AsAnonymous_Returns401`
- [ ] `Add_AsCoachWithoutXsrf_Returns400`
- [ ] `Add_WithEmptyBody_Returns400ValidationFailed`, `Add_WithWhitespaceBody_Returns400` y `Add_WithBodyOver2000_Returns400`
- [ ] `Add_WithUnknownProperty_Returns400`: por ejemplo, un `coachId` en el cuerpo
- [ ] `Add_ToEndedRelationship_Returns422RelationshipInactive` y `List_EndedRelationship_Returns200`
- [ ] `List_WithPageSizeOver100_Returns400`
- [ ] Opcional: `Insert_NoteWithMismatchedCoach_IsRejectedByDatabase` ([testing-strategy.md:32](../design/testing-strategy.md))

**Terminado cuando.** `test-runner` reporta 0 fallos y 0 omitidos.

**Verificá.** `dotnet test` → en verde.

**Pedile a un agente.** "Usá test-runner para correr los tests de integración de Coaching."

<details><summary>Pista 1</summary>Cada test crea sus propios entrenadores, alumnos y relaciones con <code>TestUsers</code>: datos únicos por test.</details>
<details><summary>Pista 2</summary>Para el test de la FK compuesta, insertá con SQL directo (<code>ExecuteSqlRaw</code>) una nota con un <code>coach_id</code> distinto al de la relación y esperá una <code>PostgresException</code> de violación de FK.</details>

**Para pensar.** ¿Qué test fallaría si alguien sacara el filtro `DataScope` pero dejara la verificación del handler? ¿Y al revés?

---

### Paso F8. Contrato OpenAPI (~0,25 h)

- [ ] Hecho

**Concepto.** El contrato se genera en cada build ([RunFitPlatform.Api.csproj:8-10](../../src/RunFitPlatform.Api/RunFitPlatform.Api.csproj#L8-L10)) y se versiona. CI falla si el generado difiere del commiteado ([.github/workflows/ci.yml:47-52](../../.github/workflows/ci.yml#L47-L52); [testing-strategy.md:52](../design/testing-strategy.md)).

**Tu tarea.**
- [ ] `dotnet build`, revisá el diff de `openapi/v1.json` y commitealo junto con el código.

**Terminado cuando.** Un segundo `dotnet build` no deja cambios en `git status`.

**Verificá.** `dotnet build && git status --short src/RunFitPlatform.Api/openapi/v1.json` → sin salida después de commitear.

**Pedile a un agente.** "Usá explorer para listarme los paths y esquemas nuevos de openapi/v1.json respecto de chore/initial-structure."

<details><summary>Pista 1</summary>Si el esquema del 422 no aparece, revisá que el tipo de retorno del endpoint lo declare.</details>

**Para pensar.** ¿Para qué sirve versionar un archivo que se genera solo?

---

### Paso F9. Servicio de Angular (~0,5 h)

- [ ] Hecho

**Concepto.** Lecturas con `httpResource`, escrituras con `HttpClient`, rutas relativas `/api/...` ([CLAUDE.md](../../.claude/CLAUDE.md), Frontend). Mensajes en español desde el `code` ([error-messages.ts:5-18](../../web/src/app/core/errors/error-messages.ts#L5-L18)).

**Tu tarea.**
- [ ] En `features/coach/coach-api.ts`: lectura paginada de notas y alta de nota.
- [ ] Tipos nuevos en `core/api/api-types.ts` (E3).
- [ ] Mensajes para `coaching.relationship_inactive` y `coaching.coach_athlete_not_found` en `error-messages.ts`.

**Terminado cuando.** Lint y Vitest están en verde.

**Verificá.** `cd web && npm run lint && npm test`.

**Pedile a un agente.** "Usá explorer para mostrarme cómo se mapean los códigos de error en web/src/app/core/errors/error-messages.ts."

<details><summary>Pista 1</summary>No hace falta agregar la cabecera XSRF a mano: la pone el interceptor de <code>withXsrfConfiguration</code> en los POST a rutas relativas.</details>

**Para pensar.** ¿Por qué la cabecera XSRF protege contra CSRF si la cookie de sesión viaja igual en una petición de otro sitio?

---

### Paso F10. Sección "Notas" en la ficha (~1 h)

- [ ] Hecho

**Concepto.**
- Angular Material, Signal Forms, accesibilidad AA con etiquetas de texto.
- El editor del entrenador es *desktop-first* ([CLAUDE.md](../../.claude/CLAUDE.md), Frontend).
- El aviso de salud acompaña la decisión aprobada en la sección 4.

**Tu tarea.**
- [ ] `web/src/app/features/coach/athletes/athlete-notes.ts` (`cp-athlete-notes`), incluido en `athlete-detail-page.ts`.
- [ ] Formulario con área de texto, límite de 2.000 caracteres y contador, y el aviso visible "No registres datos de salud en las notas".
- [ ] Lista de la más nueva a la más vieja, con fecha formateada en `es-AR` y paginador.
- [ ] Formulario deshabilitado u oculto si la relación está terminada.

**Terminado cuando.** A mano: agregás una nota y aparece primera; con otra cuenta de entrenador no la ves.

**Verificá.** `cd web && npm run lint && npm run format:check && npm test` y prueba manual con `dev seed`.

**Pedile a un agente.** "Usá explorer para mostrarme cómo está configurado Angular Material en web/ (tema y módulos usados)."

<details><summary>Pista 1</summary>Después de agregar una nota, recargá el recurso de la lista en lugar de insertar la nota a mano en el arreglo.</details>
<details><summary>Pista 2</summary>Para el contador, un <em>signal</em> calculado sobre el valor del campo. El aviso de salud puede ser un <code>mat-hint</code> o un texto fijo encima del formulario.</details>

**Para pensar.** ¿Alcanza con ocultar el formulario si la relación está terminada? ¿Qué protege de verdad?

---

### Paso F11. Tests de frontend (~0,75 h)

- [ ] Hecho

**Concepto.** Vitest con `provideHttpClientTesting`. Archivos `*.spec.ts` al lado del componente, con `describe`/`it` en español (ejemplos: [app.spec.ts](../../web/src/app/app.spec.ts), [error-messages.spec.ts](../../web/src/app/core/errors/error-messages.spec.ts)).

**Tu tarea.**
- [ ] `athlete-notes.spec.ts`: envía el POST, muestra el aviso de salud, oculta el formulario con la relación terminada y traduce el 422.
- [ ] `coach-api.spec.ts` y `core/auth/coach-guard.spec.ts`.
- [ ] Opcional y solo local: un E2E de Playwright que use los datos de `dev seed`. No va a CI (ver sección 4).

**Terminado cuando.** `npm test` da 6 más los nuevos, en verde, y lint y Prettier pasan.

**Verificá.** `cd web && npm run lint && npm run format:check && npm test`.

**Pedile a un agente.** "Usá test-runner para correr los tests de frontend."

<details><summary>Pista 1</summary>Con <code>HttpTestingController</code> esperás la petición, verificás método y cuerpo, y respondés lo que quieras, incluido un <code>ProblemDetails</code> 422.</details>

**Para pensar.** ¿Qué cubre un test de frontend que no cubren los de integración del backend, y al revés?

---

### Paso F12. Revisión final y descripción del PR (~0,5 h)

- [ ] Hecho

**Concepto.** Antes de un PR se juntan las revisiones de seguridad, migraciones y tests ([la skill `revisar-pr`](../../.claude/skills/revisar-pr/SKILL.md)). La descripción explica el porqué, las migraciones y cómo se probó, y avisa si toca seguridad, datos de salud o contratos ([CLAUDE.md](../../.claude/CLAUDE.md), Calidad, Git y PR).

**Tu tarea.**
- [ ] Corré `revisar-pr`. Por E4, revisá el diff contra `chore/initial-structure`.
- [ ] Redactá la descripción con:
  - el porqué;
  - las 3 migraciones nuevas;
  - que toca seguridad (login, sesión, `DataScope`, matriz) y contratos de API;
  - las excepciones E1 a E4 y su vencimiento;
  - que las notas no son datos de salud y las medidas tomadas;
  - cómo se probó.

**Terminado cuando.** No quedan bloqueantes de ningún revisor y la descripción está lista. Mauro abre el PR desde GitHub; **no se mergea** hasta que la Fase 3 esté en `master` (E4).

**Verificá.** `git diff chore/initial-structure...HEAD --stat` muestra solo archivos de este ejercicio.

**Pedile a un agente.** "Usá la skill revisar-pr comparando contra chore/initial-structure."

<details><summary>Pista 1</summary>Separá el PR en commits con Conventional Commits (<code>feat(accounts): …</code>, <code>feat(coaching): …</code>, <code>test: …</code>, <code>docs: …</code>), aunque el merge sea por squash.</details>

**Para pensar.** ¿Conviene un solo PR con la Etapa 0 y la funcionalidad, o dos? ¿Qué pide CLAUDE.md?

---

### Paso F13. Documentación (~0,5 h)

- [ ] Hecho

**Concepto.** `docs/` es la fuente de verdad. Si cambia lo que describe, se actualiza en el mismo PR. Una decisión aprobada no se cambia en silencio ([CLAUDE.md](../../.claude/CLAUDE.md), Fuentes de verdad).

**Tu tarea.** Actualizá, o pedile a `docs-keeper` que lo haga y revisalo vos:

- [ ] **`docs/design/data-model.md`**
  - Quitar `coach_notes` de `coach_athletes` (l.60).
  - Anotar que `coach_id` y `athlete_id` apuntan a `identity.users` hasta que existan los perfiles, con el plan *expand/contract* (diagrama l.15-16).
  - Agregar las restricciones `ck_coach_athletes_status` y `ck_coach_athlete_notes_body_not_blank`.
  - Agregar la tabla `coaching.coach_athlete_notes` con su FK compuesta y su índice (sección coaching, l.51-63).
  - Agregar `coach_athlete_notes` al filtro `DataScope` de entrenador, aclarando que nunca pasa a la rama del alumno, y dejar explícito que `coach_athletes` hoy usa solo la rama de entrenador (l.104-109).
- [ ] **`docs/architecture/domain-model.md:15`**: quitar "notas privadas del entrenador" de `CoachAthlete` y referir a la entidad propia.
- [ ] **`README.md`** (Comandos habituales, l.50-66): agregar `dev seed`.
- [ ] **`docs/design/api-contracts.md`**
  - Reemplazar `PUT .../notes` por el `POST` y el `GET` paginado (l.44).
  - Anotar los campos diferidos de `GET /api/coach/athletes` y del detalle, y quitar las notas del detalle (l.42-43).
  - Anotar que `activeCoach` de `GET /api/auth/me` queda para el Hito 1 (l.25).
  - Agregar el límite "nota del entrenador: 1-2.000" (tabla l.146-162).
  - Documentar que el `Location` del 201 de notas apunta a la colección.
- [ ] **`docs/design/technical-design.md`**
  - Agregar los códigos `coaching.relationship_inactive` y `coaching.coach_athlete_not_found` (tabla l.343-352).
  - Registrar la decisión de datos únicos por test (l.461).
  - Actualizar el estado de la matriz con actores autenticados y de login y sesión (l.472).
  - Ubicar las implementaciones de `Contracts` (`AccountsQueries`) en §3.4 (l.226-230).
  - Documentar `ICoachOwned`, cómo se aplica el filtro y `Shared/Web/PagedResponse`.
  - Si se aprueba P2, cambiar la mención al interceptor de `created_at` y `updated_at` (l.270).
- [ ] **`docs/design/testing-strategy.md`**
  - Agregar la excepción E1 con su vencimiento (l.30).
  - Registrar la decisión de limpieza de datos (l.29).
  - Anotar que, mientras rija E3, los tipos TS se escriben a mano (l.52).
- [ ] **`docs/design/auth-and-authorization.md`**
  - Anotar el estado del filtro `DataScope` (solo la rama de entrenador) en "El rol no alcanza" (l.83-89).
  - Anotar que el login devuelve `requiresTwoFactor` pero el segundo factor llega en el Hito 1, y que ignora `RememberMe` para `PlatformAdmin`.
  - Agregar a la matriz (l.93-104) las filas de alumnos y notas.
- [ ] **`.claude/CLAUDE.md`**
  - En Comandos: `dotnet run --project src/RunFitPlatform.Api -- dev seed` (solo Development, E2).
  - En Frontend: Signal Forms también para formularios simples.
  - Nota de excepción temporal donde aplica cada una: E1 en Pruebas, E3 en Frontend, E4 en Estado del proyecto. No solo en Decisiones abiertas.
- [ ] **`docs/architecture/implementation-roadmap.md`**
  - Anotar que login, logout, `me`, `coach_athletes` y notas se adelantaron como ejercicio, y qué queda del Hito 0 y del Hito 1.
- [ ] **Nueva ADR** (o actualización aprobada) en `docs/architecture/architecture-decision-records.md`: notas del entrenador como entidad propia solo de alta, en lugar del campo `coach_notes`. Lo pide CLAUDE.md al cambiar una decisión de diseño; confirmá con Mauro si alcanza con actualizar `data-model.md`.

**Terminado cuando.** `docs-keeper` responde "sin cambios necesarios" al volver a revisar.

**Verificá.** `git diff chore/initial-structure...HEAD --stat -- docs .claude/CLAUDE.md`.

**Pedile a un agente.** "Usá docs-keeper para actualizar docs/ con los cambios del ejercicio de notas del entrenador: nueva tabla coach_athlete_notes, endpoints POST y GET de notas, login, logout, me, coach_athletes, comando dev seed y excepciones E1 a E4."

<details><summary>Pista 1</summary>Revisá lo que edite <code>docs-keeper</code>: no debe cambiar decisiones, solo reflejar las aprobadas. Si encuentra contradicciones, las reporta en PENDIENTE.</details>

**Para pensar.** ¿Qué pasaría dentro de seis meses si `data-model.md` siguiera diciendo `coach_notes varchar(4000)`?

---

## 7. Cierre

### Lista de verificación final

- [ ] Rama `feat/coach-notes` desde `chore/initial-structure`, sin mergear (E4)
- [ ] `dotnet build` y `dotnet format --verify-no-changes` en verde
- [ ] `dotnet test` en verde, sin tests omitidos
- [ ] `cd web && npm run lint && npm run format:check && npm test` en verde
- [ ] 3 migraciones nuevas revisadas por `migration-reviewer` (solo `CREATE`)
- [ ] Matriz de autorización con filas para login, logout, me, athletes, athlete y notes (POST y GET), con clientes autenticados que mandan XSRF
- [ ] Test de dos entrenadores seguidos que prueba que el filtro `DataScope` no quedó congelado
- [ ] `security-reviewer` sin bloqueantes
- [ ] Ningún `IgnoreQueryFilters` agregado
- [ ] El texto de las notas no aparece en logs (fuera de la consola de EF en Development)
- [ ] Las notas no aparecen en ningún `Contracts`
- [ ] `openapi/v1.json` regenerado y commiteado
- [ ] Excepciones E1, E2 y E3 marcadas en el código con su comentario
- [ ] `docs/` actualizado (paso F13)
- [ ] Descripción del PR lista (paso F12)

### Qué parte de la arquitectura tocó cada paso

| Paso | Capa o concepto |
|---|---|
| 0.1-0.2 | Entorno, monolito modular, tests de arquitectura |
| 0.3-0.4 | Identity, cookie, antiforgery, rate limiting, Minimal APIs |
| 0.5-0.6 | Testcontainers, `WebApplicationFactory`, matriz de autorización |
| 0.7, F1 | Dominio sin ASP.NET ni EF |
| 0.8, F2 | EF Core, filtro `DataScope`, claves alternativas y FK compuestas |
| 0.9, F3 | Migraciones compatibles hacia atrás |
| 0.10 | `Contracts` entre módulos |
| 0.11, F4, F5 | Casos de uso, `TypedResults`, `ProblemDetails`, 404 para lo ajeno, paginación |
| 0.12 | Herramientas de desarrollo con límite de entorno |
| F6, F7 | Autorización por recurso, pruebas de aislamiento |
| F8 | Contrato OpenAPI |
| 0.13-0.14, F9-F11 | Angular: sesión, XSRF, guards de UX, `httpResource`, Signal Forms, Material, Vitest |
| F12-F13 | Proceso de PR y documentación como fuente de verdad |

### Solución de referencia para comparar

Cuando termines, si querés comparar con otra implementación, pedí una solución de referencia en una rama aparte, **sin tocar la tuya**:

> "Creá la rama `ref/coach-notes` desde `chore/initial-structure`. Usá backend-dev para implementar los pasos 0.3 a 0.12 y F1 a F8 de docs/exercises/01-notas-del-entrenador.md, y frontend-dev para los pasos 0.13, 0.14 y F9 a F11. Respetá las decisiones y excepciones de la sección 4. No toques la rama feat/coach-notes."

Después: `git diff feat/coach-notes ref/coach-notes -- src web tests`.

---

## 8. Glosario

| Término | Significado en este proyecto |
|---|---|
| **Módulo** | Carpeta de `Modules/` (Accounts, Coaching, Planning, …) con su dominio, persistencia y endpoints. Todos viven en un solo proyecto .NET (ADR-004). |
| **`Contracts`** | Carpeta de un módulo con los únicos tipos que otros módulos pueden usar. |
| **Caso de uso** | Archivo de `Features/<Área>/` con una clase estática que anida `Request`, `Response`, `Handler` y `Map`. |
| **`ApiRouteGroups`** | Grupos de rutas (`/api`, `/api/auth`, `/api/coach`, `/api/me`, `/api/admin`) con su política y el filtro antiforgery. |
| **`IDataScope`** | Servicio por petición que dice quién es el usuario y qué datos puede ver (`CoachId`, `AthleteId`). |
| **Filtro `DataScope`** | Filtro global nombrado de EF Core que limita toda consulta al alcance del usuario. |
| **`ICoachOwned`** | Interfaz de `Shared` (creada en este ejercicio) que marca entidades con `CoachId` para aplicarles el filtro de entrenador. |
| **FK compuesta** | Clave foránea `(x_id, coach_id)` que impide en la base de datos mezclar datos de entrenadores. |
| **Relación (`CoachAthlete`)** | Vínculo entrenador-alumno, `active` o `ended`. Es la frontera de los datos (ADR-008). |
| **Matriz de autorización** | Test que enumera todos los endpoints y verifica el estado esperado para cada actor. |
| **Actor** | Rol de prueba en la matriz: anónimo, alumno propio, alumno ajeno, entrenador propio, entrenador ajeno, admin. |
| **`ProblemDetails`** | Formato de error (RFC 9457) con `traceId` y `code` `<módulo>.<motivo>`. |
| **Antiforgery / XSRF** | Protección CSRF: cookie `XSRF-TOKEN` legible por Angular más la cabecera `X-XSRF-TOKEN` en cada POST, PUT, PATCH y DELETE. |
| ***Expand/contract*** | Cambiar el esquema en dos migraciones (agregar y después quitar) para que la versión anterior siga funcionando. |
| **E1-E4** | Excepciones temporales a CLAUDE.md aprobadas para este ejercicio (sección 4). |
| **`dev seed`** | Comando de desarrollo (E2) que crea un entrenador, un alumno y su relación en la base local. |

---

## 9. Pendientes de decisión

Decisiones tomadas por defecto al preparar el ejercicio. Confirmalas o cambialas antes del paso correspondiente.

| # | Tema | Valor por defecto | Paso |
|---|---|---|---|
| P1 | ¿El cambio de `coach_notes` a `coach_athlete_notes` necesita una ADR nueva o alcanza con actualizar `data-model.md` y `api-contracts.md`? | Actualizar docs. La ADR queda a criterio de Mauro | F13 |
| P2 | `created_at` y `updated_at`: el interceptor está pendiente ([technical-design.md:270](../design/technical-design.md)) | Asignarlos a mano con `TimeProvider` | 0.7, F1 |
| P3 | Ubicación de las implementaciones de `Contracts` (`AccountsQueries`) | `Modules/Accounts/AccountsQueries.cs`, `internal` | 0.10 |
| P4 | `pageSize` por defecto de las notas | 20 (el doc solo fija el máximo de 100) | F5 |
| P5 | `activeCoach` en `GET /api/auth/me` choca con la regla de módulos (Accounts no depende de Coaching) | Se omite hasta el Hito 1 | 0.4 |
| P6 | Login de `PlatformAdmin`: sesión de 8 h y 2FA obligatoria | Fuera del ejercicio. El login devuelve `requiresTwoFactor` si corresponde e ignora `RememberMe` para el admin | 0.3 |
| P7 | FK de `coach_athletes` a `identity.users` con `ON DELETE RESTRICT`: la baja de cuenta con borrado físico va a fallar mientras existan relaciones | Se resuelve al implementar la baja de cuenta. Dejar nota en `data-model.md` o en la ADR de P1 | 0.8, F13 |
| P8 | Interceptor de `created_at`/`updated_at` previsto en [technical-design.md:270](../design/technical-design.md) | Igual que P2: asignación manual. Si se aprueba, se actualiza el doc en F13 | F13 |
