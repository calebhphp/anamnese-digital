# Anamnese Digital

A 10-step health and fitness intake form for personal trainers: the student fills it in on a phone, every step is saved on the server, and the finished form can be sent to the trainer's own tools through a webhook.

The interface is in Brazilian Portuguese ("anamnese" is the intake questionnaire a trainer applies before the first session).

## Screenshots

| Step 1, personal data | Step 3, health history |
|---|---|
| ![Step 1 of the wizard with personal data filled in](docs/screenshots/01-step-personal-data.png) | ![Step 9 with referral and a note](docs/screenshots/04-step-review.png) |

| Dark theme with large font | Review before sending |
|---|---|
| ![Step 7 in dark theme with the large font size](docs/screenshots/03-step-measures-dark-large-font.png) | ![Final step with the answer count and the submit button](docs/screenshots/04-step-review.png) |

| Confirmation | Phone (390 px wide) |
|---|---|
| ![Confirmation dialog after the form is sent](docs/screenshots/05-submitted.png) | <img src="docs/screenshots/06-mobile-step-goals.png" alt="Step 2 on a phone-sized screen" width="280"> |

All data in the screenshots is fictional.

## Features

- Wizard with 10 steps: personal data, goals, health, habits, training location, experience, body measures (two steps), referral source and a final review.
- Required-field validation per step, with the error shown next to the field.
- Saves to the server on every step change, every 30 seconds and when the page is closed.
- Each visit gets its own session id, so several students can fill the form at the same time.
- On submit, a copy of the answers is stored in a history table and the session is marked as completed.
- Optional webhook: when `WEBHOOK_URL` is set, the finished form is posted as JSON (event `anamnese.completed`, 10 s timeout, 3 attempts). Works with Zapier, Make, n8n or any endpoint that accepts a POST.
- `POST /anamnese/test-webhook` sends a sample payload to a URL you pass in, to check an integration before going live.
- `GET /anamnese/export/{id}` returns one submission and its history as JSON.
- Light and dark theme (follows the system setting, remembers the choice) and three font sizes.

## How it works

```mermaid
flowchart LR
    S[Student opens /] --> C[AnamneseController]
    C -->|creates session| DB[(anamneses)]
    S -->|POST /anamnese/store<br/>on each step| C
    C -->|on submit| H[(anamnese_histories)]
    C -->|if WEBHOOK_URL is set| W[Webhook: Zapier, Make, n8n, CRM]
```

Answers are stored as JSON in `anamneses.responses`, one key per step (`step_1`, `step_2`, ...), so questions can change without a migration.

| Method | Path | Purpose |
|---|---|---|
| GET | `/` | Starts a session and shows the wizard |
| POST | `/anamnese/store` | Saves a step, or submits when `completed=true` |
| GET | `/anamnese/resume/{sessionId}` | Reopens an unfinished session |
| POST | `/anamnese/test-webhook` | Sends a sample payload to `webhook_url` |
| GET | `/anamnese/export/{id}` | Submission and history as JSON |

## Run it

Requirements: PHP 8.2+ with `pdo_sqlite`, and Composer. No Node build is needed: Bootstrap, Bootstrap Icons and jQuery load from a CDN.

```bash
composer install
cp .env.example .env
php artisan key:generate
touch database/database.sqlite
php artisan migrate
php artisan serve
```

Open http://localhost:8000.

To send finished forms somewhere, add the target to `.env`:

```
WEBHOOK_URL=https://example.com/your-endpoint
```

To use MySQL, set `DB_CONNECTION=mysql` and the `DB_*` values in `.env` before `php artisan migrate`.

## Tests

```bash
php artisan test
```

26 tests (80 assertions) cover the controller, the full 10-step flow, validation, the webhook with a faked HTTP client and the models. They run on in-memory SQLite.

## Known limits

- There is no login. The export and test-webhook routes are open, so put them behind authentication before using this with real students.
- The resume route reopens the session, but the form fields are not filled back in yet.
- The trainer's name in the confirmation text is fixed in `resources/views/anamnese.blade.php`.

## Stack

Laravel 12, PHP 8.2+, SQLite or MySQL, Blade, Bootstrap 5, plain JavaScript, PHPUnit.

## License

[MIT](LICENSE)
