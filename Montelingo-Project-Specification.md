# Specifications, conventions and rules 

> Status: Foundation specification  
> Product phase: MVP for children aged 2–6  
> Delivery: Tablet-first Progressive Web App  
> Stack: Next.js, React, TypeScript, FastAPI, PostgreSQL, Docker, Hetzner

## 1\. Purpose of this Wiki

This document is the shared reference for product decisions, architecture, development rules, security, testing, deployment, and team collaboration\. It is written for developers, designers, content authors, reviewers, operators, and coding agents\.

This GitHub Wiki is the canonical source of truth for project documentation, including architecture rules and Architecture Decision Records\. The repository contains no documentation other than the root `README.md`, which links here; CI rejects any other committed Markdown file\. A pull request that changes behavior, architecture, contracts, or operational procedures must update the relevant Wiki page before it merges and link that page in its description\.

When this Wiki and implemented code disagree, stop and resolve the inconsistency through a pull request or Architecture Decision Record &#40;ADR&#41;\. Do not silently reinterpret an approved decision\.

---

## 2\. Product Overview

The application helps young children learn Montenegrin language and culture through spoken vocabulary, clear images, short games, repetition, and positive progress rewards\. It should feel like a playful journey through Montenegro rather than a textbook or tourism brochure\.

### 2\.1 Target audience

- MVP: children aged 2–6\.
- Later: two additional age phases using the same platform and reusable game engine\.
- Primary devices: iPad and Android tablets\.
- Delivery: browser and installable PWA only; native iOS and Android apps are outside the MVP\.

### 2\.2 Product world

A friendly illustrated eagle guides children across a map divided into three regions:

1. **The Coast** — Kotor, Budva, Bar, Ulcinj, Herceg Novi, the sea, boats, fish, beaches, weather, and coastal life\.
2. **Central Montenegro** — Podgorica, Cetinje, Nikšić, Lake Skadar, family, food, home, transport, markets, music, and celebrations\.
3. **The North and Mountains** — Žabljak, Kolašin, Pljevlja, Bijelo Polje, mountains, forests, rivers, snow, animals, and village life\.

Regions are content records, not hard\-coded application behavior\. Each region contains locations and chapters\. A chapter introduces approximately five words; a region contains approximately 15–20 words\.

### 2\.3 Learning loop

Each chapter follows a predictable loop:

1. Introduce a small group of words with images and audio\.
2. Practise through reusable games\.
3. Complete a mixed review challenge\.
4. Bring part of the map to life\.
5. Unlock the next chapter or region\.

The MVP game templates are:

- Listen and choose\.
- Image/word pairing\.
- Memory cards\.
- Sorting\.

### 2\.4 Gamification

- Completing chapters adds colour, animals, buildings, or animation to the relevant map area\.
- Completing a region awards one golden feather\.
- Collecting all three feathers unlocks a final celebration\.
- Rewards are predictable and connected to completed learning\.
- There are no lives, punishments, loot boxes, random rewards, streak pressure, leaderboards, or public comparison\.

### 2\.5 Experience principles

- Use minimal text and spoken instructions\.
- Use large, clear touch targets\.
- Make every essential function usable without a mouse or keyboard\.
- Allow repetition without penalty\.
- Treat an incorrect answer as another learning opportunity\.
- Never use colour as the only indicator of state\.
- Keep content culturally authentic and human\-reviewed\.
- Avoid generic Balkan visuals, excessive flags or political symbolism, and mixed language standards\.

---

## 3\. Confirmed Scope and Non\-goals

### 3\.1 MVP includes

- Next\.js/React installable PWA\.
- Feature\-complete iPadOS Safari/PWA and Android Chrome/PWA tablet experience\.
- FastAPI backend with versioned JSON API\.
- PostgreSQL persistence and explicit migrations\.
- One user account with exactly one learning profile\.
- Registration, email verification, login, logout, and password reset\.
- Three map regions and approximately 45–60 reviewed vocabulary items\.
- Four reusable games\.
- Progress, unlocks, feathers, and final celebration\.
- App\-author content administration and publishing\.
- Private media storage and controlled delivery\.
- CI, security controls, monitoring, backups, restore procedure, and rollback\.

### 3\.2 MVP excludes

- Separate parent and child profiles\.
- Profile switching or family groups\.
- User\-created or user\-edited curriculum\.
- Native mobile applications or native wrappers\.
- Additional age phases\.
- Real\-time multiplayer, chat, social profiles, or leaderboards\.
- GIS, Mapbox, or Leaflet mapping\.
- AI\-generated child\-facing content\.
- Advertising or behavioral profiling\.

---

## 4\. System Architecture

### 4\.1 Architecture style

The backend is a **modular monolith**\. The frontend is a single Next\.js application organized by feature/domain\. This keeps deployment simple while preserving clear boundaries for future growth\.

Do not introduce microservices, Kubernetes, event streaming, or distributed infrastructure without measured need and an approved ADR\.

### 4\.2 High\-level components

```mermaid
flowchart TD
    PWA["Next.js PWA"] --> API["FastAPI /api/v1"]
    API --> DB["PostgreSQL"]
    API --> MEDIA["Private object storage"]
    API --> MAIL["Email provider"]
    AUTHORS["Author administration"] --> API
```

