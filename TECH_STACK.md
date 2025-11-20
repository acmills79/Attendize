# Attendize Technology Stack Audit
_Audit date: 2023-11-20_

This document captures the technologies currently powering the Attendize application (branch `chore-tech-stack-audit-attendize`). It consolidates backend, frontend, data, tooling, and deployment choices straight from the repository (composer.json, yarn.lock, docker-compose.yml, Makefile, and associated configuration files) so contributors can quickly understand the stack.

## 1. Summary of Major Dependencies
| Layer | Component | Version / Source | Notes |
| --- | --- | --- | --- |
| Runtime | PHP (wyveo/nginx-php-fpm base image) | 7.4 (project requires ^7.3) | Multi-stage Dockerfile builds on `wyveo/nginx-php-fpm:php74`; `scripts/setup` installs Composer deps and generates the app key. |
| Framework | Laravel | v6.18.14 (LTS) | Core MVC stack (`app/`, `resources/`, `routes/`); uses Eloquent ORM, Blade templating, jobs, events, and service classes under `app/Services`. |
| Database | MySQL | 5.7.23 docker image | Default connection in `config/database.php`; migrations, factories, and seeds under `database/`; tests use sqlite. |
| Cache / Queue | Redis + predis/predis | `redis:latest` container + v1.1.1 client | Queue/caching driver configured in `config/queue.php` and `config/cache.php`; worker container runs `php artisan queue:work --daemon`. |
| HTTP Client | guzzlehttp/guzzle | 6.5.2 | Powers outbound API calls (Socialite, Omnipay gateways, geocoding, etc.). |
| Payments | league/omnipay + omnipay/paypal + omnipay/stripe + stripe/stripe-php | 3.0.2 / 3.0.2 / 3.1.0 / 7.22.0 | Handles Stripe, PayPal, dummy/offline payments, refunds, and webhook notifications. |
| Storage | league/flysystem-aws-s3-v3 | 1.0.23 | Optional S3 adapter for remote assets; integrates with Laravel's filesystem abstraction. |
| Documents & Exports | dompdf/dompdf, nitmedia/wkhtml2pdf, maatwebsite/excel | 0.8.4 / dev-master / 3.1.18 | Generates printable tickets/receipts (PDF) and CSV/XLS exports for attendees, orders, and reports. |
| Media | intervention/image, milon/barcode | 2.5.1 / 6.0.2 | Image manipulation for logos/banners and barcode/QR generation for tickets. |
| Localization & Content | mcamara/laravel-localization, graham-campbell/markdown, mews/purifier | 1.4.8 / 11.1.0 / 3.1.3 | URL localization, Markdown rendering for copy, and HTML sanitization of organizer-provided content. |
| Frontend UI Libraries | Bootstrap, jQuery, Vue, Chart.js, FontAwesome, SimpleMDE, FullCalendar | 3.2.0 / 2.1.4 / 1.0.24 / 2.0.0-beta2 / 4.2.0 / 1.8.1 / 2.7.1 | Managed via `bower.json` and committed under `public/vendor/`; used across organizer dashboard and public event pages. |
| Frontend Build Pipeline | Yarn + Grunt + Laravel Mix | Grunt 1.0.4, Grunt CLI 1.3.2, Laravel Mix 5.0.1, Less 3.11.1, Axios 0.19.0, Bower 1.8.8 | `npm run build-frontend` runs `grunt` to compile LESS and concatenate vendor JS; Mix (Webpack 4) is present for newer asset builds. |
| Testing & QA | PHPUnit / PHPSpec | 8.5.2 / 6.1.1 | PHPUnit configured via `phpunit.xml` (sqlite DB); PHPSpec covers service-level specs; additional tooling includes `barryvdh/laravel-ide-helper`. |
| Deployment | Docker Compose stack | `attendize_web`, `attendize_worker`, `mysql:5.7.23`, `redis`, `maildev` | `Makefile` builds tagged images, `docker-compose.yml` wires services, and worker containers process queues. |

## 2. Backend Stack
### 2.1 Runtime & Framework
- **Language / Runtime:** PHP 7.4 inside the Docker images (project requirement is `^7.3` per composer.json). The production images are built from `wyveo/nginx-php-fpm:php74`, while `Dockerfile-apache` offers an Apache-based alternative.
- **Framework:** Laravel **v6.18.14** (LTS) as locked in composer.lock. Application code follows standard Laravel structure with controllers (`app/Http/Controllers`), models (`app/Models`), custom domains (`app/Attendize`, `app/Services`, `app/Services/PaymentGateway`), jobs, listeners, notifications, and policies.
- **CLI:** Artisan drives key workflows (migrations, queue workers, cache clearing, `upgrade` route, etc.). Composer scripts (`post-install-cmd`, `post-update-cmd`) ensure caches are cleared, `.env` exists, and keys are generated automatically.

