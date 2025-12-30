# Playwright E2E Framework with TypeScript

This repository contains a professional **End-to-End (E2E) test automation framework** built using **Playwright** and **TypeScript**, following the **Page Object Model (POM)** design pattern.
The framework is designed to be scalable, maintainable, and easy to extend for testing modern web applications.

The project demonstrates automation on the **Swag Labs** demo website: [https://www.saucedemo.com](https://www.saucedemo.com)

---

## Key Features

* **Page Object Model (POM)** structure for organized and reusable page actions
* Written in **TypeScript** for type safety and modern JavaScript support
* Supports **cross-browser testing**: Chromium, Firefox, and WebKit
* Flexible **test execution options**: run all tests, specific files, by tag, or on a specific browser
* **Headless/headed** execution supported
* Automatic **screenshots and video recording** on test failure
* HTML reports for quick analysis of test results

---

## Prerequisites

Before running the framework, ensure the following tools are installed:

* **Node.js** (v16 or higher recommended)
* **npm** (comes with Node.js)

---

## Installation

1. **Clone this repository**

```bash
git clone <your-repo-url>
```

2. **Install dependencies**

```bash
npm install
```

3. **Install Playwright browsers**

```bash
npx playwright install
```

---

## Running Tests

### Run all tests

```bash
npm run test
```

### Run a specific test file

```bash
npm run test <file-name.spec.ts>
```

### Run in headed mode (visual browser)

```bash
npm run test -- --headed
```

### Run tests by tag

```bash
npm run test -- --grep "<tag-name>"
```

### Run tests on a specific browser

```bash
npm run test -- --project <browser-name>
```

---

## Project Structure

```
playwright-framework/
├── src/
│   ├── pages/         # Page Object Model classes
│   ├── tests/         # Test scripts
│   ├── utils/         # Utility functions
├── playwright.config.ts # Playwright configuration
├── package.json
├── tsconfig.json
└── README.md
```

---

## Reporting and Debugging

* Playwright automatically captures **screenshots** and **video recordings** on failure
* HTML reports are generated and can be viewed with:

```bash
npx playwright show-report
```

---

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch:

```bash
git checkout -b feature/my-feature
```

3. Commit your changes:

```bash
git commit -m "Add feature description"
```

4. Push your branch:

```bash
git push origin feature/my-feature
```

5. Open a Pull Request for review

---

## License

This project is licensed under the **MIT License**.
