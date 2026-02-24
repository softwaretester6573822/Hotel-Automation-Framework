# Hotel Automation Test Framework (Portfolio Project)

This repository contains a C# automation framework and accompanying test plan for the **Automation in Testing Online hotel web application** and its **associated but separate API**.

The UI and API are treated as **independent systems**: actions performed on one do not affect data on the other. The goal of this project is to:

- Validate key workflows for both UI and API.
- Demonstrate professional automation design and practices.
- Act as a clear portfolio artefact for test/automation engineering roles.

---

## Project Overview

### Systems Under Test

- **Public hotel web application (guest‑facing UI)**
- **Admin web interface (secured UI)**
- **REST API** for:
  - Authentication
  - Bookings
  - Messages
  - Rooms

Each is treated as a separate test item with its own data lifecycle.

### Core Objectives

- Verify critical **guest** and **admin** user journeys for the hotel web UI:
  - Navigation, contact messages, room display, booking flow.
- Verify core **API endpoints** for bookings, messages, rooms, and authentication.
- Demonstrate a **maintainable, extensible C# automation framework** using:
  - Selenium WebDriver for UI automation.
  - Playwright for UI automation.
  - HttpClient‑based tests for API automation.
- Showcase **parallel scenario coverage**:
  - Similar business workflows implemented separately for UI and API, using shared patterns and models.
- Document **hypothetical cross‑layer tests** (UI + API) to show how the approach would evolve if they shared a common backend.
- Demonstrate professional **test planning, risk analysis, and communication** skills.

---

## Solution Structure

The solution is intentionally split into separate projects to keep responsibilities clear and encourage reuse:

- `Core` (shared project)
  - Shared models (DTOs), configuration, helpers, assertion utilities.
  - Common logging, test data builders, and environment handling.

- `UiTests.Selenium`
  - Selenium WebDriver tests for key guest and admin journeys.
  - Page Object Model (POM) implementation for UI pages.
  - Browser/session management and screenshot capture on failure.

- `UiTests.Playwright`
  - Playwright tests for a representative subset of the same UI journeys.
  - Modern selectors, robust waiting, and cleaner async flows.
  - Same POM principles adapted to Playwright.

- `ApiTests`
  - HttpClient‑based tests calling REST endpoints directly.
  - Typed request/response models, dedicated API client layer.
  - Authentication handling and common error/response validation.

This structure allows teams (or reviewers) to focus on UI, API, or shared components independently, while still seeing consistent patterns across all layers.

---

## Key Design Decisions

### Separate Projects per Concern

- **Why:**  
  - Reduces coupling between UI and API layers.
  - Makes it easy to run or adopt only what is needed (e.g. API tests only).
  - Supports cleaner refactoring and scaling as coverage grows.

### Two UI Tools: Selenium and Playwright

- **Why Selenium:**
  - Ubiquitous in industry, demonstrates familiarity with a widely‑used tool.
- **Why Playwright:**
  - Showcases experience with a modern, reliable UI framework.
  - Demonstrates how the same journeys can be expressed with different tools.
- **Portfolio angle:**
  - Highlights the ability to design a framework that supports multiple UI engines while keeping patterns consistent.

### HttpClient‑Based API Automation

- **Why HttpClient over a higher‑level tool:**
  - Demonstrates understanding of HTTP, serialisation, and status handling at a low level.
  - Keeps the solution dependency‑light and close to typical .NET service code.
  - Shows that a clean API automation layer can be built “from first principles”.

### Shared Core Utilities and Models

- **Why:**
  - Promotes reuse between UI and API layers.
  - Centralises configuration (base URLs, credentials, browsers).
  - Encourages consistent logging, assertions, and error handling.

### Page Object Model (POM)

- **Why:**
  - Separates page structure/locators from test logic.
  - Simplifies maintenance when the UI changes.
  - Aligns with common UI automation best practices.

### Risk‑Based, High‑Value Coverage