### 2.2 Key Composer Dependencies (with locked versions)
- `laravel/framework` **v6.18.14** – MVC core, queued jobs, Blade, Eloquent.
- `doctrine/dbal` **v2.10.1** – schema diffing for migrations / alter table support.
- `guzzlehttp/guzzle` **6.5.2** – outbound HTTP client, used by Socialite, payment gateways, and Vinelab HTTP wrappers.
- `laravel/socialite` **v4.3.1** – OAuth providers for attendee/organizer logins.
- `laravelcollective/html` **v6.0.3** – Server-side form builders for Blade templates.
- `league/omnipay` **v3.0.2** with `omnipay/paypal` **v3.0.2**, `omnipay/stripe` **v3.1.0**, `omnipay/dummy` – multi-gateway payment abstraction.
- `stripe/stripe-php` **v7.22.0** – Direct Stripe API access (webhooks, payouts, refunds).
- `intervention/image` **v2.5.1** – Banner/logo manipulation.
- `maatwebsite/excel` **v3.1.18** – XLS/CSV import/export.
- `dompdf/dompdf` **v0.8.4** & `nitmedia/wkhtml2pdf` **dev-master** – Ticket PDFs and print-friendly exports.
- `mcamara/laravel-localization` **v1.4.8** – Localized routes and locale switching.
- `graham-campbell/markdown` **v11.1.0** – Markdown rendering in Blade.
- `mews/purifier` **v3.1.3** – HTML sanitization to prevent XSS in custom content.
- `milon/barcode` **v6.0.2** – Barcode/QR generation for tickets.
- `laracasts/utilities` **v3.0.1** – Server-to-JS variable bridging.
- `vinelab/http` **v1.5.4** – Additional HTTP client wrappers.
- `league/flysystem-aws-s3-v3` **v1.0.23** – S3 storage adapter.
- `predis/predis` **v1.1.1** – Redis client for queues/cache.
- `superbalist/php-money` **v2.0** – Currency formatting for multi-currency ticketing.

### 2.3 Background Processing & Services
- Queue connections include `sync`, `database`, `beanstalkd`, `sqs`, and `redis` (default `sync`). Docker orchestrates a dedicated **worker** container that runs `php artisan queue:work --daemon` for ticket emails, exports, and notifications.
- Redis is the preferred queue/cache backplane (`redis` service in docker-compose plus Predis client).
- Mail delivery defaults to SMTP, with `maildev/maildev` provided in docker-compose for local debugging.

## 3. Frontend Stack
### 3.1 UI Libraries (managed via Bower / `public/vendor`)
- **Bootstrap 3.2.0** for layout and components.
- **jQuery 2.1.4** as the primary DOM helper.
- **Vue.js 1.0.24** + **vue-resource 0.7.0** for lightweight reactive components and AJAX.
- **Chart.js 2.0.0-beta2** powering dashboard charts.
- **Font Awesome 4.2.0** for icons.
- **FullCalendar 2.7.1**, **SimpleMDE 1.8.1**, **RRSSB 1.10.0**, **humane-js 3.2.0**, **geocomplete 1.6.4**, **jquery.payment 1.4.2**, **bootstrap-touchspin 3.0.1**, **jquery-minicolors 2.2.4**, **html.sortable 0.3.1**, **flat-datetimepicker 0.1.38**, and other helper plugins for event management flows.
- Bower dependencies are committed to `public/vendor/*`, so production deployments do not require a separate `bower install` step.

### 3.2 Node/Yarn Toolchain (package.json / yarn.lock)
- **Less 3.11.1** (primary styles live under `public/assets/stylesheet/*.less`).
- **Axios 0.19.0** for HTTP requests within Vue components.
- **Grunt 1.0.4** + **grunt-cli 1.3.2** + `grunt-contrib-*` plugins for asset compilation.
- **Laravel Mix 5.0.1** (Webpack 4) and legacy **laravel-elixir 6.0.0-18** are installed, although Grunt remains the default pipeline.
- **Bower 1.8.8**, **Lodash 4.17.15**, **resolve-url-loader 3.1.1**, **Sass 1.23.7**, **sass-loader 8.0.0**, **cross-env 6.0** complement the build process.

