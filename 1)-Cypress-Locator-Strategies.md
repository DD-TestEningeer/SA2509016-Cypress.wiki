Welcome to the SA2509016-Cypress wiki!



# 📘 Cypress Locator Strategies – Complete Documentation

**Topic:** Locators & Strategies for Web Automation in Cypress

---

## 🎯 Learning Objectives

By the end of this module, learners will be able to:

* Understand different locator strategies supported by Cypress.
* Use `cy.get()`, `cy.contains()`, `cy.find()`, and `cy.xpath()` effectively.
* Apply locators on **real-time demo websites**.
* Write test cases to interact with input fields, buttons, checkboxes, radio buttons, dropdowns, and dynamic elements.
* Handle parent-child relationships and chained locators.

---

## 📝 Agenda

1. Introduction to Locators
2. Locator Strategies in Cypress

   * ID Selector
   * Class Selector
   * Tag Selector
   * Attribute Selector
   * Data-\* Attribute (Recommended)
   * Contains (Text-based)
   * Chained Locators
   * XPath (via plugin)
3. Hands-on Demos with Real Websites
4. Best Practices in Locator Strategy
5. Assignments

---

## 1. 🔹 Introduction to Locators

Locators are **ways to identify elements** on a web page so that Cypress can interact with them.

Cypress primarily supports **CSS selectors**, and optionally **XPath (via plugin)**.

👉 Best Practice: Always prefer **data-* attributes*\* (like `data-cy`, `data-test`, `data-testid`) for stable and maintainable tests.

---

## 2. 🔹 Locator Strategies in Cypress

### 2.1 By **ID Selector**

```javascript
cy.get('#username')
```

* Example: `<input id="username" type="text">`

---

### 2.2 By **Class Selector**

```javascript
cy.get('.btn-primary')
```

* Example: `<button class="btn btn-primary">Submit</button>`

---

### 2.3 By **Tag Selector**

```javascript
cy.get('input')
```

* Example: `<input type="email">`

---

### 2.4 By **Attribute Selector**

```javascript
cy.get('input[type="password"]')
```

* Example: `<input type="password" placeholder="Enter Password">`

---

### 2.5 By **Data-* Attribute (Recommended)*\*

```javascript
cy.get('[data-cy="login-button"]')
```

* Example: `<button data-cy="login-button">Login</button>`

📌 This avoids breakage if CSS or IDs change.

---

### 2.6 By **Text Content (cy.contains)**

```javascript
cy.contains('Submit')
```

* Finds element containing the text “Submit”.

---

### 2.7 **Chained Locators (Parent → Child)**

```javascript
cy.get('form').find('input[type="email"]')
```

* Example:

  ```html
  <form>
    <input type="email" id="userEmail">
  </form>
  ```

---

### 2.8 **XPath Locators (Optional)**

Install plugin:

```bash
npm install -D cypress-xpath
```

Add to `cypress/support/e2e.js`:

```javascript
require('cypress-xpath');
```

Usage:

```javascript
cy.xpath('//button[@id="submit"]')
```

---

## 3. 🖥️ Hands-on Demos with Real Websites

We’ll practice locators on **real demo sites**:

1. 🔗 **Cypress Example Site** → [https://example.cypress.io/](https://example.cypress.io)
2. 🔗 **Automation Practice Form** → [https://demoqa.com/automation-practice-form](https://demoqa.com/automation-practice-form)
3. 🔗 **Selectors Playground** → [https://selectorshub.com/xpath-practice-page/](https://selectorshub.com/xpath-practice-page/)

---

### Demo 1 – ID & Class Locator

```javascript
describe('ID and Class Locators', () => {
  it('should type into username field', () => {
    cy.visit('https://demoqa.com/automation-practice-form')
    cy.get('#firstName').type('John') // ID locator
    cy.get('.mr-sm-2').type('Doe')    // Class locator
  })
})
```

---

### Demo 2 – Attribute & Data-\* Locators

```javascript
describe('Attribute Locators', () => {
  it('should type email and click login', () => {
    cy.visit('https://example.cypress.io/commands/actions')
    cy.get('input[type="email"]').type('test@example.com') // attribute
    cy.get('[data-cy="submit"]').click() // data-* attribute
  })
})
```

---

### Demo 3 – Contains (Text-based)

```javascript
describe('Text-based Locator', () => {
  it('should find button by text', () => {
    cy.visit('https://demoqa.com/automation-practice-form')
    cy.contains('Submit').click()
  })
})
```

---

### Demo 4 – Chained Locators

```javascript
describe('Chained Locators Example', () => {
  it('should find child input inside a form', () => {
    cy.visit('https://selectorshub.com/xpath-practice-page/')
    cy.get('form').find('input[name="email"]').type('test@example.com')
  })
})
```

---

### Demo 5 – XPath Locators

```javascript
describe('XPath Locators Example', () => {
  it('should select element using xpath', () => {
    cy.visit('https://demoqa.com/automation-practice-form')
    cy.xpath('//input[@id="lastName"]').type('Smith')
  })
})
```

---

## 4. 🏆 Best Practices

* ✅ Prefer **data-* attributes*\* over IDs/classes.
* ✅ Use `cy.contains()` for buttons/links with visible text.
* ✅ Avoid complex XPath → maintainability suffers.
* ✅ Chain locators (`cy.get().find()`) for scoped elements.
* ✅ Keep locators DRY → define reusable selectors in `cypress/support/commands.js`.

Example:

```javascript
Cypress.Commands.add('getByData', (selector) => {
  return cy.get(`[data-cy=${selector}]`)
})

// Usage
cy.getByData('login-button').click()
```

---

## 5. 📚 Assignments

### Assignment 1:

Visit [https://demoqa.com/automation-practice-form](https://demoqa.com/automation-practice-form)

* Fill out `First Name`, `Last Name`, `Email`.
* Select Gender using radio button.
* Submit the form.

👉 Use **different locator strategies** (`id`, `class`, `attribute`, `contains`).

---

### Assignment 2:

Visit [https://selectorshub.com/xpath-practice-page/](https://selectorshub.com/xpath-practice-page/)

* Enter email and password using `cy.get()` and `cy.find()`.
* Click login using `cy.contains('Login')`.
* Then redo the same test with **XPath locators**.

---

### Assignment 3:

Create a **custom command** in `commands.js` to locate elements by `data-cy` and refactor an existing test to use it.

---

✅ **Deliverable:** Push all tests in a new test suite `locatorStrategies.cy.js` to your GitHub repo.