- **Why:**
  - Focuses on critical guest/admin flows and key API operations.
  - Avoids brittle, low‑value tests and excessive maintenance overhead.
  - Reflects how automation is typically prioritised in real projects.

---

## Test Scope

### In Scope – UI (Guest)

- Home page rendering and main navigation (home, rooms, contact, booking).
- Contact / “Send message” form:
  - Validation of required fields.
  - Happy path submission and success behaviour.
- Room listing display:
  - Presence and basic correctness of room details.
- Booking flow:
  - Valid booking creation (dates, room selection, guest details, success message).
  - Invalid booking attempts (missing/invalid details and validation handling).

### In Scope – UI (Admin)

- Admin login (valid and invalid credentials).
- Create, edit, delete rooms.
- View room lists and, where applicable, messages or bookings.

### In Scope – API (Independent System)

- Authentication:
  - Login with valid/invalid credentials, token/session handling.
- Bookings:
  - Create booking, get booking by id, list bookings.
  - Negative tests for invalid dates/missing fields.
- Messages:
  - Submit message, retrieve/list messages (where supported).
- Rooms:
  - Retrieve rooms, create/update/delete rooms (where exposed).

### Out of Scope

- Cross‑system data validation between UI and API (they do **not** share data).
- Performance, load, and stress testing.
- Security and penetration testing.
- Mobile and cross‑device automation.
- Direct database verification (black‑box testing only).

---

## Test Scenarios (High Level)

Below is a summary of the high‑level scenarios automated or planned in this framework.

### UI – Guest

1. Contact form – happy path.
2. Contact form – validation errors.
3. View rooms list.
4. Create booking – valid flow.
5. Create booking – invalid or incomplete details.

### UI – Admin

1. Admin login – valid credentials.
2. Admin login – invalid credentials.
3. Manage rooms – create and list.
4. Manage rooms – validation/negative paths.

### API (Independent System)

1. Authentication – valid credentials.
2. Authentication – invalid credentials.
3. Create booking – happy path.
4. Create booking – negative cases.
5. Get booking by id (with setup).
6. Submit message.
7. Rooms – CRUD operations as supported.

### Hypothetical Cross‑Layer Scenarios (Not Executed)

> The current UI and API **do not share a backend**, so these are **documented only** to demonstrate system‑level thinking:

1. Create booking via UI, verify via API.
2. Create booking via API, verify via admin UI.
3. Create room via API, verify appearance in UI.
4. Submit message in UI, verify via API retrieval.

---

## Environment & Tooling

- **Language / Platform:** C#, .NET  
- **Test Runners:** NUnit or xUnit  
- **UI Automation:** Selenium WebDriver, Playwright  
- **API Automation:** C# `HttpClient` with JSON serialisation  
- **IDE:** Visual Studio  
- **Browsers:** Chrome initially (Edge/Firefox optionally)  

Configuration is centralised so tests can run against different environments by adjusting:

- Base URLs (UI and API)
- Browser type
- Credentials and authentication data

---

## How to Run the Tests

> The exact commands and configuration keys will depend on the final implementation, but the intended usage is as follows:

### 1. Configure the Environment

In the core/shared configuration (e.g. `appsettings.json`, environment variables, or test runsettings):

- Set **UI base URL** for guest site.
- Set **Admin UI base URL**.
- Set **API base URL**.
- Provide **admin credentials** for UI and API where required.
- Choose **browser** (e.g. Chrome) for UI tests.

### 2. Run Selenium UI Tests

From the test runner or CLI:

- Run the `UiTests.Selenium` project.
- Optionally filter by category (guest/admin) if categorisation is implemented.

### 3. Run Playwright UI Tests

- Install any required Playwright browsers (depending on implementation).
- Run the `UiTests.Playwright` project via test runner or CLI.

### 4. Run API Tests

- Run the `ApiTests` project.
- Ensure API base URL and credentials are configured.

### 5. CI Integration (Optional)

The framework is designed to support basic CI integration, for example:

