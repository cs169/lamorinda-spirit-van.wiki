# 🗂 System Architecture

This page provides an overview of the key directories and files in the `lamorinda-spirit-van` Rails project.

---

## 📁 Top-Level Directories

| Path        | Description |
|-------------|-------------|
| `app/`      | Core MVC application code: models, views, controllers, assets, helpers, etc. |
| `bin/`      | Project-specific binaries (e.g. `rails`, `rake`, `setup`, `brakeman`) used via CLI or CI. |
| `config/`   | Configuration files for environments, routes, initializers, i18n, and more. |
| `db/`       | Migrations, seeds, schema, and mock CSV data for development. |
| `lib/`      | Custom rake tasks and utility modules. |
| `log/`      | Development and test log files. |
| `public/`   | Publicly served static files (HTML error pages, icons). |
| `spec/`     | RSpec unit and controller tests, factories, helper specs. |
| `features/` | Cucumber feature specs and step definitions (acceptance tests). |
| `storage/`  | ActiveStorage backend or test SQLite files. |
| `tmp/`      | Temporary files, asset caches (e.g. sprockets, bootsnap). |
| `vendor/`   | External JavaScript libraries not managed by npm/yarn. |

---

## 📁 app/

| Subpath                   | Description |
|---------------------------|-------------|
| `app/assets/`             | Stylesheets and image assets (used with importmap or sprockets). |
| `app/javascript/`         | JavaScript entrypoints and Stimulus controllers. |
| `app/models/`             | Domain models: `Driver`, `Passenger`, `Ride`, etc. |
| `app/controllers/`        | Request-handling logic for each resource and page. |
| `app/views/`              | ERB templates grouped by controller name. |
| `app/helpers/`            | View helper methods used in templates. |
| `app/jobs/`               | Background jobs (empty by default, but includes `ApplicationJob`). |
| `app/mailers/`            | Base mailer setup (`ApplicationMailer`). |
| `app/channels/`           | Setup for ActionCable (WebSocket) functionality. |

---

## 📄 Configuration Highlights

| File                           | Purpose |
|--------------------------------|---------|
| `config/routes.rb`             | Defines all application routes (RESTful and custom). |
| `config/environments/*.rb`     | Environment-specific config overrides for `development`, `test`, and `production`. |
| `config/database.yml`          | Database connection settings per environment. |
| `config/initializers/`         | Loads custom configurations (e.g. Devise, security headers). |
| `config/locales/*.yml`         | i18n translations. |
| `config/blazer.yml`            | Blazer dashboard config. |
| `config/importmap.rb`          | Lists JS packages managed via importmap-rails. |

---

## ✅ Testing

| Path                | Description |
|---------------------|-------------|
| `spec/`             | RSpec tests (unit, controller, models, helpers). |
| `features/`         | Cucumber feature files, step definitions, and test support files. |
| `lib/tasks/cucumber.rake` | Task runner for integration tests. |

---

## 🧪 Seeds and Mock Data

| Path                      | Description |
|---------------------------|-------------|
| `db/seeds.rb`             | Main database seeding logic. |
| `db/seed_data.rb`         | Additional mock logic for dev setup. |
| `db/fake_*.csv`           | Sample data for passengers, rides, addresses. |

---

## 🧰 Miscellaneous Files

| File                   | Description |
|------------------------|-------------|
| `Dockerfile`           | Docker build definition (likely for deployment or testing). |
| `Gemfile`, `Gemfile.lock` | Ruby gem dependencies and locked versions. |
| `package.json`         | JS package definitions (used with yarn or importmap). |
| `Rakefile`             | Loads Rails and exposes rake tasks. |
| `README.md`            | Project overview and setup instructions. |
| `.tool-versions`       | Defines Ruby/Node versions for `mise` or `asdf`. |
| `.env` (not tracked)   | Local environment secrets (credentials, keys). |

---

## 📊 Coverage and Logs

| Path           | Description |
|----------------|-------------|
| `coverage/`    | Code coverage reports (SimpleCov, HTML reports). |
| `log/`         | Runtime logs for development and test environments. |

---

## 📄 Help Documentaion

| Path           | Description |
|----------------|-------------|
|`just_the_docs/`| Use Just the Docs to manage help documentaions. |
