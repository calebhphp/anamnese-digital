# Anamnese Digital

A 10-step intake form ("anamnese") for personal trainers. New students fill it in on their phone, progress is saved as they go, and the answers can be pushed to the trainer's own tools through a webhook.

![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat&logo=bootstrap&logoColor=white)

## The problem

Trainers usually collect health history on paper or long generic forms. Students give up halfway, answers get lost, and the data never reaches the trainer's spreadsheet or CRM.

## What it does

- **Step-by-step wizard** (10 steps) that works well on a phone
- **Auto-save** every 30 seconds and on each step change, plus a resume route (`/anamnese/resume/{session}`) to pick up an unfinished form
- **History**: every submission is kept, not overwritten
- **Webhook**: sends the finished form as JSON to any URL (Zapier, Make, n8n, a CRM), with a test endpoint to check the integration first
- **JSON export** per submission
- **Accessibility**: light/dark theme and three font sizes, for older students

## Run it

Requirements: PHP 8.1+, Composer, MySQL 5.7+ (or SQLite).

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve
```

Open http://localhost:8000.

## Routes

| Method | Path | Purpose |
|---|---|---|
| GET | `/` | Wizard |
| POST | `/anamnese/store` | Save progress or submit |
| GET | `/anamnese/resume/{sessionId}` | Continue where the student stopped |
| POST | `/anamnese/test-webhook` | Send a sample payload to the configured URL |
| GET | `/anamnese/export/{id}` | Download a submission as JSON |

## Tests

```bash
php artisan test
```

## Stack

Laravel · PHP 8 · MySQL · Bootstrap 5 · vanilla JavaScript

## License

MIT
