
# 📘 Cypress Assertions – Complete Documentation

**Topic:** Assertions in Cypress

---

## 🎯 Learning Objectives

By the end of this module, learners will be able to:

* Understand the role of **assertions** in test validation.
* Use **implicit** and **explicit** assertions in Cypress.
* Work with **BDD (`should`, `expect`)** and **TDD (`assert`)** assertion styles.
* Apply Cypress assertions on **real-time demo websites**.
* Write robust tests that validate UI elements, properties, and values.

---

## 📝 Agenda

1. Introduction to Assertions
2. Types of Assertions

   * Implicit Assertions (`should`, `and`)
   * Explicit Assertions (`expect`, `assert`)
3. Assertion Styles in Cypress

   * Should (BDD style)
   * Expect (BDD style)
   * Assert (TDD style)
4. Hands-on Demos with Real Websites
5. Best Practices in Assertions
6. Assignments

---

## 1. 🔹 Introduction to Assertions

Assertions are **conditions/checks** that validate whether the application behaves as expected.

👉 Example: After login, verify that the dashboard title contains “Welcome”.

Without assertions → automation script only performs actions.
With assertions → automation script verifies correctness.

---

## 2. 🔹 Types of Assertions

### 2.1 Implicit Assertions

* Use `should()` and `and()`.
* Automatically applied on the **subject** returned by Cypress command.

✅ Example:

```javascript
cy.get('#username')
  .should('be.visible')
  .and('have.attr', 'placeholder', 'Enter Username')
```

---

### 2.2 Explicit Assertions

* Use `expect()` or `assert`.
* Require the tester to explicitly define what object/value to validate.

✅ Example:

```javascript
cy.get('#username').then(($el) => {
  const value = $el.attr('placeholder')
  expect(value).to.equal('Enter Username')
})
```

---

## 3. 🔹 Assertion Styles in Cypress

### 3.1 **Should (BDD style)**

```javascript
cy.get('h1').should('contain.text', 'Welcome')
```

### 3.2 **Expect (BDD style)**

```javascript
expect([1,2,3]).to.have.length(3)
expect({name: 'John'}).to.have.property('name', 'John')
```

### 3.3 **Assert (TDD style)**

```javascript
assert.equal(4, 2+2, 'Values are equal')
assert.isTrue(true, 'Value is true')
```

---

## 4. 🖥️ Hands-on Demos with Real Websites

We’ll practice on:

1. 🔗 Cypress Example → [https://example.cypress.io/](https://example.cypress.io)
2. 🔗 Demo QA → [https://demoqa.com/text-box](https://demoqa.com/text-box)
3. 🔗 Automation Practice → [https://the-internet.herokuapp.com/login](https://the-internet.herokuapp.com/login)

---

### Demo 1 – Implicit Assertions

```javascript
describe('Implicit Assertions Demo', () => {
  it('should verify page elements', () => {
    cy.visit('https://example.cypress.io')

    // Check URL & Title
    cy.url().should('include', 'cypress.io')
    cy.title().should('contain', 'Cypress')

    // Check element visibility
    cy.get('h1').should('be.visible').and('contain', 'Cypress')
  })
})
```

---

### Demo 2 – Explicit Assertions with `expect`

```javascript
describe('Explicit Assertions Demo', () => {
  it('should validate object values', () => {
    cy.visit('https://demoqa.com/text-box')

    cy.get('#userName').type('John Doe')
    cy.get('#userEmail').type('john@example.com')
    cy.get('#submit').click()

    cy.get('#name').then(($el) => {
      const text = $el.text()
      expect(text).to.include('John Doe')
    })
  })
})
```

---

### Demo 3 – Assert Style (TDD)

```javascript
describe('Assert Style Demo', () => {
  it('should use assert to validate', () => {
    cy.visit('https://the-internet.herokuapp.com/login')

    cy.get('h2').then(($el) => {
      const text = $el.text()
      assert.equal(text, 'Login Page', 'Correct Page Heading')
    })
  })
})
```

---

## 5. 🏆 Best Practices

* ✅ Use **implicit assertions** for UI checks (visibility, text, CSS, URL).
* ✅ Use **explicit assertions** for **complex validations** (objects, API responses, extracted values).
* ✅ Chain multiple assertions for cleaner tests:

```javascript
cy.get('input#username')
  .should('be.visible')
  .and('have.attr', 'type', 'text')
  .and('not.be.disabled')
```

* ✅ Combine assertions with Mocha hooks (`beforeEach`) for reusable setup.

---

## 6. 📚 Assignments

### Assignment 1 – Implicit Assertions

Visit [https://demoqa.com/text-box](https://demoqa.com/text-box):

* Enter Name & Email.
* Click Submit.
* Verify:

  * URL contains `text-box`.
  * Name field is visible.
  * Email field has `type="email"`.

---

### Assignment 2 – Explicit Assertions

Visit [https://the-internet.herokuapp.com/login](https://the-internet.herokuapp.com/login):

* Enter username: `tomsmith`.
* Enter wrong password: `wrongpass`.
* Click Login.
* Extract the error message and use `expect()` to assert that it contains **"Your password is invalid!"**.

---

### Assignment 3 – Assert Style

Visit [https://example.cypress.io/](https://example.cypress.io):

* Verify page title using `assert.equal`.
* Verify URL contains `"example.cypress.io"` using `assert.include`.

---

✅ **Deliverable:** Push all tests in a new test suite `assertions.cy.js` to your GitHub repo.

---