### 4\.3 Repository structure

Recommended monorepo layout:

```text
/
├── apps/
│   ├── web/                  # Next.js PWA
│   └── api/                  # FastAPI modular monolith
├── packages/
│   └── api-client/           # Generated/validated TypeScript API client
├── infra/                    # Deployment and infrastructure configuration
├── tests/
│   └── e2e/                  # Cross-application Playwright tests
├── .github/
│   ├── workflows/
│   └── ISSUE_TEMPLATE/
├── README.md
└── docker-compose.yml
```

The final structure may differ only through an approved foundation decision\. Folder names should communicate ownership and dependency direction\. Project documentation \(architecture, ADRs, development, operations, product\) lives in this Wiki, not in the repository\.

### 4\.4 Dependency rules

- Features may depend on shared primitives; shared primitives must not depend on features\.
- Domain logic must not depend on Next\.js, FastAPI, SQLAlchemy, object storage, or email\-provider implementations\.
- Route handlers must not contain domain logic\.
- React components must not call raw API endpoints directly\.
- Database models must not be returned as API responses\.
- Provider\-specific objects must not cross provider adapters\.
- Circular imports and circular feature dependencies are prohibited\.

---

## 5\. Local Development

### 5\.1 Required tools

- Docker and Docker Compose\.
- Node\.js version pinned by the repository\.
- `pnpm` for JavaScript/TypeScript dependencies\.
- Python version pinned by the repository\.
- `uv` for Python dependencies and commands\.
- Git\.

Do not use mixed package managers\. Do not commit locally generated secrets or unreviewed lockfile replacements\.

### 5\.2 Environment configuration

Commit an `.env.example` containing names, descriptions, and safe example values\. Never commit real secrets\.

Expected configuration groups:

- Application environment and public URLs\.
- PostgreSQL connection\.
- Session signing/hashing configuration\.
- CSRF configuration\.
- Email provider configuration\.
- Object\-storage endpoint, bucket, and credentials\.
- Logging/monitoring endpoints\.
- Rate\-limit settings\.

Settings must be typed and validated at application startup\. Production startup must fail clearly when a required value is missing\.

### 5\.3 Local startup contract

The repository `README.md` must contain the exact commands to:

1. Install dependencies\.
2. Create local environment configuration\.
3. Start PostgreSQL and supporting services\.
4. Apply migrations\.
5. Seed safe development content\.
6. Start frontend and backend\.
7. Run all required checks\.

Commands shown in documentation must be executable and maintained\. Do not document commands that no longer exist\.

---

## 6\. Frontend Architecture and Conventions

### 6\.1 Technology rules

- Use Next\.js, React, and strict TypeScript\.
- Use the App Router unless an ADR explicitly approves another routing model\.
- Prefer server components for static/server\-rendered composition\.
- Add `use client` only when browser APIs, local interaction, or client state require it\.
- The PWA must remain feature\-complete on supported tablets\.

### 6\.2 Recommended frontend structure

```text
apps/web/src/
├── app/                      # Routes, layouts, metadata, route-level loading/errors
├── features/
│   ├── auth/
│   ├── map/
│   ├── learning/
│   ├── progress/
│   ├── profile/
│   ├── settings/
│   └── authoring/
├── components/
│   └── ui/                   # Reusable visual primitives only
├── lib/
│   ├── api/                  # Typed client integration
│   ├── audio/
│   ├── config/
│   └── validation/
├── generated/                # Generated code; never edited manually
├── styles/
└── test/
```

Each feature owns its components, hooks, state, schemas, adapters, and tests\. Move code into `components/ui` or general `lib` only after it is demonstrably reusable across features\.

### 6\.3 Component responsibilities

- One component has one clear reason to change\.
- Page components compose features; they do not contain game rules or API transformation logic\.
- Presentational components receive typed, domain\-appropriate props\.
- API response objects are converted by adapters before reaching presentation components\.
- Reusable components must expose behavior through stable props rather than importing feature state\.
- Prefer composition over large conditional components and boolean\-prop combinations\.
- Keep side effects in hooks/services, not render bodies\.
- Do not duplicate accessibility, audio, loading, or error behavior across games\.

### 6\.4 State management

Classify state before adding a library or store:

- URL state belongs in routing/search parameters\.
- Server state belongs in the agreed query/cache layer\.
- Form state remains local to the form when possible\.
- Short\-lived interaction state remains local to the component/game runtime\.
- Shared durable progress comes from the backend, not a global client\-only store\.

Do not copy server state into multiple stores\. Do not use global state as a shortcut around component design\.

### 6\.5 TypeScript rules

- `strict` mode is mandatory\.
- Unexplained `any`, `@ts-ignore`, and unsafe type assertions are prohibited\.
- Prefer `unknown` plus validation at external boundaries\.
- Use discriminated unions for game types and state machines\.
- Avoid enums when literal unions provide a clearer contract\.
- External API data must be runtime\-validated or produced by the generated API client\.
- Do not manually duplicate backend contracts without a documented reason\.

### 6\.6 Styling and responsive behavior