### 3.3 Asset Pipeline
- `npm run build-frontend` triggers the **Gruntfile**, which:
  - Compiles LESS to `public/assets/stylesheet/{application,frontend}.css` with minification.
  - Concatenates Bower + custom JS into `public/assets/javascript/{frontend,backend}.js`.
  - Provides optional Uglify minification (`grunt deploy`).
- Laravel Mix is available for teams wanting to move to Webpack-based builds, but no `webpack.mix.js` is currently present.
- Blade templates (`resources/views`) pull in the built assets from `public/assets` and `public/vendor`.

## 4. Data, Storage, and Messaging
- **Databases:** `config/database.php` defaults to MySQL; PostgreSQL, SQL Server, and SQLite are also configured. Docker Compose provisions `mysql:5.7.23` with data persisted via the `mysql-data` volume.
- **ORM:** Eloquent models in `app/Models` with factories and seeders under `database/Factory` & `database/seeds`.
- **Migrations:** Standard Laravel migrations tracked in `database/migrations` and invoked via Artisan or the `/upgrade` UI.
- **Caching & Sessions:** Default to file-based stores but support Redis/Memcached/DynamoDB (configurable through `.env`). Cache keys are namespaced via `CACHE_PREFIX`.
- **Queues:** Support `database`, `beanstalkd`, `sqs`, and `redis`. Docker's `worker` service continuously runs queue workers; failed jobs persist to the database.
- **Mail:** SwiftMailer-based drivers with `.env` configuration. `maildev` is bundled for local SMTP capture (`docker-compose` service on port 1080).
- **Storage:** Local disk by default with optional AWS S3 integration (via Flysystem). Uploaded files live under `storage/app` and are served through symlinked `public/storage` when configured.

## 5. Templating & Presentation
- **Blade Templates:** Primary server-rendered views live in `resources/views`, leveraging layout inheritance for admin/public portals.
- **Markdown:** `graham-campbell/markdown` renders organizer-provided content; `simplemde` offers a Markdown editor on the frontend.
- **Data Binding:** `laracasts/utilities` exposes PHP variables to JavaScript, keeping server/client data in sync.
- **Styling:** Legacy LESS stylesheets under `public/assets/stylesheet` with optional SASS tooling installed but unused.
- **Sanitization:** `mews/purifier` cleans any HTML fragments before rendering to prevent XSS attacks.

## 6. Development, Testing & Deployment Tooling
- **Composer Scripts:** Automatically clear caches, seed `.env`, and generate app keys after install/update.
- **Scripts & CLI:** `scripts/setup` wraps composer install + permissions, `artisan` commands cover cache clearing, migrations, queue ops, and upgrade tasks.
- **Testing:** `phpunit/phpunit` **8.5.2** configured via `phpunit.xml` (uses sqlite). `phpspec/phpspec` **6.1.1** is available for behavior specs. `phpspec.yml` and `tests/` house the suites.
- **Docker & Makefile:** `Makefile` targets (`build`, `setup`, `run`, `test`, `shell`, `cache`, `autoload`) orchestrate Docker image builds and container lifecycle. `docker-compose.yml` links `web`, `worker`, `db`, `redis`, and `maildev` services, mapping HTTPS to localhost:8081.
- **Deployment:** Multi-stage Dockerfile builds production images (`attendize_web`, `attendize_worker`). An Apache-based variant exists for environments that cannot run nginx/php-fpm.
- **Node Tooling:** Yarn (lockfile) manages JS dependencies; `npm run build-frontend` is the primary script. Bower is still listed for vendor assets.

## 7. Third-party Integrations & Services
- **Payments:** `league/omnipay` (Stripe, PayPal, Dummy), `stripe/stripe-php`, offline payment support, partial/full refunds, service fees, and affiliate tracking.
- **Social Login:** `laravel/socialite` supplies OAuth integrations (Facebook, Twitter, etc.) for organizers and attendees.
- **File Storage:** `league/flysystem-aws-s3-v3` enables S3 uploads for assets and ticket files.
- **Documents & Tickets:** `dompdf/dompdf`, `nitmedia/wkhtml2pdf`, and `milon/barcode` produce tickets with QR codes and printable attendee lists.
- **Data Import/Export:** `maatwebsite/excel` (CSV/XLS) plus built-in attendee importers/exporters in `app/Services`.
- **Localization:** `mcamara/laravel-localization` handles multi-language routes; translations live under `resources/lang`.
- **Content & Safety:** `graham-campbell/markdown`, `mews/purifier`, and `humane-js` manage Markdown rendering, HTML sanitization, and UI notifications.
- **HTTP Integrations:** `guzzlehttp/guzzle`, `vinelab/http`, and `geocomplete` (Google Places) cover outbound APIs for payments, geocoding, and external services.
- **Messaging & Email:** SwiftMailer mail channels, `maildev` for dev environments, and queue-driven attendee messaging jobs.

