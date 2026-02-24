# Copilot code review instructions

You are reviewing a **PHP web application** built on Pulsar Framework (PHP 8.5+). It serves the Studio Camera product website, app API, camera compatibility database, user portal, and admin dashboard.

## Architecture

### Module boundaries

| Layer | Purpose | Key constraint |
|-------|---------|----------------|
| `app/controllers/` | HTTP controllers (HMVC) | Thin; delegate to services |
| `app/middleware/` | Request/response pipeline | No business logic |
| `app/services/` | Business logic | No direct database access; use repositories |
| `app/repositories/` | Data access | No HTTP or session concerns |
| `app/entities/` | Domain models | Plain objects; no framework deps |
| `app/jobs/` | Queue jobs | Idempotent; handle retries gracefully |
| `extensions/ext-cameras/` | Camera compatibility domain | Isolated; communicates via service interfaces |
| `extensions/ext-feedback/` | Feedback and beta program | Isolated; communicates via service interfaces |
| `extensions/ext-subscriptions/` | Subscription verification | Isolated; communicates via service interfaces |

### Key patterns

- **HMVC**: controllers organized by module, extensions register their own routes and views
- **DI**: constructor injection via Pulsar container. No service locators
- **Extensions**: manifest-based registration with service providers, routes, views, and migrations
- **Queue**: database-backed jobs for webhook processing, email, and notifications
- **Auth**: OAuth2 only (Google + Apple) via ext-social-sso. No password authentication
- **API**: JSON responses, Bearer token auth, HMAC request signing
- **i18n**: URL prefix routing (`/fr/`, `/nl/`, `/de/`), English at root. Translation files in `resources/lang/`

## Review focus areas

### Security (highest priority)

- **Never commit secrets**: API keys, OAuth credentials, webhook signing keys, `.env` files
- **All user input must be validated and sanitized** before use
- **Parameterized queries only**: no string concatenation in SQL
- **HMAC verification**: all API requests must pass HMAC signature check before processing
- **Webhook verification**: verify signatures from Google Play and App Store before processing events
- **OAuth state parameter**: must be validated to prevent CSRF on login flow
- **CSRF protection**: all form submissions must include CSRF tokens
- **Content Security Policy**: enforce strict CSP headers on all pages
- **Rate limiting**: enforce on all API endpoints and authentication routes

### Performance

- **N+1 queries**: flag any loop that executes individual queries instead of batch loading
- **Cache usage**: subscription verification results should be cached with appropriate TTL
- **Eager loading**: use eager loading for relationships displayed in lists
- **Image optimization**: all images served through the optimization pipeline
- **Database indexes**: queries used in API endpoints must have supporting indexes

### Correctness

- **Webhook idempotency**: every webhook handler must check for duplicate event IDs before processing
- **Subscription state machine**: verify that state transitions are valid (trial -> active -> expired, etc.)
- **Queue job retry**: jobs must be idempotent and handle partial failures gracefully
- **Translation completeness**: all user-facing strings must use translation functions, never hardcoded text
- **HTTP status codes**: API responses must use correct status codes (201 for creation, 404 for not found, etc.)

### Code quality

- **Sentence case always**: UI text capitalizes only the first word
- **`declare(strict_types=1)`**: must be present in every PHP file
- **No TODOs or placeholders** in production code
- **BEM naming**: CSS classes follow Block__Element--Modifier convention
- **Conventional Commits**: `<type>(<scope>): <summary>`
- **Types**: feat, fix, docs, perf, refactor, test, ci, build, chore, security
- **Scopes**: marketing, api, cameras, subscriptions, feedback, portal, admin, docs, infra, legal

## Testing

- PHPUnit for all tests
- Fake repositories for unit tests; no real database or network calls
- Integration tests for API endpoints and webhook handlers
- Deterministic tests: no real timeouts, seeded randomness
- Critical paths: OAuth flow, subscription verification, webhook processing, HMAC validation
