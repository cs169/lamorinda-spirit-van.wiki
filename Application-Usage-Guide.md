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
- Without a role, the user is unable to access any protected areas of the application.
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
- As with email/password sign-up, the account will have **no role by default** and cannot access protected features.
- As with standard sign-up, an admin must assign a role before the user can access any protected areas of the system.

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