## 8. Custom Configurations & Non-standard Practices
- **Bower-managed assets checked into source:** Instead of installing at build time, `public/vendor` contains committed copies of third-party JS/CSS libraries.
- **Dual asset pipelines:** Legacy Grunt + LESS remains the authoritative build, while Laravel Mix (Webpack) dependencies are installed but unused. This dual setup can confuse onboarding developers.
- **Environment bootstrap script:** `scripts/setup` copies `.env.example` to `.env`, sets permissions, runs Composer install, and generates keys automatically during Docker image builds.
- **Custom Docker images:** `Makefile` builds bespoke `attendize_base`, `attendize_worker`, and `attendize_web` images; docker-compose assumes these tags already exist, so `make build` must run before `docker-compose up`.
- **wkhtml2pdf dependency:** `nitmedia/wkhtml2pdf` expects the wkhtmltopdf binary to exist in the container/host, which is handled by installing `libxrender` and related packages inside the Dockerfiles.

## 9. Outdated / Deprecated Technologies
- **Runtime:** PHP 7.3/7.4 and Laravel 6 LTS are past their official security support windows (Laravel 6 ended Sep 2022, PHP 7.4 ended Nov 2022) and lack modern language features.
- **HTTP & Testing Libraries:** Guzzle 6.x, Stripe PHP 7.x, Socialite 4.x, Predis 1.1.x, and PHPUnit 8.x are no longer the latest supported majors.
- **Front-end Libraries:** Bootstrap 3.2.0, jQuery 2.1.4, Vue 1.0.24, Chart.js 2.0.0-beta2, Font Awesome 4.2.0, and vue-resource (deprecated) are all outdated and miss security/feature updates.
- **Build Tooling:** Bower (deprecated), Grunt, Laravel Elixir, and Laravel Mix 5 (Webpack 4) represent legacy asset pipelines; there is no Vite/Webpack 5 configuration.
- **PDF Tooling:** `nitmedia/wkhtml2pdf` (dev-master) is minimally maintained and locked to older PHP versions.
- **Dev Images:** Base image `wyveo/nginx-php-fpm:php74` is unofficial and tied to an unsupported PHP release.

## 10. Modernization Recommendations
1. **Upgrade the runtime and framework:** Target PHP 8.2+ and Laravel 10/11 LTS. This requires bumping the composer PHP constraint, upgrading `laravel/framework`, updating first-party packages (Socialite, Tinker, Collective), and refactoring deprecated helpers. Benefits include long-term security support and access to modern features (typed properties, enums, job batching, etc.).
2. **Replace the front-end pipeline with a modern bundler:** Retire Bower and Grunt by migrating dependencies to npm, adopting Vite or Laravel Mix 6+, and upgrading UI libraries (Bootstrap 5, Vue 3, Chart.js 4, Font Awesome 6). This simplifies asset builds, reduces duplicate tooling, and unlocks tree-shaking and ES modules.
3. **Refresh key composer dependencies:** Move to Guzzle 7/8, Stripe PHP 14+, Omnipay 3 maintained forks (or Stripe/PayPal SDKs directly), Predis 2.x, PHPUnit 10/11, PHPSpec 7+, Dompdf 2.x, and swap `nitmedia/wkhtml2pdf` for a maintained alternative (e.g., `spatie/browsershot` or `knplabs/knp-snappy`). This mitigates security vulnerabilities and aligns with the newer Laravel runtime.
4. **Standardize containerization and deployment:** Base images should derive from official `php:8.x-fpm` or `laravelphp` images with multi-stage builds that produce minimal production artifacts. Update docker-compose to build from the local Dockerfile automatically, add healthchecks, and consider adopting Laravel Sail or another standardized dev environment.
5. **Adopt modern queue and monitoring tooling:** Introduce Laravel Horizon for Redis-backed queues, leverage Supervisor or systemd instead of `queue:work --daemon`, and add metrics/log shipping. This would improve observability for ticket delivery, refunds, and webhook processing.
6. **Automate asset & test validation:** Add CI workflows (e.g., GitHub Actions) to run `composer test`, `npm run build` (or the new Vite build), linting, and security audits on every pull request, ensuring the modernized stack stays verified.

These actions will bring Attendize in line with current PHP ecosystem standards, simplify onboarding, and make long-term maintenance significantly easier.
