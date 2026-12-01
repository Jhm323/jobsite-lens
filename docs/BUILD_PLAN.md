# Jobsite Lens — Build Plan

Translate construction plans and jobsite text into a worker's chosen language.
Phone first, then camera glasses, then safety-rated (PPE) glasses with lens displays.

Each numbered step is one small, reviewable unit of work that ends in a commit.
Work proceeds in order; a step is done only when its "Done when" checks pass in CI.

## Guiding principles

- **Safety first.** A wrong translation on a jobsite can hurt someone. Numbers,
  dimensions, units and warnings are never paraphrased, and every translation
  that can't be verified is flagged to the user.
- **Secure by default.** No secrets in the app. All input is validated. Client
  drawings are confidential: images are not stored unless an org opts in.
- **Built to scale.** Stateless API, horizontal scaling, caching, rate limits
  and usage metering from the start.
- **Hardware-agnostic.** The app talks to `CaptureSource` and `OutputSink`
  interfaces, so phone camera → glasses camera and screen → lens → audio are
  swaps, not rewrites.
- **Language is a setting.** No language is hardcoded; Spanish is the first
  supported pack.

## Stack

| Layer | Choice | Why |
| --- | --- | --- |
| Monorepo | pnpm workspaces + Turborepo | Shared types, one CI, cached builds |
| Language | TypeScript (strict) everywhere | One language across app, server, shared |
| Mobile | Expo (React Native) | iOS + Android from one codebase, OTA updates |
| API | Node + Fastify | Fast, schema-first, mature plugin ecosystem |
| Validation | Zod (shared schemas) | One contract for client and server |
| Database | Postgres + Drizzle ORM | Relational data, typed migrations |
| Cache / limits | Redis | Translation cache, rate limiting |
| AI | Claude API behind a provider interface | Vision + translation in one call; swappable |
| Offline | On-device OCR + on-device translation model | Works in dead zones |
| Observability | OpenTelemetry + Sentry + pino logs | Traces, errors, structured logs |
| CI | GitHub Actions | Lint, typecheck, test, secret scan on every PR |

## Repo layout

```
jobsite-lens/
  apps/
    mobile/        Expo app
    server/        Fastify API
  packages/
    shared/        Zod schemas, API types, language registry
    config/        Shared tsconfig, eslint, prettier
  docs/
    BUILD_PLAN.md
    adr/           Architecture decision records
```

## Phase 0 — Foundation

1. **Monorepo scaffold.** pnpm workspaces, Turborepo, `.nvmrc`, `.editorconfig`,
   `.gitignore`, root README.
   Done when: `pnpm install` and `pnpm turbo run build` succeed on a clean clone.
2. **Shared tooling config.** `packages/config` with strict tsconfig base,
   ESLint (typescript-eslint, import order), Prettier.
   Done when: `pnpm lint` and `pnpm typecheck` pass across the workspace.
3. **Test harness.** Vitest configured at root with a sample test.
   Done when: `pnpm test` runs and reports coverage.
4. **CI pipeline.** GitHub Actions running lint, typecheck, test on every PR;
   gitleaks secret scanning; Dependabot for dependencies and actions.
   Done when: a PR shows all checks green.
5. **Pre-commit hooks.** Husky + lint-staged (format, lint staged files,
   gitleaks on staged diff).
   Done when: committing a file with a lint error is blocked.
6. **Architecture docs.** ADR template plus ADR-001 (architecture overview) and
   a threat model (`docs/THREAT_MODEL.md`).
   Done when: docs reviewed and merged.

## Phase 1 — Shared contract

7. **Language registry.** `packages/shared/languages` with code, display names,
   text direction, TTS support and offline-pack availability. Spanish enabled.
   Done when: unit tests cover lookup and unsupported codes.
8. **API schemas.** Zod schemas for `TranslateRequest`, `TranslateResponse`
   (original text, translation, flags, source: `cloud` | `offline`) and a
   standard error envelope.
   Done when: types are exported and both apps can import them.
9. **Glossary format.** Schema for trade-term glossaries per language
   (e.g. rebar → varilla), plus a seed Spanish glossary.
   Done when: seed glossary validates against the schema in tests.

## Phase 2 — API server

10. **Server skeleton.** Fastify app, `/health` and `/ready` routes, graceful
    shutdown.
    Done when: integration test hits `/health`.
11. **Config + secrets.** Environment loaded and validated with Zod at startup;
    the server refuses to boot on missing or invalid config. `.env.example`
    committed, real `.env` ignored.
    Done when: tests cover missing and malformed config.
12. **Structured logging.** pino with request IDs and redaction of auth
    headers, tokens and image payloads.
    Done when: a test asserts secrets never appear in log output.
13. **Security middleware.** Helmet headers, CORS allowlist, request body size
    limits, consistent error handler (no stack traces to clients).
    Done when: tests cover oversize payloads and unknown origins.
14. **Translate endpoint (stub).** `POST /v1/translate` validates input
    (image type, size, dimensions, target language), strips EXIF/location
    metadata, returns a stubbed response.
    Done when: tests cover valid input, each rejection case and EXIF removal.
