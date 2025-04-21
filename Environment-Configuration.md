# Environment Configuration

This page documents the required environment variables and setup instructions for both local development and production deployment.

## Local Setup Instructions

To enable Microsoft login locally, you'll need to configure a few things manually:

### Add `config/master.key`

The `config/master.key` file is required to decrypt Rails credentials but is not tracked by Git.  
You must either generate it yourself or obtain it from a teammate if it already exists.

> If the contents of `master.key` are updated, be sure to also update the corresponding secret in  
> **Settings > Security > Secrets and variables > Actions > Repository secrets**.

---

## Heroku Environment Variables

The following environment variables must be configured in your hosting environment (e.g., Heroku, Render, or a local `.env` file):

| Key                         | Example Value           | Description                                                         |
|----------------------------|-------------------------|---------------------------------------------------------------------|
| `DATABASE_URL`             | *postgres://...* | Connection URL for the PostgreSQL database                          |
| `BLAZER_DATABASE_URL`      | *postgres://...*         | Optional override database connection used by the Blazer dashboard |
| `DEFAULT_FROM_EMAIL`       | *email@example.com*     | Default sender email address for application emails                 |
| `HOST_DOMAIN`              | *example.com*           | Domain used to generate links and callback URLs                     |
| `LANG`                     | `en_US.UTF-8`           | Locale setting for the runtime environment                          |
| `RACK_ENV`                 | `production`            | Rack environment (`development`, `production`, etc.)                |
| `RAILS_ENV`                | `production`            | Rails environment (`development`, `production`, etc.)               |
| `RAILS_LOG_TO_STDOUT`      | `enable`                | Enables log output to STDOUT (required for Heroku logging)          |
| `RAILS_MASTER_KEY`         | *secret value*          | Required to decrypt credentials in `config/credentials.yml.enc`     |
| `RAILS_SERVE_STATIC_FILES` | `enable`                | Allows Rails to serve static files (required for Heroku deployment) |
| `SENDGRID_USERNAME`        | `apikey`                | SendGrid username (typically set to `"apikey"`)                     |
| `SENDGRID_PASSWORD`        | *secret value*          | SendGrid API key used for transactional email                       |



> In Heroku, these variables are configured under **Settings > Config Vars** in your app dashboard.

---

## Microsoft Entra ID (Azure AD) Login Setup

First register the application in [Entra ID](https://entra.microsoft.com/).








For full local setup instructions, including Ruby installation, see [Getting Started](https://github.com/cs169/lamorinda-spirit-van/wiki/Getting-Started).  
For full development-stage setup, including database initialization commands, see [Development](https://github.com/cs169/lamorinda-spirit-van/wiki/Development).
