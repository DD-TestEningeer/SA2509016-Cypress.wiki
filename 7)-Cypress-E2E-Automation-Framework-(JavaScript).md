# Cypress E2E Automation Framework (JavaScript)
## OrangeHRM Demo Site – Beginner Friendly Guide

---

## 1. Introduction
This document explains how to design and understand a **Cypress-based End-to-End (E2E) automation framework** using **JavaScript** for the **OrangeHRM Demo application**.

The framework is designed to be:
- Beginner friendly
- Easy to maintain
- Scalable for future test cases
- Suitable for real-world projects and CI/CD pipelines

> **Scope**: UI-only automation (no API testing)

---

## 2. Key Features Covered

- Multi-page E2E workflows
- Hybrid **Page Object Model (POM) + Custom Commands**
- Fixtures for reusable test data and credentials
- Mochawesome HTML + JSON reports
- Sequential execution in **Chrome & Edge**
- Multi-environment support (Dev, QA, Staging, Prod)
- GitHub Actions CI/CD integration

---

## 3. Technology Stack

| Tool | Purpose |
|----|----|
| Cypress | E2E Test Automation |
| JavaScript | Test scripting language |
| Node.js | Runtime environment |
| Mochawesome | Test reporting |
| GitHub Actions | CI/CD execution |

---

## 4. High-Level Framework Design

The framework follows **layered architecture**:

1. **Test Layer** – Test cases only
2. **Page Layer** – Page objects & UI actions
3. **Command Layer** – Reusable Cypress commands
4. **Data Layer** – Test data & environment configs
5. **Config & Report Layer** – Cypress config & reports

---

## 5. Recommended Folder Structure

```
cypress/
│
├── e2e/
│   ├── login/
│   │   └── login.cy.js
│   ├── admin/
│   │   └── admin.cy.js
│   └── leave/
│       └── leave.cy.js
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
│   └── mochawesome/
│
└── screenshots/

cypress.config.js
package.json
README.md
```

---

## 6. Hybrid Page Object Model (POM)

### What is POM?
Page Object Model means:
- Each application page has a **separate JS file**
- Page files contain **locators and actions**
- Test files do NOT contain UI details

### Why Hybrid POM?
We combine:
- **Page Objects** → Page-specific actions
- **Custom Commands** → Common reusable actions (login, logout)

This keeps tests:
- Clean
- Short
- Easy to read

---

## 7. Custom Commands (Reusable Actions)

Custom commands are stored in:
```
cypress/support/commands.js
```

Used for:
- Login
- Logout
- Common navigation steps

**Benefit**:
- Avoids duplicate code
- Easier maintenance

---

## 8. Fixtures – Test Data Management

Fixtures store **static reusable test data**.

Example data types:
- User credentials
- Employee names
- Leave types

Stored under:
```
cypress/fixtures/
```

**Why fixtures?**
- No hardcoded values in tests
- Easy to update data
- Supports multiple environments

---

## 9. Multi-Page E2E Workflow Design

Example workflow:

1. Login
2. Navigate to Dashboard
3. Open Admin Module
4. Add / Search user
5. Logout

Each step is:
- Handled by Page Objects
- Triggered from test files

This simulates **real user behavior**.

---

## 10. Multi-Environment Configuration

Supported environments:
- Dev
- QA
- Staging
- Prod

Handled using:
- `cypress.config.js`
- `Cypress.env()` values

Benefits:
- Same tests run on different URLs
- No test code changes needed

---

## 11. Browser & Execution Strategy

- Supported browsers:
  - Chrome
  - Edge

- Tests run **sequentially** (default Cypress behavior)
- Stable execution for beginners

---

## 12. Reporting – Mochawesome

Reports generated:
- HTML report (human readable)
- JSON report (CI usage)

Stored under:
```
cypress/reports/
```

Benefits:
- Screenshots on failure
- Easy sharing with team

---

## 13. CI/CD – GitHub Actions

Framework supports:
- Headless execution
- Automated runs on push / pull request

Typical flow:
1. Checkout code
2. Install dependencies
3. Run Cypress tests
4. Generate reports

---

## 14. Best Practices Followed

- One assertion type per test
- Independent test cases
- Clear test naming
- No hardcoded waits
- Reusable components
- Beginner-friendly structure

---

## 15. Who Should Use This Framework?

- Beginner QA Engineers
- Manual testers moving to automation
- Cypress learners
- Small to medium QA teams

---

## 16. Next Enhancements (Future Scope)

- Role-based test execution
- Parallel execution
- Test tagging
- Dashboard integration

---

## 17. Conclusion

This Cypress E2E automation framework provides a **clean, scalable, and beginner-friendly** approach for testing the **OrangeHRM demo site** using real-world practices.

It is suitable for learning, interviews, and production-level projects.

---

**Happy Testing 🚀**