- Use project design tokens for colours, spacing, radii, typography, motion, and layers\.
- Avoid one\-off hard\-coded values when a token exists\.
- Design tablet\-first, then verify phone and desktop behavior\.
- Support safe areas, browser chrome, portrait, landscape, and installed standalone mode\.
- Touch targets must remain usable with imprecise input\.
- Hover can enhance but never unlock essential functionality\.

### 6\.7 Frontend file limits

- React component or custom\-hook source file: maximum 200 nonblank, noncomment lines\.
- Function/component/hook body: maximum 60 nonblank, noncomment lines\.
- Cyclomatic complexity: maximum 10 per function\.
- Generated code is exempt and must live in a clearly generated directory\.
- Exceptions require explanation in the pull request and reviewer approval\.

These limits are guardrails, not targets\. Do not split cohesive behavior into meaningless files merely to satisfy a count\.

### 6\.8 Frontend tests

- Unit\-test pure transformations and game rules\.
- Component\-test behavior, accessibility, audio states, touch actions, loading, and errors\.
- Use integration tests for feature/API adapter boundaries\.
- Use visual regression tests for the SVG map and important tablet breakpoints\.
- Use Playwright for critical browser/PWA journeys\.
- Avoid tests that assert internal implementation details\.

---

## 7\. Backend Architecture and Conventions

### 7\.1 Technology rules

- Use FastAPI with versioned `/api/v1` routes\.
- Use Pydantic models for validated transport and settings contracts\.
- Use PostgreSQL in development integration tests and production\.
- Use explicit database migrations; never rely on automatic schema creation in production\.
- Use a modular monolith with feature/domain boundaries\.

### 7\.2 Recommended backend structure

```text
apps/api/app/
├── main.py
├── core/
│   ├── config.py
│   ├── database.py
│   ├── errors.py
│   ├── logging.py
│   └── security.py
├── modules/
│   ├── auth/
│   ├── accounts/
│   ├── content/
│   ├── learning/
│   ├── progress/
│   ├── media/
│   └── authoring/
├── providers/
│   ├── email/
│   └── storage/
└── tests/
```

A module may contain:

```text
module/
├── router.py                 # HTTP transport only
├── schemas.py                # API request/response contracts
├── service.py                # Use cases and orchestration
├── repository.py             # Persistence operations
├── models.py                 # Persistence models
├── domain.py                 # Domain rules/value objects where needed
└── tests/
```

Do not create every file before it has a responsibility\. Split when responsibilities become distinct, not as ceremony\.

### 7\.3 Router rules

- Parse and validate transport input\.
- Resolve authenticated identity and dependencies\.
- Call one application/service use case\.
- Map the result into the response contract\.
- Do not contain SQL, progression rules, publishing rules, storage SDK calls, or email\-provider calls\.
- Do not catch broad exceptions merely to return HTTP 500\.

FastAPI route handlers have a maximum of 40 nonblank, noncomment lines\.

### 7\.4 Service and domain rules

- Services represent application use cases\.
- Domain rules must be testable without an HTTP request\.
- Transaction ownership must be explicit at the use\-case boundary\.
- Progress and reward operations must be idempotent\.
- Permission and publication checks are server\-side requirements, never UI assumptions\.
- Avoid hidden global state and import\-time side effects\.

### 7\.5 Repository rules

- Repositories own persistence queries and database\-specific behavior\.
- Repositories do not decide product rules\.
- Queries must be scoped to the authenticated account where required\.
- Avoid N\+1 queries and unbounded list endpoints\.
- Use database constraints for invariants such as one learning profile per account and unique idempotency keys\.
- Concurrency\-sensitive operations use transactions and appropriate locking/constraints\.

### 7\.6 Models and schemas

- Pydantic request/response models are public API contracts\.
- SQLAlchemy models represent persistence\.
- Domain objects represent business concepts when persistence and domain needs differ\.
- Do not return SQLAlchemy objects directly from endpoints\.
- Separate create, update, internal, and response schemas when their permissions differ\.
- Use timezone\-aware UTC timestamps at system boundaries\.
- Prefer UUID/opaque identifiers when IDs are exposed publicly\.

### 7\.7 Error handling

All API errors follow one envelope, for example:

```json
{
  "error": {
    "code": "content_not_available",
    "message": "The requested content is not available.",
    "request_id": "opaque-correlation-id",
    "details": null
  }
}
```

- Codes are stable and machine\-readable\.
- Child\-facing clients receive safe, simple messages\.
- Validation errors do not expose secrets or internals\.
- Unexpected errors are logged with correlation IDs\.
- Business exceptions map to HTTP responses in one central layer\.

### 7\.8 Backend file limits

- Python production module: maximum 300 nonblank, noncomment lines\.
- Function or method: maximum 60 nonblank, noncomment lines\.
- FastAPI route handler: maximum 40 nonblank, noncomment lines\.
- Cyclomatic complexity: maximum 10 per function\.
- Generated files, migrations, and data\-only fixtures are exempt\.
- Exceptions require pull\-request documentation and reviewer approval\.

### 7\.9 Backend tests

