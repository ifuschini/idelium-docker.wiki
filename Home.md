<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/idelium/idelium-docker/main/logo/idelium_white.png">
  <img alt="Idelium" src="https://raw.githubusercontent.com/idelium/idelium-docker/main/logo/idelium.png">
</picture>

# Idelium Docker wiki

Welcome to the Idelium Docker wiki. This documentation explains how to run the
Idelium test automation platform from the Docker stack, how the services fit
together, and how to execute a first Selenium or Postman/Newman-based cycle.

Idelium is composed of:

- [Idelium Web](https://github.com/idelium/idelium-web), the browser-based
  administration interface.
- [Idelium API](https://github.com/idelium/idelium-api), the Laravel backend for
  authentication, configuration, projects, tests, cycles, and results.
- [Idelium CLI](https://github.com/idelium/idelium-cli), the execution agent used
  to run Selenium, Appium, Postman, and plugin-based steps.
- [Idelium Docker](https://github.com/idelium/idelium-docker), the reproducible
  local and release deployment topology.

## Start here

1. Read [Pre-requisite](Pre-requisite) to prepare Docker, Git, OpenSSL, and the
   required sibling repositories.
2. Read [Architecture](Architecture) to understand the enterprise topology and
   data flow.
3. Follow [Start IAS](Start-IAS) to start the Idelium Administration Server.
4. Run a first browser scenario with [Quick Start Selenium](Quick-Start-Selenium).
5. Run a first API scenario with
   [Quick Start Test API Using Postman](Quick-Start-Test-API-Using-Postman).

## Demo login

For a local evaluation, start the stack with:

```bash
cd idelium-docker
./quickstart-demo.sh
```

Then open [https://localhost](https://localhost) and sign in with:

```text
Email: admin@idelium.org
Password: admin
```

These credentials are only for local demo mode. Do not use them in production or
in shared environments.

## Security model for this wiki

The quickstart stores demo credentials under the ignored `secrets/` directory.
Do not paste generated passwords, API keys, session identifiers, private keys,
or complete authorization headers into wiki pages, issues, screenshots, or
support messages.

## Repository layout expected by the stack

For local builds, keep the three application repositories as siblings:

```text
workspace/
├── idelium-api/
├── idelium-docker/
└── idelium-web/
```

The Docker stack reads the adjacent API and Web checkouts, labels built images
with source revisions, runs migrations through a one-shot initialization
container, and exposes only the HTTPS frontend to the host.