- Running API tests on each commit.
- Running a smoke subset of UI tests on pull requests.
- Producing test reports and storing failure screenshots/logs as CI artefacts.

---

## Risks & Assumptions

- UI and API are **not integrated**; no shared data between them.
- Public test environments may be unstable or change unexpectedly.
- Data is shared with other users; tests avoid hard assumptions about global state.
- No direct access to databases or logs; verification is via UI/API only.

All of these are explicitly documented to set realistic expectations and drive the structure of the tests.

---

## Author Responsibilities

This project and accompanying test plan reflect the responsibilities typically taken on as a **test/automation engineer**:

- **System and risk analysis**
  - Reviewing the Online hotel UI and API to identify core business flows and high‑risk areas.
- **Test strategy and planning**
  - Defining objectives, scope, assumptions, and entry/exit criteria across UI and API.
- **Framework architecture design**
  - Designing the C# solution structure (separate Selenium, Playwright, API, and shared core projects).
  - Applying patterns such as Page Object Model and typed API clients.
- **Tooling and technology choices**
  - Selecting Selenium WebDriver, Playwright, HttpClient, and supporting libraries.
- **Documentation and communication**
  - Producing a detailed test plan and this README to clearly communicate approach, trade‑offs, and future opportunities (e.g. cross‑layer tests if the architecture evolves).

---

## Further Reading

For the full written test plan, including detailed rationale and scenario breakdown, see:

- **Test Plan – Hotel Automation Framework**  
TBC





-------



# Hotel Automation Framework

This repository contains a C#/.NET automation framework for the public **“Automation in Testing”** demo hotel application and its separate REST API:

- UI: https://automationintesting.online/
- API: https://automationintesting.online

The framework is designed as a **portfolio artefact** to demonstrate:

- Professional automation design in **C# / .NET**
- UI automation using **Selenium WebDriver** and **Playwright**
- API automation using **HttpClient** and typed DTOs
- Clean separation of concerns and environment-agnostic configuration

It implements the scenarios and design decisions described in this test plan:

- Test Plan – Hotel Automation Framework  
  https://instanda.atlassian.net/wiki/spaces/~71202027b65ef8c0884466a50224373b04a0f3/pages/4281794695/Test+Plan+Hotel+Automation+Framework

> Note: The Automation in Testing **UI and API do not currently share data**. The UI and API suites are therefore deliberately designed and executed as **independent** test suites.

---

## Features

- **UI Automation (Selenium WebDriver)**
  - Guest flows (e.g. contact form, booking)
  - Admin flows (e.g. login, basic room management)
  - Page Object Model (POM) for maintainability

- **UI Automation (Playwright)**
  - A representative subset of key guest/admin journeys
  - Modern async API with Playwright’s built-in waiting
  - Mirrors selected Selenium flows for comparison

- **API Automation (HttpClient)**
  - Bookings, messages, rooms, and authentication endpoints
  - Typed DTOs and a reusable `ApiClient` wrapper
  - Positive (happy path) and negative (validation/error) scenarios

- **Shared Core**
  - Centralised, environment-agnostic configuration
  - Shared models (DTOs) and HTTP client utilities
  - Reusable helpers for WebDriver management and logging

---

## Tech Stack

- **Language / Runtime**
  - C#, .NET (e.g. .NET 6 or .NET 8)

- **Testing Framework**
  - NUnit (or xUnit – configurable)

- **UI Automation**
  - Selenium WebDriver
  - Microsoft Playwright for .NET

- **API Automation**
  - `HttpClient`
  - `System.Text.Json` / `Newtonsoft.Json` for serialisation

- **Other**
  - `FluentAssertions` (optional, for readable assertions)
  - `Serilog` (optional, for logging and troubleshooting)

---

## Project Structure

```text
HotelAutomationFramework.sln
src/
  Hotel.Core/
  Hotel.UI.SeleniumTests/
  Hotel.UI.PlaywrightTests/
  Hotel.ApiTests/
testsettings.json        (or per-project copies)
README.md                (this file)
