# Ruby and Environment Setup

This guide walks you through setting up a full Ruby on Rails environment to run this project locally.

---

## 🔧 Prerequisites

Before running the application, make sure the following tools are installed with the correct versions:

- **Ruby**: `3.4.1`
- **Rails**: `7.2.2.1`
- **Node.js**: `23.10.0`
- **npm**: `10.9.2`

You can use a version manager like [`rvm`](https://rvm.io/), [`asdf`](https://asdf-vm.com/), or [`mise`](https://mise.jdx.dev/) to install and manage these versions.

If your environment already has the correct versions installed, skip ahead to the [✅ Environment Checklist](#-environment-checklist) section.  
Otherwise, follow the setup instructions below based on your operating system.

---

## 🍎 macOS Setup

If you're using macOS, follow this GoRails setup guide:

https://gorails.com/setup/macos

Make sure to use the following versions:

```bash
mise use --global ruby@3.4.1
mise use --global node@23.10.0
gem install rails -v 7.2.2.1
```

To install Yarn:

```bash
mise install yarn
mise use --global yarn
# or, alternatively
brew install yarn
```

---

## 💻 Windows Setup (via WSL2)

If you're on Windows, we recommend installing Ruby on Rails in a WSL (Ubuntu) environment:

https://gorails.com/setup/windows

Install Ubuntu (WSL2):

```bash
wsl --install -d Ubuntu
```

Launch into Linux:

```bash
wsl -d Ubuntu
```

Then follow the guide up to the PostgreSQL section, customizing versions as needed:

```bash
mise use --global ruby@3.4.1
mise use --global node@23.10.0
gem install rails -v 7.2.2.1
```

To install Yarn in WSL:

```bash
mise install yarn
mise use --global yarn
```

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
```

Run the test suite to verify setup:

```bash
bundle exec rspec
bundle exec cucumber
```

If any JavaScript-based Cucumber scenarios fail due to browser automation (e.g. autocomplete features), you may need to install and configure ChromeDriver in your environment:

```bash
sudo apt install -y chromium-driver
which chromedriver
chromedriver --version
```

If all tests pass, you're ready to start developing! 🎉

---

For full development-stage setup, including database initialization commands, see [Development Commands](https://github.com/cs169/lamorinda-spirit-van/wiki/Development‐Commands).  
For secret key setup and environment variable configuration, refer to [Environment Configuration](https://github.com/cs169/lamorinda-spirit-van/wiki/Environment-Configuration).