- Unit tests cover domain rules and pure services\.
- Integration tests use PostgreSQL for repositories, migrations, constraints, permissions, and concurrency\.
- Contract tests validate OpenAPI and shared error formats\.
- Security tests cover authentication, sessions, CSRF, rate limits, author permissions, and cross\-account access\.
- Tests must cover idempotent progress and reward submission\.
- Mock external email/storage providers at the adapter boundary, not internal domain logic\.

---

## 8\. API Conventions

### 8\.1 Versioning

- All application endpoints begin with `/api/v1`\.
- Breaking contract changes require a version or migration strategy\.
- Additive optional fields may remain within the same version after compatibility review\.
- The OpenAPI document is part of the public contract and is validated in CI\.

### 8\.2 Naming and JSON

- Use plural resource names where resources are exposed\.
- Use `snake_case` JSON fields unless an approved frontend\-generation decision requires another convention\.
- Use ISO 8601 UTC timestamps\.
- Use stable machine\-readable error codes\.
- Do not expose database table names, storage keys, internal paths, or provider errors\.

### 8\.3 Pagination and filtering

- Every potentially growing list is paginated\.
- Pagination has a safe default and enforced maximum\.
- Sorting and filtering fields are allow\-listed\.
- Do not accept arbitrary SQL\-like filter expressions\.

### 8\.4 Idempotency

Progress completion, offline synchronization, publishing, and other retryable mutations must define idempotency behavior\. Client\-generated idempotency keys are stored with database uniqueness protection where appropriate\.

### 8\.5 Generated frontend client

The frontend client is generated from or automatically validated against FastAPI OpenAPI\. Generated files:

- live in a dedicated generated directory;
- are never edited manually;
- are recreated through a documented command;
- are checked for uncommitted drift in CI when committed to the repository\.

---

## 9\. Database and Migration Rules

### 9\.1 Core data concepts

- Account\.
- One Learning Profile per Account\.
- Age Phase\.
- Region\.
- Location\.
- Chapter\.
- Vocabulary Item\.
- Media Asset\.
- Activity Definition and Version\.
- Publication Version\.
- Activity Attempt\.
- Chapter/Region Progress\.
- Reward/Feather Grant\.
- Author Role and Audit Event\.

### 9\.2 Migration rules

- Every schema change has an explicit migration\.
- Migrations are reviewed as production code\.
- CI upgrades a clean database to head and checks for missing model changes\.
- Destructive changes use expand/migrate/contract sequencing\.
- Long data migrations are separated from request\-serving startup\.
- A deployment runs migrations once through an explicit release step\.
- Downgrade/rollback implications are documented\.

### 9\.3 Data integrity

Use database constraints for critical invariants:

- One learning profile per account\.
- Unique verified account email where applicable\.
- Unique reward grant per profile and achievement\.
- Unique idempotency key within its scope\.
- Valid publication references\.
- Valid ordering and foreign\-key ownership\.

Application validation improves feedback; database constraints remain the final integrity layer\.

### 9\.4 Query rules

- Select only required data for high\-volume endpoints\.
- Avoid N\+1 queries\.
- Index actual query and constraint patterns\.
- Explain and measure nontrivial query changes\.
- Never return an unbounded content, account, progress, or audit list\.

---

## 10\. Authentication and Authorization

### 10\.1 Account model

- Each learner account has exactly one learning profile\.
- There are no separate parent and child profiles\.
- App authors are privileged internal roles, not learner subprofiles\.
- Public registration never grants author permissions\.

### 10\.2 Registration

1. User submits an email and password and accepts required terms/privacy information\.
2. FastAPI validates and hashes the password using the approved adaptive algorithm\.
3. A verification email is sent\.
4. Verification uses a random, short\-lived, single\-use token stored only in hashed form\.
5. Successful verification activates the account and creates exactly one learning profile transactionally\.

Registration responses must not leak sensitive internals\. Apply rate limits and abuse protection\.

### 10\.3 Login and sessions

- Use server\-managed sessions with a high\-entropy random token\.
- Send the session token only in a `Secure`, `HttpOnly`, appropriately `SameSite` cookie\.
- Do not store authentication tokens in `localStorage`\.
- Store only a hash of the session token server\-side\.
- Rotate the session after login and privilege changes\.
- Protect state\-changing requests against CSRF\.
- Use HTTPS in every nonlocal environment\.
- Rate\-limit login attempts without enabling account enumeration\.

### 10\.4 Forgot/reset password

1. User submits an email\.
2. The API always returns the same neutral response regardless of account existence\.
3. A random reset token is created, stored hashed, and sent by email\.
4. The token expires after 15–30 minutes and can be used only once\.
5. The new password is validated and hashed\.
6. Existing sessions are invalidated after reset\.
7. The user signs in again\.

Password\-reset endpoints are rate\-limited and audited without logging the token\.

### 10\.5 Author authorization

Recommended roles:

- `author_viewer`: view internal content\.
- `author_editor`: create and edit drafts\.
- `author_reviewer`: review and approve content\.
- `author_publisher`: publish or unpublish approved versions\.
- `admin`: manage author access and operational configuration\.

Author access is invite\-only and requires MFA\. Backend services enforce permissions for every privileged operation\. Hiding a button is not authorization\.

---

## 11\. Content and Publishing

### 11\.1 Content ownership

