# WriteHub — Role-Based Article Publishing Platform

A full-stack editorial publishing web application built with **Laravel 13**, **Livewire 4**, **Flux UI**, **Tailwind CSS**, and **Laravel Fortify** (including authentication, email verification, two-factor authentication, and passkey support).

---

## Key Features

- **Article Management (Livewire 4 Single-File Components):** Reactive `articles.index`, `articles.create`, and `articles.edit` views built with Flux UI components and wire navigation.
- **Role-Based Access Control (RBAC):**
  - **Author-only edits:** `ArticlePolicy::update` strictly restricts editing to the article's original author.
  - **Admin-only publishing:** The `publish-article` Gate (`AppServiceProvider`) ensures only administrators (`isAdmin()`) can transition an article from `draft` to `published`.
  - **Scoped deletion:** `ArticlePolicy::delete` allows deletion by either the article author or an administrator.
- **Clean Architecture:**
  - Business actions encapsulated in `SaveArticleAction` and `PublishArticleAction`.
  - Validation and authorization handled via `SaveArticleRequest` (validating unique title, category in `news` / `tutorial` / `opinion`, reading time 1–60 minutes, body min 20 chars, and status).
  - Eager-loaded Eloquent relationships (`Article::with('user')`) to avoid N+1 queries.
- **Authentication & Security:** Powered by Laravel Fortify (`CreateNewUser`, `ResetUserPassword`, 2FA challenge, passkey registration/verification) with feature tests covering auth flows, profile settings, and dashboard access.

---

## Tech Stack

- **Backend:** PHP 8.3+, Laravel 13, Laravel Fortify, Eloquent ORM
- **Frontend:** Livewire 4.1, Flux UI 2.13, Tailwind CSS, Vite
- **Database:** SQLite (default for local dev; configurable via `.env`)
- **Testing & Quality:** PHPUnit 12, Laravel Pint

---

## Project Structure (Core Domain Files)

- `routes/web.php` — Authenticated routes for dashboard, settings, and Livewire article pages
- `app/Models/Article.php` & `app/Models/User.php` — Eloquent models and constants
- `app/Actions/SaveArticleAction.php` & `app/Actions/PublishArticleAction.php` — Domain action handlers
- `app/Http/Requests/SaveArticleRequest.php` — Form Request authorization & validation rules
- `app/Policies/ArticlePolicy.php` & `app/Providers/AppServiceProvider.php` — Policy & Gate RBAC rules
- `resources/views/pages/articles/` — Livewire single-file components (`index`, `create`, `edit`)

---

## Local Setup

```bash
# 1. Install PHP & frontend dependencies
composer install
npm install

# 2. Configure environment and SQLite database
cp .env.example .env
php artisan key:generate
php artisan migrate

# 3. Build frontend assets and start local server
npm run build
php artisan serve
```

Then run the test suite:

```bash
php artisan test
```