15. **Translation provider interface.** `TranslationProvider` interface with a
    fake implementation for tests.
    Done when: endpoint uses the interface; tests use the fake.
16. **Claude provider.** Implementation calling the Claude API with the image,
    target language and glossary; structured JSON output; timeouts, retries
    with backoff, and circuit breaking.
    Done when: contract tests pass against recorded responses; no live calls in CI.
17. **Safety validator.** Checks every translation before it is returned:
    all numbers, dimensions, units and callout IDs in the source appear
    unchanged in the output; safety terms (danger, warning, do not, load,
    voltage, etc.) trigger a "verify with supervisor" flag; low model
    confidence is surfaced.
    Done when: tests cover altered numbers, dropped units and safety terms.
18. **Authentication.** User sign-in with short-lived access tokens and
    refresh tokens; org (company) membership. Every route except health
    requires auth.
    Done when: tests cover unauthenticated, expired and wrong-org requests.
19. **Database.** Postgres + Drizzle: `orgs`, `users`, `glossaries`,
    `translation_events` (metadata only, no images by default). Migrations
    run in CI.
    Done when: migrations apply cleanly to an empty database in CI.
20. **Rate limiting + usage metering.** Per-user and per-org limits in Redis;
    usage recorded per request for cost tracking.
    Done when: tests confirm 429 responses past the limit.
21. **Translation cache.** Cache results by image hash + language + glossary
    version so re-scanned sheets cost nothing.
    Done when: tests show a second identical request skips the provider.
22. **Observability.** OpenTelemetry traces, Sentry error reporting, metrics
    for latency, provider errors, cache hit rate and safety flags.
    Done when: a staging request shows a full trace.
23. **Containerize + staging deploy.** Dockerfile (non-root user, minimal
    image), staging environment, CD from `main`.
    Done when: staging `/health` responds and a smoke test passes.

## Phase 3 — Mobile app

24. **Expo scaffold.** Expo app in `apps/mobile`, strict TS, navigation, shared
    package wired in.
    Done when: the app runs on iOS and Android simulators.
25. **Jobsite UI foundation.** Theme with high contrast, large glove-friendly
    touch targets, readable in sunlight; base components (Button, Screen,
    Banner).
    Done when: components have tests and meet accessibility checks.
26. **Hardware interfaces.** `CaptureSource` and `OutputSink` interfaces with
    phone camera and on-screen implementations.
    Done when: screens depend only on the interfaces.
27. **Auth flow.** Sign-in, secure token storage (Keychain / Keystore),
    sign-out, session expiry handling.
    Done when: tokens never touch plain storage; tests cover expiry.
28. **Language settings.** Pick target language; persist the choice;
    language-pack download prompt.
    Done when: choice persists across restarts.
29. **Capture screen.** Camera, tap-to-capture, crop, on-device compression,
    EXIF stripped before upload.
    Done when: captured image meets server limits.
30. **API client.** Typed client from shared schemas, auth refresh, retries,
    timeouts, clear error states.
    Done when: tests cover network loss and 401/429/500 responses.
31. **Result screen.** Original next to translation; cloud/offline badge;
    safety flags shown prominently and never hidden.
    Done when: a flagged result can't be shown without its warning.
32. **Offline mode.** On-device OCR plus offline translation model; automatic
    fallback when there is no signal; results marked "offline — verify".
    Done when: airplane-mode test produces a marked translation.
33. **Audio output.** Text-to-speech as an `OutputSink`, routed to any
    Bluetooth headset, including bone conduction.
    Done when: translation plays through a paired headset.
34. **App UI translation.** The app's own menus available in each supported
    language.
    Done when: switching device language switches the UI.
35. **End-to-end tests + beta.** Maestro E2E flows; TestFlight and Play
    internal testing builds via EAS.
    Done when: beta build installed on a real device.

## Phase 4 — Plan sets and pilot

36. **Plan-set pre-translation.** Upload a PDF plan set; server translates
    sheet by sheet in background jobs; phone matches a captured sheet to
    its cached translation.
    Done when: a scanned sheet returns its cached translation offline.
37. **Org admin.** Manage users, languages and the company glossary.
    Done when: glossary edits change translation output.
38. **Field pilot.** One crew, one project, two to four weeks; collect accuracy
    reports and safety-flag feedback; tune the glossary and prompts.
    Done when: pilot report written with go/no-go for hardware.

## Phase 5 — Hardware

39. **Camera glasses.** `CaptureSource` for off-the-shelf camera glasses over
    BLE / Wi-Fi Direct.
40. **Lens display.** `OutputSink` for a glasses display dev kit.
41. **PPE prototype.** Custom frames meeting ANSI Z87.1 impact rating;
    hard-hat compatible; physical button control; dust and sweat resistance.
42. **Certification + manufacturing plan.**

## Cross-cutting rules (apply to every step)

- TypeScript strict; no `any` without a comment explaining why.
- Every feature and bug fix ships with tests.
- No secrets in code or the app bundle; environment variables only.
- Validate all external input; parameterized queries only.
- Small, focused commits; one-line messages under 50 characters.
- Dependencies added only when needed, and reviewed in the PR.
- Client drawings are confidential: no image retention by default,
  encryption in transit and at rest, and a documented data retention policy.