Authorized app authors dictate all curriculum content\. Learner accounts cannot create, edit, reorder, approve, publish, or delete curriculum\.

### 11\.2 Publishing states

- Draft\.
- In review\.
- Approved\.
- Published\.
- Archived\.

Transitions are server\-enforced\. Publishing validates required text, language standard, image, audio, game configuration, region/chapter placement, and reviewer approval\.

### 11\.3 Versioning

- Published content is immutable as a version\.
- Editing published content creates a new draft version\.
- Progress records retain the version used during the activity\.
- Archiving prevents new use without corrupting historical progress\.
- Replacing an asset does not silently rewrite old publication versions\.

### 11\.4 Cultural and language review

Before publication:

- Montenegrin language and pronunciation are reviewed by a named human reviewer\.
- Cultural representation is checked for authenticity and age suitability\.
- Images show one clear learning subject when used for vocabulary recognition\.
- Visuals avoid generic regional stereotypes and unnecessary political symbolism\.
- Audio is clear, consistently pronounced, and normalized to an agreed level\.

---

## 12\. Reusable Game Engine

### 12\.1 Shared activity lifecycle

All games use the same lifecycle:

```text
loading → introduction → ready → attempting → feedback → completed → submitted
```

The runtime owns loading, audio coordination, feedback, replay, completion, idempotent submission, error recovery, and telemetry\. Individual game components own only their interaction mechanic\.

### 12\.2 Configuration rules

- Game content comes from versioned API configurations\.
- Correct answers and distractors are validated before publication\.
- A game cannot reference draft, archived, or missing vocabulary/media\.
- Difficulty is configuration, not duplicated engine code\.
- Randomization must preserve a reproducible seed or enough context to diagnose a reported problem\.

### 12\.3 Feedback rules

- Never punish an incorrect choice\.
- Provide a gentle visual/audio cue and allow retry\.
- Do not remove progress or use lives\.
- Completion is awarded only when the configured learning goal is met\.
- Every success remains understandable with sound or animation disabled\.

### 12\.4 Interaction rules

- Support touch first\.
- Pairing and sorting must provide a tap\-based alternative to drag\-and\-drop\.
- Prevent inconsistent state during rapid taps and transitions\.
- Lock only the smallest necessary interaction during feedback\.
- Preserve progress during recoverable media/network errors\.

---

## 13\. SVG Map Contract

### 13\.1 Ownership

- Design owns illustration, visual hierarchy, layer organization, and agreed visual states\.
- Frontend owns state binding, interaction, accessibility, responsive behavior, and runtime animation orchestration\.
- Product/content own region/location meaning and unlock rules\.

### 13\.2 Required structure

The final SVG must provide:

- One stable `viewBox`\.
- Unique, stable IDs\.
- Clearly grouped regions and locations\.
- Separate interactive and decorative layers\.
- Named hooks for elements that change colour or animate\.
- No embedded scripts or external resource references\.
- No flattened interactive regions\.

Example:

```xml
<svg viewBox="0 0 1600 1000" role="img">
  <g id="region-coast">
    <g id="location-kotor">...</g>
    <g id="location-budva">...</g>
  </g>
  <g id="region-central">...</g>
  <g id="region-north">...</g>
</svg>
```

### 13\.3 Required states

- Locked\.
- Available\.
- Active/focused\.
- In progress\.
- Completed\.
- Loading/error fallback\.

State must not be indicated by colour alone\. The frontend derives state from server\-authoritative progress\.

### 13\.4 Integration strategy

Frontend development begins with a small contract\-compliant placeholder SVG while the designer creates the complete map\. The map adapter accepts typed state and event props\. The final SVG replaces the fixture without changing progression or domain logic\.

### 13\.5 SVG safety and quality

- Sanitize SVG before integration\.
- Remove scripts, event attributes, unsafe links, and external references\.
- Validate expected IDs in tests/build tooling\.
- Avoid unnecessary masks, clipping paths, and path complexity\.
- Test supported tablet sizes, zoom, orientation, reduced motion, and keyboard focus\.
- Add visual regression coverage for every important map state\.

---

## 14\. PWA and Tablet Requirements

### 14\.1 Supported experience

All MVP features must work in:

- Supported iPadOS Safari browser mode\.
- Supported iPadOS installed\-PWA mode\.
- Supported Android tablet Chrome browser mode\.
- Supported Android installed\-PWA mode\.
- Portrait and landscape orientations\.

The exact minimum OS/browser versions are recorded in a supported\-device matrix before release\.

### 14\.2 PWA requirements

- Valid web app manifest and icons\.
- Installable experience where supported\.
- Safe update strategy that avoids incompatible stale bundles\.
- Clear offline and update\-recovery states\.
- Authentication/API responses are never cached unsafely\.
- Current chapter assets may be cached within a bounded, versioned policy\.
- Service\-worker changes receive dedicated tests and release review\.

### 14\.3 Audio requirements

- Audio starts only after a valid user gesture when required by the browser\.
- Only one foreground voice prompt plays at a time\.
- Voice prompts take priority over effects and ambience\.
- Replay, mute, interruption, loading, and error behavior are centralized\.
- Critical completion feedback is also visual\.

### 14\.4 Offline progress

