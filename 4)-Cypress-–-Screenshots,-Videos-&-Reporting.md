
# 📘 Cypress – Screenshots, Videos & Reporting

**Topic:** Capturing Screenshots, Recording Videos, and Generating Reports in Cypress

---

## 🎯 Learning Objectives

By the end of this module, learners will be able to:

* Capture **screenshots** of entire pages or specific elements.
* Understand Cypress’ **automatic screenshot on failure** feature.
* Use Cypress’ **video recording** for test runs.
* Configure Cypress for screenshots and videos.
* Generate HTML reports using **Mochawesome** reporter.
* Apply these tools in **real-time debugging and CI/CD pipelines**.

---

## 📝 Agenda

1. Introduction
2. Capturing Screenshots

   * Full-page screenshot
   * Element-level screenshot
   * Automatic screenshots on failure
3. Video Recording in Cypress

   * Recording CLI runs
   * Configuring video options
4. Configuring Screenshots & Videos in `cypress.config.js`
5. Reporting with Mochawesome
6. Real-Time Use Case Scenarios
7. Hands-on Demos
8. Best Practices
9. Assignments

---

## 1. 🔹 Introduction

Screenshots, videos, and reports are **crucial for debugging** test failures and sharing results with stakeholders.

* **Screenshots** → Capture test evidence.
* **Videos** → Record test execution steps.
* **Reports** → Present execution summary in HTML format.

---

## 2. 🔹 Capturing Screenshots

### a) Manual Screenshots

```javascript
cy.screenshot('home-page') // Full page screenshot
```

### b) Element Screenshots

```javascript
cy.get('#submitBtn').screenshot('submit-button')
```

### c) Automatic Screenshots

* Cypress automatically captures screenshots **on failure** during `cypress run`.
* Saved under `/cypress/screenshots/`.

📌 Demo site: [https://example.cypress.io/](https://example.cypress.io)

---

## 3. 🔹 Video Recording in Cypress

* Cypress records videos when running tests via CLI:

```bash
npx cypress run
```

* Videos are stored in `/cypress/videos/`.
* By default, Cypress only saves videos **if tests fail** (configurable).

### Example: Run specific test with video recording

```bash
npx cypress run --spec "cypress/e2e/login.cy.js"
```

---

## 4. 🔹 Configuring Screenshots & Videos

Modify `cypress.config.js`:

```javascript
const { defineConfig } = require("cypress");

module.exports = defineConfig({
  e2e: {
    baseUrl: "https://example.cypress.io",
    screenshotsFolder: "cypress/screenshots",
    videosFolder: "cypress/videos",
    screenshotOnRunFailure: true,   // capture screenshot on failure
    video: true,                    // enable video recording
    videoCompression: 32,           // compress video size
    retries: 1                      // retry failed tests
  }
});
```

👉 To disable video:

```javascript
video: false
```

---

## 5. 🔹 Reporting with Mochawesome

### Step 1: Install Reporter

```bash
npm install --save-dev mochawesome mochawesome-merge mochawesome-report-generator
```

### Step 2: Run Cypress with Reporter

Update `package.json`:

```json
"scripts": {
  "test": "cypress run --reporter mochawesome --reporter-options reportDir=cypress/reports/mochawesome,overwrite=false,html=false,json=true"
}
```

### Step 3: Merge Reports

```bash
npx mochawesome-merge cypress/reports/mochawesome/*.json > mochawesome.json
```

### Step 4: Generate HTML Report

```bash
npx marge mochawesome.json
```

📌 Output: `/mochawesome-report/index.html`

---

## 6. 🔹 Real-Time Use Cases

### Case 1 – Debugging Failed Tests

* Test fails due to locator change.
* Cypress auto-captures screenshot + video.
* QA reviews logs & visuals → quickly identifies root cause.

### Case 2 – Sharing Evidence with Stakeholders

* Generate **Mochawesome HTML report**.
* Attach it in CI/CD build output or email to team.
* Provides **clear evidence** of pass/fail results.

### Case 3 – CI/CD Integration

* Run Cypress in **GitHub Actions/Jenkins**.
* Collect screenshots, videos, and reports as **artifacts**.
* Transparent visibility of test results.

---

## 7. 🖥️ Hands-on Demos

### Demo 1 – Capture Screenshot

```javascript
describe('Screenshot Demo', () => {
  it('should capture homepage screenshot', () => {
    cy.visit('https://example.cypress.io')
    cy.screenshot('homepage')
  })
})
```

---

### Demo 2 – Screenshot of Element

```javascript
describe('Element Screenshot Demo', () => {
  it('should capture screenshot of a button', () => {
    cy.visit('https://example.cypress.io/commands/actions')
    cy.get('.action-btn').screenshot('action-button')
  })
})
```

---

### Demo 3 – Failure Screenshot

```javascript
describe('Failure Screenshot Demo', () => {
  it('should fail and capture screenshot', () => {
    cy.visit('https://example.cypress.io')
    cy.get('#wrong-id').should('be.visible') // intentionally wrong
  })
})
```

---

### Demo 4 – Video Recording

```bash
npx cypress run --spec "cypress/e2e/screenshotDemo.cy.js"
```

---

### Demo 5 – Generate Mochawesome Report

```bash
npm run test
npx mochawesome-merge cypress/reports/mochawesome/*.json > mochawesome.json
npx marge mochawesome.json
```

---

## 8. 🏆 Best Practices

* ✅ Always enable **screenshot on failure** in config.
* ✅ Keep video recording enabled in CI runs for debugging.
* ✅ Store reports as build artifacts in CI/CD.
* ✅ Use meaningful names in `.screenshot()` for clarity.
* ✅ Regularly clean old screenshots/videos to save space.

---

## 9. 📚 Assignments

### Assignment 1 – Screenshot Capture

* Visit [https://example.cypress.io/](https://example.cypress.io).
* Capture:

  * Full-page screenshot.
  * Screenshot of a specific element (e.g., button).

---

### Assignment 2 – Video Recording

* Run a test with **intentional failure**.
* Verify that Cypress recorded a **video** and stored it under `/videos/`.

---

### Assignment 3 – Reporting

* Install **Mochawesome**.
* Run your Cypress tests with the reporter.
* Generate and open the HTML report.

---

✅ **Deliverable:** Push your Cypress project with:

* `cypress.config.js` updated for screenshots & videos.
* New test suite `reporting.cy.js`.
* Generated Mochawesome HTML report (`/mochawesome-report/`).

---