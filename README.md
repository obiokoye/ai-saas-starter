# 🏢 AI SaaS Starter

> **Day 28 of [30 Days of AI Agents](https://github.com/obiokoye)**: a multi-tenant Laravel starter for selling AI features, with per-workspace API keys, token metering, monthly quotas and plan-based rate limits.

![PHP](https://img.shields.io/badge/PHP-8.2+-777BB4?logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-11-FF2D20?logo=laravel&logoColor=white)
![Tests](https://github.com/obiokoye/ai-saas-starter/actions/workflows/tests.yml/badge.svg)
![License](https://img.shields.io/badge/license-MIT-green)

![Dashboard in demo mode](docs/screenshot.png)

```text
$ curl -X POST http://localhost:8000/api/v1/completions \
    -H "Authorization: Bearer sk_live_demo_acme_0123456789abcdef0123456789abcd" \
    -H "Content-Type: application/json" -H "Accept: application/json" \
    -d '{"prompt":"Summarise this ticket: customer was charged twice for order 4821"}'

{
  "reply": "Summary: the customer was charged twice for one order. Refund the duplicate payment, ...",
  "model": "demo-model",
  "usage": { "prompt_tokens": 58, "completion_tokens": 43, "total_tokens": 101,
             "cost_usd": 0.000125, "remaining_tokens": 1890478, "latency_ms": 700 }
}
```

## What it shows

- **Multi-tenancy with a global scope**: a `BelongsToTenant` trait adds `where tenant_id = ?` to every query on keys and usage, so one workspace can't read another's data. Route model binding runs inside that scope too, so revoking another tenant's key id returns 404.
- **API keys handled like passwords**: keys are `sk_live_…` strings shown once; only a SHA-256 hash is stored. Bearer-token middleware resolves the key to its tenant.
- **Usage metering**: every AI call records prompt and completion tokens, latency and cost (integer micro-dollars from a price table), for both the API and the dashboard playground.
- **Quotas and rate limits per plan**: a monthly token allowance (`429 quota_exceeded`, checked *before* the model is called) and per-key requests per minute through Laravel's `RateLimiter` (`429 rate_limited`).
- **One gateway for all AI calls**: `AiGateway` is the only path to the LLM (check quota, call model, meter), so no feature can skip billing.
- **Swappable providers with Prism PHP**: Gemini, Groq, OpenAI or Anthropic behind an `LlmClient` interface, chosen in `.env`.
- **Tests without API keys**: 21 PHPUnit tests use a scripted fake client, including tenant-isolation, quota and rate-limit tests.

## Quick start

Requires PHP 8.2+ (with `pdo_sqlite`) and Composer.

```bash
git clone https://github.com/obiokoye/ai-saas-starter.git
cd ai-saas-starter
composer install
cp .env.example .env
php artisan key:generate
touch database/database.sqlite
php artisan migrate --seed
php artisan serve
```

Open http://localhost:8000 and sign in as `owner@acme.test` / `password` (Pro plan) or `owner@bakery.test` / `password` (Free plan).

For real AI replies, put a free Gemini key from https://aistudio.google.com/apikey in `.env` as `GEMINI_API_KEY=...`.

### Windows

Use Laravel Herd (https://herd.laravel.com/windows), or WAMP/XAMPP with PHP 8.2+ and Composer. In Command Prompt:

```bat
git clone https://github.com/obiokoye/ai-saas-starter.git
cd ai-saas-starter
composer install
copy .env.example .env
php artisan key:generate
type nul > database\database.sqlite
php artisan migrate --seed
php artisan serve
```

If `migrate` says `could not find driver`, enable `extension=pdo_sqlite` and `extension=sqlite3` in your `php.ini`.

## Demo mode

With no provider key, or with `DEMO_MODE=true`, the app uses `FakeLlmClient`: scripted replies (try prompts about a *delivery* email, a ticket *summary*, or *tagline* ideas) with estimated token counts and a short pause so it feels like a real model. A banner says **"Demo mode: scripted AI replies"**. Everything else is real: logins, API keys, rate limits, quotas and metering. The tests use the same client.

## Providers

| `LLM_PROVIDER` | Key variable        | Default model             | Free tier |
|----------------|---------------------|---------------------------|-----------|
| `gemini`       | `GEMINI_API_KEY`    | `gemini-2.5-flash`        | ✅ |
| `groq`         | `GROQ_API_KEY`      | `llama-3.3-70b-versatile` | ✅ |
| `openai`       | `OPENAI_API_KEY`    | `gpt-4o-mini`             | ❌ |
| `anthropic`    | `ANTHROPIC_API_KEY` | `claude-haiku-4-5`        | ❌ |

Override the model with `LLM_MODEL=...`. Prism talks to each provider's own API. Prices used for cost metering live in `config/saas.php` (approximate list prices; edit them to match your account).

## API

| Method | Path                  | Body                | Returns |
|--------|-----------------------|---------------------|---------|
| POST   | `/api/v1/completions` | `{"prompt": "..."}` | reply, model, usage (tokens, cost, remaining, latency) |
| GET    | `/api/v1/usage`       | none                | this month's tokens, limit, requests, cost, percent |

Every call needs `Authorization: Bearer sk_live_...`. Errors: `401 invalid_api_key`, `422` validation, `429 quota_exceeded`, `429 rate_limited`.

Artisan helpers: `php artisan saas:key acme "CI pipeline"` issues a key; `php artisan saas:usage` prints this month's usage per tenant.

## Plans

Defined in `config/saas.php`:

| Plan | Tokens / month | Requests / minute / key | Active keys |
|------|----------------|-------------------------|-------------|
| Free | 100,000        | 10                      | 2           |
| Pro  | 2,000,000      | 60                      | 10          |

## Project structure

```text
app/
  Ai/
    LlmClient.php                  # interface: complete(system, prompt): LlmReply
    PrismLlmClient.php             # real client (Prism PHP)
    FakeLlmClient.php              # scripted client for tests + demo mode
    LlmConfig.php                  # provider, model, demo-mode switch
  Saas/
    AiGateway.php                  # quota check -> LLM -> meter
    UsageMeter.php                 # cost, monthly totals, daily chart data
    CurrentTenant.php              # the tenant for this request
  Models/
    Concerns/BelongsToTenant.php   # global scope for row-level tenancy
    Tenant.php  ApiKey.php  UsageRecord.php  User.php
  Http/
    Middleware/                    # AuthenticateApiKey, SetTenantFromUser
    Controllers/Api/               # CompletionController, UsageController
    Controllers/                   # Dashboard, ApiKey, Playground, Auth
config/saas.php                    # plans, prices, provider settings
resources/views/                   # Blade dashboard + login (plain CSS in public/css/app.css)
tests/                             # PHPUnit, no network or API key needed
```

## Extending it

- **Add a plan**: add an entry under `plans` in `config/saas.php` and set a tenant's `plan` to its key.
- **Add an AI feature**: call `AiGateway::complete()` from your controller or job; it's quota-checked and metered automatically.
- **Bill customers**: `UsageMeter::summary()` gives tokens and cost per tenant per month; feed it into Stripe metered billing or Laravel Cashier.
- **Different model per plan**: pass the tenant's plan into `LlmConfig::model()`.

## Run tests

```bash
php artisan test
```

> Laravel 11 no longer receives security fixes. Upgrade to a supported Laravel version before running this in production.

Want the concepts behind the code? See **[LEARN.md](LEARN.md)**.

---

MIT © Nicholas Okoye