- Supported progress events may queue during brief interruptions\.
- Each queued event has a client\-generated idempotency key\.
- The server remains authoritative during synchronization\.
- Sign\-out/account switching clears or safely isolates queued data\.
- Offline mode is not advertised beyond what has been tested on each supported platform\.

---

## 15\. Media Storage and Delivery

### 15\.1 Storage

- Images and audio live in private S3\-compatible object storage\.
- Buckets are not public\.
- Credentials remain server\-side and outside Git\.
- Media is delivered through short\-lived signed access or a controlled endpoint\.
- Original, derived, and publication\-version relationships are recorded\.

### 15\.2 Upload security

- Allow\-list file types and verified content signatures\.
- Enforce size, dimensions, duration, and quantity limits\.
- Generate storage keys server\-side\.
- Scan uploads before approval/publication\.
- Never trust filenames or browser\-provided MIME types alone\.

### 15\.3 Optimization

- Generate responsive compressed image variants\.
- Validate audio format, loudness, duration, and silence\.
- Use immutable versioned asset keys for published content\.
- Apply safe cache headers\.
- Failed processing cannot result in published incomplete content\.

---

## 16\. Security and Privacy Rules

### 16\.1 General security

- HTTPS only outside local development\.
- Secrets outside Git, images, logs, and client bundles\.
- Least\-privilege application and infrastructure access\.
- PostgreSQL and internal services are not publicly reachable\.
- Validate every external input at the boundary\.
- Escape/render untrusted data safely\.
- Apply rate limits to authentication, email, media, and expensive endpoints\.
- Keep dependencies and base images patched\.

### 16\.2 Child privacy and data minimization

- Collect only data necessary for account operation and learning progress\.
- Do not collect precise location, advertising identifiers, open text, chat, public profiles, or unnecessary child data\.
- Do not use behavioral advertising\.
- Analytics use aggregated technical/product events without names, email addresses, raw identifiers, tokens, audio, or free text\.
- Retention, export, and deletion behavior are documented and tested\.
- Consent/privacy requirements are reviewed for intended launch markets before launch\.

### 16\.3 Logging redaction

Never log:

- Passwords or password hashes\.
- Session, verification, or reset tokens\.
- Authorization/cookie headers\.
- Object\-storage credentials or signed URLs\.
- Complete request bodies by default\.
- Email addresses or display names unless a reviewed operational need exists\.

### 16\.4 Dependency and container security

- Lock dependencies\.
- Run dependency and container vulnerability scans in CI\.
- Containers run as non\-root\.
- Use minimal multi\-stage production images\.
- Pin base\-image versions/digests according to the update policy\.
- High and critical findings block release unless formally reviewed and accepted\.

---

## 17\. Testing Strategy

### 17\.1 Test layers

|Layer      |Purpose                                                              |
|-----------|---------------------------------------------------------------------|
|Unit       |Pure rules, transformations, progression, validation                 |
|Component  |React behavior, accessibility, touch, audio, game states             |
|Integration|PostgreSQL repositories, migrations, auth, permissions, providers    |
|Contract   |OpenAPI and frontend/backend compatibility                           |
|End-to-end |Complete learner, account, author, and recovery journeys             |
|Visual     |SVG map and tablet layouts/states                                    |
|Security   |Auth, CSRF, rate limits, authorization, isolation, SVG/media handling|
|Performance|API capacity, database behavior, media and web performance           |

### 17\.2 Critical E2E journeys

- Register, verify email, sign in, remain signed in, sign out\.
- Request and complete password reset\.
- Launch directly into the single learning profile\.
- Select a region and chapter\.
- Hear and replay vocabulary audio\.
- Complete all four games\.
- Complete a chapter and receive map progress\.
- Complete a region and receive exactly one feather\.
- Resume progress after reload/device change\.
- Queue and safely synchronize supported offline progress\.
- Deny cross\-account data access\.
- Prevent learner access to author operations and draft content\.
- Author creates, reviews, approves, publishes, and archives content\.
- Export and delete an account\.

### 17\.3 Test quality rules

- Tests must be deterministic\.
- Do not disable flaky tests; assign an owner and fix or quarantine transparently\.
- Test names describe behavior and expected outcome\.
- Mock only at genuine external boundaries\.
- Integration tests use PostgreSQL rather than substituting SQLite\.
- Every production bug receives a regression test when practical\.

---

## 18\. CI and Pull\-request Gates

GitHub Copilot is not required\. GitHub Actions or an approved equivalent runs CI\.

### 18\.1 Frontend CI

- Formatting check\.
- ESLint, including size/complexity rules\.
- Strict TypeScript check\.
- Unit/component tests\.
- Production Next\.js build\.
- Generated API client drift check\.

### 18\.2 Backend CI

- Formatting check\.
- Lint and size/complexity checks\.
- Static type checking\.
- Unit and PostgreSQL integration tests\.
- Migration upgrade/check\.
- OpenAPI generation/contract validation\.

### 18\.3 Cross\-system CI

- Critical Playwright journeys\.
- Docker image builds\.
- Dependency and container vulnerability scans\.
- Documentation/link checks\.

Pull requests must pass all required CI checks before merging\. Branch protection should enforce this where supported by the GitHub plan; otherwise, the same rule remains a documented team requirement\.

