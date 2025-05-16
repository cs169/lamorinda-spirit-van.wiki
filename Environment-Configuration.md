This page documents environment variable configuration for production deployment on Heroku, and setup for local Microsoft login..

## Heroku Environment Variables

The following environment variables must be correctly configured in your Heroku environment before deploying the application:

| Key                         | Example Value                                             | How to Obtain / Configure                     | Description                                                         |
|----------------------------|-----------------------------------------------------------|-----------------------------------------------|---------------------------------------------------------------------|
| `DATABASE_URL`             | `postgres://uovffr2675d18:p2b907d049d91124eb23db56a2406d56fd2494de85d6cc54c468a8b97fd8c1cf6@ccba8a0vn4fb2p.cluster-czrs8kj4isg7.us-east-1.rds.amazonaws.com:5432/dese15i8tjc5am`                | Provided by Heroku Postgres addon             | Connection URL for the PostgreSQL database                          |
| `DEFAULT_FROM_EMAIL`       | `dispatch@lovelafayette.org`                             | Manually set by developer                     | Default sender email address for application emails                 |
| `HOST_DOMAIN`              | `http://spiritvan.lovelafayette.org`               | Manually set based on deployed app's domain   | Domain used to generate links and callback URLs                     |
| `LANG`                     | `en_US.UTF-8`                                             | Manually set (standard value)                 | Locale setting for the runtime environment                          |
| `RACK_ENV`                 | `production`                                              | Manually set to `production`                  | Rack environment. Must be `production` in deployment                |
| `RAILS_ENV`                | `production`                                              | Manually set to `production`                  | Rails environment. Must be `production` in deployment               |
| `RAILS_LOG_TO_STDOUT`      | `enabled`                                                 | Manually set to `enabled`                     | Enables Rails log output to STDOUT (required for Heroku logging)   |
| `RAILS_MASTER_KEY`         | `72dd651f883b62bd1792ce67f3e1ceeb`                        | Copy from Heroku - Config Vars                | Decrypts credentials in `config/credentials.yml.enc`                |
| `RAILS_SERVE_STATIC_FILES` | `enabled`                                                 | Manually set to `enabled`                     | Enables Rails to serve static assets directly (Heroku requirement) |
| `SECRET_KEY_BASE`          | `1e616c3715638cb29593b2016180c7e4447b8936044b3a8b8e3153c569fef40d88caa452c27c00d3194188cbe7e7be892bea5c186b1b8a9ed52fa1217be598bd `                | Run `bin/rails secret` locally to generate    | Used to verify integrity of signed cookies                          |
| `SENDGRID_PASSWORD`        | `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`                | Generate API Key from SendGrid dashboard      | SendGrid API key for transactional emails                           |
| `SENDGRID_USERNAME`        | `apikey`                                                  | Typically set to `"apikey"`                   | SendGrid username for SMTP auth                                     |


> In Heroku, these variables are configured under **Settings > Config Vars** in your app dashboard.

---

## Microsoft Entra ID (Azure AD) Setup 

### Add `config/master.key`  

To enable Microsoft login, you must configure the `RAILS_MASTER_KEY` environment variable with the contents of `config/master.key` when deploying to Heroku.  
This key allows Rails to decrypt `config/credentials.yml.enc` and load secrets such as `ENTRA_CLIENT_ID`, `ENTRA_CLIENT_SECRET`, and `ENTRA_TENANT_ID` required for Microsoft authentication.

The `config/master.key` file is essential for decrypting Rails credentials and is **not tracked by Git**.
- If you are a member of the project transition team, retrieve the `RAILS_MASTER_KEY` value from Heroku's Config Vars. Use this value to create a local `config/master.key` file, ensure the pasted content matches exactly.  
- If you are forking the repository for personal development, you can generate your own new `master.key` and `credentials.yml.enc` by following the next section.

> If the `master.key` is updated locally, be sure to also update the corresponding secret in Github and Heroku:  
> GitHub: **Settings > Security > Secrets and variables > Actions > Repository secrets**.  
> Heroku: **Settings > Config Vars > RAILS_MASTER_KEY**.
---


### Register Microsoft Application and Configure Rails Credentials

You must have an account on [Entra ID](https://entra.microsoft.com/).

#### Step 1: Register Your Application

Begin by registering your application in Microsoft Entra ID. After registration, configure the following setting:

* Redirect URI (Web): This is the endpoint in your app where Microsoft will redirect users after a successful login. 
* Format: `http://<your-domain>/users/auth/entra_id/callback`
> Example: http://localhost:3000/users/auth/entra_id/callback

#### Step 2: Retrieve Secrets and Credentials

* Generate a Client Secret
> Navigate to Certificates & secrets -> Client secrets, then click + New client secret. Make sure to save the generated value as you won't be able to view it again.

* Retrieve Application (client) ID
> Located under "Overview" tab of your registered application.

#### Step 3: Store Credentials in Rails

Securely store your secrets using Rails' encrypted credentials:

1. Open the credentials editor.

2. In your terminal, run one of the following commands based on your text editor:

| Text Editor | Command |
|:------------|:--------|
| VS Code | `EDITOR="code --wait" bin/rails credentials:edit` |
| Nano | `EDITOR="nano" bin/rails credentials:edit` |
| Vim | `EDITOR="vim" bin/rails credentials:edit` |

   Rails will automatically create `config/master.key` and `config/credentials.yml.enc` if they do not exist.  
   The editor will open a temporary plain-text file. After you save and close it, Rails will automatically encrypt the contents back into `credentials.yml.enc`.

3. Add the following credentials to the file:
   ```yaml
   ENTRA_CLIENT_ID: your_client_id
   ENTRA_CLIENT_SECRET: your_client_secret
   ENTRA_TENANT_ID: your_tenant_id
   ```

4. Save and close the editor to re-encrypt the credentials.


---

For full local setup instructions, including Ruby installation, see [Getting Started](https://github.com/cs169/lamorinda-spirit-van/wiki/Getting-Started).  
For full development-stage setup, including database initialization commands, see [Development](https://github.com/cs169/lamorinda-spirit-van/wiki/Development).

---

## SendGrid Add-on Setup

If you continue to use the same Heroku container, there should be no need to change these settings. However, if the need arises, here's how to access the SendGrid account and add a new verified domain.

(written May 15 2025, prone to website UI changes)
1. go to the “spiritvan” container on Heroku
2. go to the “Resources” tab
3. *click on “Twilio SendGrid”
4. this should take you to a “welcome” page
5. in the sidebar on the left, click “Settings”
6. in the dropdown, click “Sender Authentication”
7. click “Get Started” for “Domain Authentication”, which is marked as “recommended”
8. on the page there’s a dropdown to select a “DNS host”, show this to IT and ask who their DNS host is
9. after selecting their DNS host, click “next”
10. enter “your new domain address” for “Domain You Send From” and click “next”
11. there should be a table of DNS records, show this to city IT and ask them to add it to their host’s DNS section
12. if they can do this on the spot, tick the checkbox in step 2 and click “verify”
13. if all records report success then we’re all set up

*: If the add-on is not in the container, go to Heroku marketplace and install it.
