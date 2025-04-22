This page explains how the Lamorinda Spirit Van system works in real-world usage.

---

## Default Users

The following users are automatically created via `db/seeds.rb` for testing and demonstration purposes:

| Role       | Email                  | Password |
|------------|------------------------|----------|
| Admin      | admin@example.com      | password |
| Dispatcher | dispatcher@example.com | password |
| Driver     | driver@example.com     | password |

---

## User Sign-Up and Role Assignment

### Sign up

This option allows new drivers to register using their email and password via the standard Devise registration flow.

- Upon registration, the user is created in the system but **has no role assigned**.
- Without a role, the user cannot access any part of the application.
- An **admin** must assign a role to the user via the Admin tab before the user can fully access the system.

Valid roles include: `admin`, `dispatcher`, and `driver`.

**Note:** If the user is a driver, they should register using the **same email address** as listed in their driver profile. This ensures proper association between the driver and user records within the system.


⚠️ Please make sure to register with a valid and accessible email address. Otherwise, they won’t be able to receive password reset emails if they ever need to recover their account.

---

### Sign in

This option allows existing users to log in using their email and password.  
System access is determined by the role previously assigned to their account.

---

### Sign in with Microsoft

This option enables users to authenticate using their Microsoft account via OAuth 2.0.

- When clicked, it redirects to the official Microsoft login portal for authentication.
- Once authorized, the system either finds an existing user by email or creates a new one.
- As with email/password sign-up, the account will have **no role by default** and cannot access any part of the application.
- As with standard sign-up, an admin must assign a role before the user can access any protected areas of the system.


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

### Forgot your password?

(*To be documented in a future update.*)

---

## Navigation Bar

Navigation items are rendered dynamically based on the current user's role.

### Admin / Dispatcher View

Tabs typically available to admins and dispatchers include:

(*To be documented in a future update.*)

- **Admin** (admin only)
- **Reports** (admin only)
- **Passengers**
- **Rides**
- **Calendar**
- **Drivers**

### Driver View

(*To be documented in a future update.*)

---

## Access Control Implementation Details

- Role-based navigation logic is implemented in  
  `app/views/layouts/_navbar.html.erb`.

- Access control at the controller level is enforced using `before_action` filters. For example, in `app/controllers/drivers_controller.rb`:

  ```ruby
  before_action :set_driver, only: %i[show edit update destroy today]
  before_action -> { require_role("admin", "dispatcher") }, only: [:new, :edit, :create, :update, :destroy]
  ```

  The first line ensures that the `@driver` instance is loaded before the specified actions.  
  The second line ensures that only users with the `admin` or `dispatcher` role can perform actions such as `new`, `edit`, `create`, `update`, and `destroy`.
