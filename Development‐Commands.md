# Development Commands

This page documents useful commands you may need when working on the Lamorinda Spirit Van project during local development, testing, and debugging.

---

## Database Setup (Development)
Run these commands after cloning the project and installing dependencies to initialize your local database:

You can view all available Rake tasks with:
```bash
rake --tasks
```

Standard setup commands:
```bash
# Drop the database (use only if you want to reset from scratch)
rake db:drop

# Create the database
rake db:create

# Run all migrations
rake db:migrate

# Seed with base data
rake db:seed

# Import mock address, passenger, and ride data
rake import:all
```

---

## Running Tests

Use the following commands to verify that everything is working:

```bash
bundle exec rspec      # Run RSpec unit and integration tests
bundle exec cucumber   # Run Cucumber feature tests
```

---

## Viewing Code Coverage

After running tests, you can open the SimpleCov HTML report locally:

## macOS
```bash
open coverage/index.html
```

### WSL / Linux
First, ensure `xdg-utils` is installed:

```bash
sudo apt install -y xdg-utils  # -y auto-confirms installation
```

Then open the report with:

```bash
xdg-open coverage/index.html
```

This report shows line-by-line test coverage for the codebase, including both RSpec and Cucumber tests.

---

If you are running into environment or setup issues, please refer to the [Getting Started](https://github.com/cs169/lamorinda-spirit-van/wiki/Getting-Started) page for full setup instructions.