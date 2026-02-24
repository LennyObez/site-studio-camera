# Contributing

Thanks for your interest in contributing to the Studio Camera website.

This project is a PHP web application built on Pulsar Framework, serving the marketing site, app API, camera compatibility database, user portal, and admin dashboard. We care about correctness, security, performance, and keeping the codebase clean, and we expect contributions to meet those standards.

## Ground rules

- No placeholders. No TODOs. No "example-only" code in production paths.
- `declare(strict_types=1);` in all PHP files.
- Prefer TypeScript for all new JavaScript code.
- HTML5 semantic markup only; accessibility-first (WCAG-driven patterns).
- English only for code, comments, and documentation.
- Sentence case everywhere. Capitalize only the first word.

## Repository layout

```
app/
  controllers/         HTTP controllers (HMVC)
  middleware/          Request/response middleware
  jobs/                Queue jobs (webhook processing, notifications)
  entities/            Domain entities
  repositories/        Data access layer
  services/            Business logic services
extensions/
  ext-cameras/         Camera compatibility database
  ext-feedback/        Feedback pipeline and beta program
  ext-subscriptions/   Subscription verification and webhooks
resources/
  views/               Blade templates
  css/                 Stylesheets (BEM)
  js/                  Client-side scripts
  lang/                Translation files (en, fr, nl, de)
config/                Application configuration
database/
  migrations/          Database migrations
  seeders/             Seed data (camera brands, models)
tests/                 PHPUnit tests
docs/
  adr/                 Architecture decision records
public/                Web root (index.php, assets)
```

## Coding standards

### PHP

- Every PHP file must start with:

```php
<?php
declare(strict_types=1);
```

- Prefer explicit dependencies (constructor injection).
- Avoid hidden global state and service locators.
- Public APIs must be typed and documented.
- Exceptions must be typed; no silent failures.
- If a change impacts a hot path, include a benchmark note.

### HTML / CSS

- HTML5 semantic markup only.
- Accessibility is mandatory: keyboard support, correct labels and focus behavior, minimal and correct ARIA usage.
- CSS follows BEM naming convention.
- Use Pulsar UI design tokens for colors, spacing, and typography.

### Architecture

- HMVC with extension system. Controllers live in modules, extensions register via manifests.
- Data flows through: controller -> service -> repository -> database.
- Extensions use the Pulsar extension API (manifest, service providers, routes, views).
- Queue jobs for async work (webhook processing, email, notifications).

## Testing

- Add tests for any new behavior.
- Cover edge cases and failure paths, especially security-sensitive behavior.
- Keep tests deterministic: no real timeouts, seeded randomness.
- Use integration tests when behavior spans multiple components.

## Static analysis and formatting

Before opening a PR, the full gate must pass:

- PHP static analysis: PHPStan (max level), Psalm (level 1)
- PHP formatting: PHP-CS-Fixer
- Architecture: Deptrac (layer boundary enforcement)
- JS/TS: ESLint, Prettier
- Security checks: dependency advisories, secret scanning

Run the full gate:

```bash
composer qa
```

## Performance

If your change touches routing, middleware pipeline, API response time, database queries, or page rendering, include a brief performance note in the PR. Before/after measurements are appreciated when available.

## Documentation

Update relevant docs when you change features or APIs. Document security implications (even if "none").

## Branches and commits

### Branch naming

Use one of these prefixes: `feat/`, `fix/`, `docs/`, `perf/`, `security/`, `refactor/`

### Commit messages

We use [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <imperative summary>
```

**Types:** `feat`, `fix`, `docs`, `perf`, `refactor`, `test`, `ci`, `build`, `chore`, `security`

**Scopes:** `marketing`, `api`, `cameras`, `subscriptions`, `feedback`, `portal`, `admin`, `docs`, `infra`, `legal`

Examples:
- `feat(cameras): add brand page with compatibility table`
- `fix(subscriptions): handle duplicate webhook delivery`
- `security(api): add HMAC signature verification`
- `perf(marketing): optimize hero image loading`

## Pull requests

Your PR should explain:
- What problem it solves and why
- What changed (key points)
- Security impact (say "none" if not applicable)
- Performance impact (say "none" if not applicable)
- What tests were added or updated

### Checklist

- [ ] Tests added or updated
- [ ] `composer qa` passes locally
- [ ] No new placeholders or TODOs
- [ ] Documentation updated (if applicable)
- [ ] Performance note included if relevant

## Security issues

Don't open public issues for vulnerabilities. Report them privately. See [SECURITY.md](SECURITY.md).

Thanks for helping build the Studio Camera website.