The production server does not run the complete test suite on container startup\. It runs health checks; full validation occurs before deployment\.

---

## 19\. Docker and Deployment

### 19\.1 Container rules

- Use separate multi\-stage production images for web and API\.
- Run as non\-root\.
- Keep build tools out of runtime images\.
- Define liveness/readiness checks\.
- Handle graceful shutdown\.
- Do not bake secrets into image layers or build arguments\.
- Pin and regularly update base images\.

### 19\.2 Initial Hetzner topology

The initial production topology may use one appropriately sized Hetzner VPS with:

- Reverse proxy and automatic HTTPS\.
- Next\.js container\.
- FastAPI container\.
- PostgreSQL restricted to internal access\.
- Optional worker only when background work requires it\.
- Private object storage for media\.
- Encrypted off\-server PostgreSQL backups\.

The one\-server deployment is an initial topology, not permission to ignore isolation, backups, monitoring, or an upgrade plan\.

### 19\.3 Deployment flow

1. CI validates the commit\.
2. Versioned images are built and scanned\.
3. Database migration compatibility is checked\.
4. Deployment pulls the approved immutable version\.
5. Migrations run once as an explicit release step\.
6. Services start and readiness is verified\.
7. Smoke tests validate critical paths\.
8. Failed verification triggers documented rollback/mitigation\.

### 19\.4 Rollback

- Keep the last healthy application image available\.
- Prefer backward\-compatible database changes\.
- Document when application rollback is unsafe after a migration\.
- Never improvise destructive database rollback during an incident\.
- Verify recovery using health and smoke tests\.

### 19\.5 Backups

- PostgreSQL backups are automated, encrypted, and stored off\-server\.
- Retention and recovery objectives are documented\.
- Backup failure alerts an owner\.
- Restore is tested periodically in an isolated environment\.
- A backup is not considered valid until restoration has been demonstrated\.

---

## 20\. Observability and Operations

### 20\.1 Structured logging

- Use structured JSON logs in production\.
- Include timestamp, severity, service, environment, version, request ID, route, outcome, and duration where relevant\.
- Correlate frontend/API/provider failures without logging sensitive data\.
- Use stable event names and error codes\.

### 20\.2 Health and readiness

- Liveness shows whether the process is alive\.
- Readiness shows whether the instance can safely serve traffic\.
- Readiness checks required dependencies without exposing credentials or topology\.
- Deployment automation uses readiness, not a fixed sleep\.

### 20\.3 Metrics

Track at minimum:

- Request rate, latency, and error rate\.
- Container CPU, memory, restarts, and disk pressure\.
- PostgreSQL connections, latency, locks, and storage\.
- Authentication and email failure rates\.
- Media processing/delivery failures\.
- Offline synchronization failures\.
- Backup success and restore\-test status\.
- Privacy\-preserving aggregate chapter/game completion outcomes\.

### 20\.4 Alerts and runbooks

Every critical alert has an owner, severity, threshold, and linked runbook\. Runbooks include diagnosis, safe mitigation, escalation, recovery verification, and follow\-up actions\.

Required runbooks include failed deployment, API outage, database saturation, disk pressure, certificate failure, broken media, object\-storage outage, email\-provider outage, failed backup, and database restore\.

---

## 21\. Git and Collaboration Conventions

### 21\.1 Issues

- Every task links to an epic\.
- Issues state outcome, scope, dependencies, acceptance criteria, test expectations, and documentation impact\.
- Split work that cannot be reviewed safely in one pull request\.
- Do not hide required production work under vague “polish later” tasks\.

### 21\.2 Branches and commits

- Use short\-lived branches\.
- Keep commits coherent and reviewable\.
- Do not mix unrelated refactors with feature work\.
- Never rewrite shared history without team agreement\.
- Do not commit secrets, generated local state, or personal data\.

### 21\.3 Pull requests

Every pull request must include:

- Linked issue\.
- Summary of behavior and architecture changes\.
- Test evidence and commands run\.
- Screenshots/video for relevant UI changes\.
- Migration and rollback impact\.
- Security/privacy impact\.
- Documentation updates\.
- Known limitations or follow\-up tasks\.

At least one developer other than the author reviews production code\. Sensitive authentication, authorization, data deletion, migrations, and infrastructure changes require a reviewer who understands that area\.

### 21\.4 Reviews

Review for correctness, maintainability, contracts, permissions, accessibility, performance, test quality, documentation, and operational impact—not only formatting\.

Do not approve because an AI agent generated the code or reported that tests pass\. Inspect the diff and rely on reproducible checks\.

---

## 22\. Coding\-agent Rules

Claude and other coding agents must follow the same rules as developers\.

### 22\.1 Required agent behavior

- Work on one issue at a time\.
- Read the relevant local instructions and nearby code before editing\.
- Preserve unrelated changes\.
- Match the nearest established project pattern\.
- Respect module boundaries and file/function limits\.
- Add or update tests for changed behavior\.
- Update affected documentation and OpenAPI contracts\.
- Explain migrations, security/privacy changes, and operational effects\.
- Run the exact repository validation commands\.
- Report failures truthfully\.

