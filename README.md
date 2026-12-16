# Hi there, I'm Nikita Melnikov 👋

### QA Automation Engineer | Python & Playwright Specialist

[LinkedIn](https://by.linkedin.com/in/nikita-m-3a2b59303) · [Telegram](https://t.me/petrinka4) · [Email](nikitaboss102@gmail.com)

---

## 🚀 About Me

QA Automation Engineer specializing in **Python-based test automation** for Web UI and REST API systems.

I design and maintain scalable test frameworks using **Python, pytest, and Playwright**, with automated execution in CI/CD pipelines.

My priorities:
- Clean and maintainable framework architecture.
- Reliable, isolated, and reproducible tests.
- Fast feedback through parallel execution.
- Clear reporting and actionable failure diagnostics.

---

## ⚙️ Core Expertise

### Framework Architecture
- Page Object Model (POM) and reusable UI components.
- Dedicated API clients and API Object Models.
- Reusable pytest fixtures for setup, teardown, and dependency injection.
- Separate layers for tests, configuration, test data, and utilities.
- JSON Schema validation and typed response models.

### Performance & Stability
- Parallel execution with pytest-xdist.
- Flaky-test investigation and mitigation.
- Dynamic test data generation with Faker.
- Playwright auto-waiting and reliable locators.
- Isolated browser contexts and independent test data.

### DevOps & Delivery
- Automated test pipelines with GitHub Actions.
- Containerized execution with Docker.
- CI quality gates and pull request checks.
- Allure reports with screenshots, traces, and logs.

### Testing Scope
- End-to-end and regression testing.
- REST API and contract validation.
- Integration testing across microservices.
- Cross-browser testing: Chromium, Firefox, and WebKit.

---

## 🛠 Tech Stack

| Area | Technologies |
| --- | --- |
| Languages | Python, Bash |
| UI Automation | Playwright, pytest-playwright |
| Test Framework | pytest, pytest-xdist |
| API Testing | Requests, HTTPX |
| Data Validation | jsonschema, Pydantic |
| Test Data | Faker |
| Reporting | Allure Report, Playwright traces |
| CI/CD | GitHub Actions |
| Infrastructure | Docker, Docker Compose, Linux |
| Version Control | Git, GitHub |
| Databases | PostgreSQL |

---

## 💻 Featured Projects

### 🧪 UI-Test-Framework

**Role:** Automation Framework Architect / Lead Author

**Stack:** Python · pytest · Playwright · pytest-xdist · Allure · GitHub Actions

A reusable UI automation framework built around the Page Object Model and component-level abstractions.

#### Architecture
- Modular structure separating tests, pages, components, and utilities.
- Reusable pytest fixtures for browser lifecycle and test setup.
- Centralized environment configuration.

#### Execution
- Parallel test execution with pytest-xdist.
- Independent browser contexts and isolated test data.
- Cross-browser runs in Chromium, Firefox, and WebKit.
- Headless and headed execution profiles.

#### Diagnostics & CI
- Automatic screenshots and trace capture on failures.
- Allure reports with diagnostic attachments.
- GitHub Actions integration and report publication.

---

### 🔌 API-Test-Framework

**Role:** Automation Framework Architect / Lead Author

**Stack:** Python · pytest · Requests · jsonschema · Pydantic · Faker · Allure

A modular REST API testing framework with reusable API clients, structured response validation, and reproducible test data.

#### Architecture
- Dedicated API client layer separated from test scenarios.
- Centralized authentication and session management.
- Environment-specific configuration.

#### Validation & Test Data
- JSON Schema validation for response contracts.
- Typed response models with Pydantic.
- Reusable assertions for payloads, status codes, and headers.
- Test data factories with Faker.
- Pytest fixtures for resource provisioning and cleanup.

#### Integration & CI
- Integration scenarios covering multiple services.
- Automated execution through GitHub Actions.
- Allure reporting and pull request status checks.
- Slack notifications for test execution results.
