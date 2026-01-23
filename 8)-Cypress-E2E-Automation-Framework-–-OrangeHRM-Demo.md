# Cypress E2E Automation Framework – OrangeHRM Demo

---

## 1. Project Overview

This repository contains a **Cypress-based End-to-End (E2E) UI automation framework** written in **JavaScript** for testing the **OrangeHRM Demo Application**.

**Key Highlights**:
- UI-only E2E workflows
- Hybrid Page Object Model + Custom Commands
- Fixtures-based test data
- Mochawesome HTML & JSON reports
- Chrome & Edge execution
- Multi-environment support
- GitHub Actions CI integration

---

## 2. Prerequisites

- Node.js (LTS)
- Git
- Chrome / Edge browser
- VS Code (recommended)

---

## 3. Project Setup

```bash
npm init -y
npm install cypress --save-dev
npm install cypress-mochawesome-reporter --save-dev
```

---

## 4. Folder Structure

```
cypress/
│
├── e2e/
│   ├── login/login.cy.js
│   ├── admin/admin.cy.js
│   └── leave/leave.cy.js
│
├── pages/
│   ├── LoginPage.js
│   ├── DashboardPage.js
│   └── AdminPage.js
│
├── fixtures/
│   ├── users.json
│   └── testData.json
│
├── support/
│   ├── commands.js
│   └── e2e.js
│
├── reports/
│
└── screenshots/

cypress.config.js
package.json
README.md
```

---

## 5. Cypress Configuration (cypress.config.js)

```js
const { defineConfig } = require("cypress");

module.exports = defineConfig({
  e2e: {
    baseUrl: 'https://opensource-demo.orangehrmlive.com',
    screenshotsFolder: 'cypress/screenshots',
    videosFolder: 'cypress/videos',
    screenshotOnRunFailure: true,
    video: true,
    retries: 1,

    reporter: 'cypress-mochawesome-reporter',
    reporterOptions: {
      reportDir: 'cypress/reports',
      charts: true,
      embeddedScreenshots: true,
      inlineAssets: true,
      saveAllAttempts: false
    },

    env: {
      dev: 'https://opensource-demo.orangehrmlive.com',
      qa: 'https://opensource-demo.orangehrmlive.com',
      staging: 'https://opensource-demo.orangehrmlive.com',
      prod: 'https://opensource-demo.orangehrmlive.com'
    },

    setupNodeEvents(on, config) {
      require('cypress-mochawesome-reporter/plugin')(on);
      return config;
    }
  }
});
```

---

## 6. Fixtures

### users.json

```json
{
  "admin": {
    "username": "Admin",
    "password": "admin123"
  }
}
```

### testData.json

```json
{
  "employeeName": "John Smith",
  "userRole": "Admin"
}
```

---

## 7. Custom Commands (cypress/support/commands.js)

```js
Cypress.Commands.add('login', (username, password) => {
  cy.visit('/');
  cy.get("input[name='username']").type(username);
  cy.get("input[name='password']").type(password);
  cy.get("button[type='submit']").click();
});

Cypress.Commands.add('logout', () => {
  cy.get('.oxd-userdropdown-tab').click();
  cy.contains('Logout').click();
});
```

---

## 8. Support File (cypress/support/e2e.js)

```js
import './commands';
```

---

## 9. Page Objects

### LoginPage.js

```js
class LoginPage {
  usernameField() {
    return cy.get("input[name='username']");
  }

  passwordField() {
    return cy.get("input[name='password']");
  }

  loginButton() {
    return cy.get("button[type='submit']");
  }
}

export default new LoginPage();
```

---

### DashboardPage.js

```js
class DashboardPage {
  adminMenu() {
    return cy.contains('Admin');
  }
}

export default new DashboardPage();
```

---

### AdminPage.js

```js
class AdminPage {
  addUserButton() {
    return cy.contains('Add');
  }
}

export default new AdminPage();
```

---

## 10. Test Cases

### Login Test (login.cy.js)

```js
describe('Login Test', () => {
  beforeEach(() => {
    cy.fixture('users').then(user => {
      cy.login(user.admin.username, user.admin.password);
    });
  });

  it('Should login successfully', () => {
    cy.url().should('include', '/dashboard');
  });
});
```

---

### Admin Test (admin.cy.js)

```js
describe('Admin Module Test', () => {
  beforeEach(() => {
    cy.fixture('users').then(user => {
      cy.login(user.admin.username, user.admin.password);
    });
  });

  it('Should navigate to Admin page', () => {
    cy.contains('Admin').click();
    cy.url().should('include', '/admin');
  });
});
```

---

## 11. NPM Scripts (package.json)

```json
{
  "scripts": {
    "cy:open": "cypress open",
    "cy:run": "cypress run",
    "cy:chrome": "cypress run --browser chrome",
    "cy:edge": "cypress run --browser edge"
  }
}
```

---

## 12. GitHub Actions (.github/workflows/cypress.yml)

```yaml
name: Cypress Tests

on: [push]

jobs:
  cypress-run:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 18
      - run: npm install
      - run: npm run cy:run
```

---

## 13. How to Run Tests

```bash
npx cypress open
npx cypress run --browser chrome
```

---

## 14. Conclusion

This README provides **end-to-end clarity with full working code** for a **Cypress E2E automation framework** suitable for beginners and real projects.

---

Happy Testing 🚀