### 22\.2 Prohibited agent behavior

- Do not weaken or disable lint, type, test, security, or migration checks to make CI pass\.
- Do not add dependencies without explaining the need and checking existing capabilities\.
- Do not introduce new architecture without an ADR/review\.
- Do not expose secrets or copy production data\.
- Do not silently exceed code\-size limits\.
- Do not claim success when validation was skipped or failed\.
- Do not perform unrelated cleanup in a task\-focused pull request\.

### 22\.3 Validation authority

Agent output is a proposed change\. Human review and CI are the verification authority\. Production deployment requires the same checks regardless of whether code was written manually or with an agent\.

---

## 23\. Architecture Decision Records

Create an ADR for decisions that materially affect structure, security, data, deployment, or team conventions\. ADRs are Wiki pages named `ADR-NNNN-Short-Title` and are listed on the [Home](Home#architecture-decision-records) page\.

### ADR template

```markdown
# ADR-NNN: Decision title

## Status
Proposed | Accepted | Superseded | Rejected

## Context
What problem or constraint requires a decision?

## Decision
What has been decided?

## Alternatives considered
What reasonable alternatives were evaluated?

## Consequences
What becomes easier, harder, required, or intentionally unsupported?

## Migration/rollout
How will the decision be introduced safely?
```

Initial ADR candidates:

- Modular monolith and monorepo structure\.
- Server\-managed cookie sessions\.
- Single learning profile per account\.
- OpenAPI\-driven frontend client\.
- PWA\-only, tablet\-first delivery\.
- SVG adapter contract\.
- Content/version/publishing model\.
- One\-VPS Hetzner production topology and scaling boundary\.

---

## 24\. Definition of Done

A task is done only when all applicable items are true:

- Acceptance criteria are satisfied\.
- Code follows frontend/backend boundaries and conventions\.
- File, function, and complexity limits pass\.
- Types and public contracts are explicit\.
- Unit/integration/component/E2E tests are added at the correct level\.
- Formatting, lint, type checks, tests, builds, migrations, and scans pass\.
- Accessibility and supported tablet behavior are verified where relevant\.
- Security, privacy, permissions, and data isolation are reviewed\.
- Errors, logs, metrics, and recovery behavior are considered\.
- Migrations are explicit and deployment/rollback impact is documented\.
- Documentation, Wiki links, OpenAPI, and agent instructions are updated when affected\.
- No unrelated changes or hidden follow\-up requirements remain\.
- A reviewer approves the pull request\.

An epic is done only when its functionality is integrated, observable, recoverable, documented, and validated—not merely when its main UI appears to work\.

---

## 25\. Production Release Checklist

Before the MVP release:

- Product scope and non\-goals are approved\.
- All P0 issues and required P1 release capabilities are complete\.
- Final SVG passes contract, safety, responsiveness, and visual\-state tests\.
- All vocabulary, images, audio, activities, and cultural content are human\-reviewed and published\.
- Critical E2E journeys pass on supported iPadOS and Android tablet devices\.
- Authentication, author MFA, permissions, CSRF, rate limits, export, and deletion are verified\.
- Performance and capacity tests identify safe launch limits and rescale thresholds\.
- Dependency/container scans meet release policy\.
- Production HTTPS, secrets, firewall, and internal database access are verified\.
- Database migrations, backup success, restore test, and rollback procedure are verified\.
- Logs, metrics, dashboards, alerts, and runbooks are active\.
- A stabilization window is complete with no unresolved release blockers\.
- Product, design, content, frontend, backend, and operations owners approve release\.

---

## 26\. Documentation Ownership

|Area            |Required documentation                                          |
|----------------|----------------------------------------------------------------|
|Product         |Scope, learning loop, regions, game rules, non-goals            |
|Design          |Tokens, components, tablet behavior, SVG contract, accessibility|
|Frontend        |Structure, state, API adapters, PWA/audio, testing              |
|Backend         |Modules, services, repositories, API/errors, auth, testing      |
|Data            |Schema, constraints, migrations, retention, deletion            |
|Content         |Vocabulary standard, assets, review, publishing, versioning     |
|Operations      |Docker, deployment, rollback, backups, monitoring, runbooks     |
|Security/privacy|Threats, controls, data inventory, access, incident handling    |

Ownership means keeping documentation correct as implementation changes\. It does not mean one person writes every page\.

---

## 27\. Glossary

- **Account:** Authenticated user record that owns exactly one learning profile\.
- **Learning profile:** Progress and experience settings for the account; not a separate login\.
- **Author:** Privileged internal user permitted to work with curriculum content\.
- **Publication version:** Immutable approved content snapshot visible to learners\.
- **Region:** One of the three top\-level map areas\.
- **Location:** Clickable cultural/natural place within a region\.
- **Chapter:** Small learning unit that introduces approximately five words\.
- **Activity:** One configured instance of a reusable game type\.
- **Attempt:** A learner interaction record used to produce progress safely\.
- **Golden feather:** Reward granted once after completing a region\.
- **PWA:** Installable web application delivered through the browser\.
- **Idempotency:** A retry property that prevents the same mutation from being applied twice\.
- **ADR:** Version\-controlled record of an important architecture decision\.