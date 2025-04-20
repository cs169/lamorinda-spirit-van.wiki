# Ruby and Environment Setup

This guide walks you through setting up a full Ruby on Rails environment to run this project locally, including Ruby, Rails, Node.js, and PostgreSQL.

## 🔧 Prerequisites

Ensure you have the following versions installed:

- **Ruby**: `3.4.1`
- **Rails**: `7.2.2.1`
- **Node.js**: `23.10.0`
- **npm**: `10.9.2`

---

## 💻 Windows Setup (via WSL2)

Follow this GoRails guide to install Ruby on Rails in a WSL (Ubuntu) environment:

👉 https://gorails.com/setup/windows/11

Install Ubuntu:

```bash
wsl --install -d Ubuntu
```

Launch Linux:

```bash
wsl -d Ubuntu
```

Then follow the guide **up to the PostgreSQL section**, customizing versions as needed:

```bash
mise use --global ruby@3.4.1
mise use --global node@23.10.0
gem install rails -v 7.2.2.1
```

---

## 🍎 macOS Setup

If you're using macOS, follow this guide instead:

👉 https://gorails.com/setup/macos

Ensure Ruby, Node.js, and Rails match the versions listed above.

---

## ✅ Environment Checklist

Once installed, confirm everything is working:

```bash
$ ruby --version
ruby 3.4.1 (2024-12-25 revision 48d4efcb85) +PRISM [x86_64-linux]

$ node -v
v23.10.0

$ rails -v
Rails 7.2.2.1
```

---

## 🚀 Clone and Run the Project

In your working directory:

```bash
git clone https://github.com/cs169/lamorinda-spirit-van.git
cd lamorinda-spirit-van
```

Install dependencies:

```bash
bundle install
yarn install  # if applicable
```

Set up the database (ensure PostgreSQL is installed and running):

```bash
rails db:setup
```

Run the test suite to verify setup:

```bash
bundle exec rspec
bundle exec cucumber
```

If all tests pass, you're ready to start developing! 🎉

---

## 🔑 Secret Key

Ensure your `.env` or credentials file includes the necessary secret keys.  
See the team documentation or ask a maintainer if you're missing environment variables.
