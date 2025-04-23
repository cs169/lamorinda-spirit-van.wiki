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

#### Microsoft Entra ID (Azure AD) Setup 

You must have an account on [Entra ID](https://entra.microsoft.com/).

Step 1: Register Your Application

Begin by registering your application in Microsoft Entra ID. After registration, configure the following setting:

* Redirect URI (Web): This is the endpoint in your app where Microsoft will redirect users after a successful login. 
* Format: `http://<your-domain>/users/auth/entra_id/callback`
> Example: http://localhost:3000/users/auth/entra_id/callback

Step 2: Retrieve Secrets and Credentials

* Generate a Client Secret
> Navigate to Certificates & secrets -> Client secrets, then click + New client secret. Make sure to save the generated value as you won't be able to view it again.

* Retrieve Application (client) ID
> Located under "Overview" tab of your registered application.

Step 3: Store Credentials in Rails

Securely store your secrets using Rails' encrypted credentials: 

1. Make sure you have the correct key value in config/master.key.
2. In your terminal, open credentials editor using your text editor: 
> 
>| Text editor  | Command                                           |       
>|--------------|---------------------------------------------------|
>| VS Code      | `EDITOR="code --wait" bin/rails credentials:edit` |
>| Nano         | `EDITOR="nano" bin/rails credentials:edit`        | 
>| Vim          | `EDITOR="vim" bin/rails credentials:edit`         | 

3. Add the required credentials to the file.
4. Save and close the editor to re-encrypt the file.

---

For full local setup instructions, including Ruby installation, see [Getting Started](https://github.com/cs169/lamorinda-spirit-van/wiki/Getting-Started).  
For full development-stage setup, including database initialization commands, see [Development](https://github.com/cs169/lamorinda-spirit-van/wiki/Development).
