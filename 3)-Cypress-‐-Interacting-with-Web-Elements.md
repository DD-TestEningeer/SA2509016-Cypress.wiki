# 📘 Cypress – Interacting with Web Elements

**Topic:** Web Element Interactions in Cypress

---

## 🎯 Learning Objectives

By the end of this module, learners will be able to:

* Interact with **input fields, buttons, checkboxes, radio buttons, dropdowns, links, and modals**.
* Perform **keyboard and mouse actions** in Cypress.
* Work with **file uploads, drag-and-drop, hover, scrolling, and iframes**.
* Automate **real-time scenarios** on demo websites.
* Apply best practices for stable and maintainable test scripts.

---

## 📝 Agenda

1. Introduction to Web Element Interactions
2. Input Fields & Text Areas
3. Buttons & Links
4. Checkboxes & Radio Buttons
5. Dropdowns (Static & Dynamic)
6. Keyboard Actions
7. Mouse Actions (Click, Double Click, Right Click, Hover)
8. File Uploads
9. Drag and Drop
10. Scroll into View
11. Iframes Handling
12. Hands-on Demos
13. Best Practices
14. Assignments

---

## 1. 🔹 Introduction

Web automation is not only about locating elements — it’s about **interacting** with them the way a real user would: typing, clicking, selecting, dragging, dropping, etc.

Cypress provides **powerful APIs** to simulate these interactions.

---

## 2. 🔹 Input Fields & Text Areas

```javascript
// Typing into an input field
cy.get('#username').type('testUser')

// Typing with delay
cy.get('#username').type('testUser', { delay: 100 })

// Clearing text
cy.get('#username').clear()
```

📌 Demo site: [https://demoqa.com/text-box](https://demoqa.com/text-box)

---

## 3. 🔹 Buttons & Links

```javascript
// Click a button
cy.get('#submit').click()

// Force click (even if hidden/disabled)
cy.get('#hiddenBtn').click({ force: true })

// Open link
cy.contains('More information').click()
```

📌 Demo site: [https://the-internet.herokuapp.com/add\_remove\_elements/](https://the-internet.herokuapp.com/add_remove_elements/)

---

## 4. 🔹 Checkboxes & Radio Buttons

```javascript
// Check and uncheck
cy.get('#agree').check().should('be.checked')
cy.get('#agree').uncheck().should('not.be.checked')

// Select radio button
cy.get('input[type="radio"][value="male"]').check()
```

📌 Demo site: [https://demoqa.com/automation-practice-form](https://demoqa.com/automation-practice-form)

---

## 5. 🔹 Dropdowns (Static & Dynamic)

### Static `<select>` dropdown

```javascript
cy.get('select#country').select('India')       // by text
cy.get('select#country').select('IN')          // by value
cy.get('select#country').select(1)             // by index
```

### Dynamic (custom HTML dropdown)

```javascript
cy.get('.dropdown-toggle').click()
cy.contains('Option 2').click()
```

📌 Demo site: [https://demoqa.com/select-menu](https://demoqa.com/select-menu)

---

## 6. 🔹 Keyboard Actions

```javascript
// Typing with special keys
cy.get('#username').type('testUser{enter}')
cy.get('#password').type('Password123{tab}')
```

---

## 7. 🔹 Mouse Actions

```javascript
// Double click
cy.get('#doubleClickBtn').dblclick()

// Right click
cy.get('#rightClickBtn').rightclick()

// Hover (using trigger)
cy.get('#menu').trigger('mouseover')
```

📌 Demo site: [https://demoqa.com/buttons](https://demoqa.com/buttons)

---

## 8. 🔹 File Uploads

Install plugin:

```bash
npm install --save-dev cypress-file-upload
```

Add to `cypress/support/e2e.js`:

```javascript
import 'cypress-file-upload';
```

Usage:

```javascript
cy.get('#uploadFile').attachFile('sample.pdf')
```

📌 Demo site: [https://the-internet.herokuapp.com/upload](https://the-internet.herokuapp.com/upload)

---

## 9. 🔹 Drag and Drop

Install plugin:

```bash
npm install --save-dev @4tw/cypress-drag-drop
```

Add to `cypress/support/e2e.js`:

```javascript
import '@4tw/cypress-drag-drop'
```

Usage:

```javascript
cy.get('#draggable').drag('#droppable')
```

📌 Demo site: [https://demoqa.com/droppable](https://demoqa.com/droppable)

---

## 10. 🔹 Scroll into View

```javascript
cy.get('#footer').scrollIntoView().should('be.visible')
```

📌 Demo site: [https://example.cypress.io/commands/actions](https://example.cypress.io/commands/actions)

---

## 11. 🔹 Iframes Handling

Cypress doesn’t support iframes natively. Use plugin:

```bash
npm install -D cypress-iframe
```

Add to `cypress/support/e2e.js`:

```javascript
import 'cypress-iframe';
```

Usage:

```javascript
cy.frameLoaded('#iframeId')
cy.iframe().find('button#clickMe').click()
```

📌 Demo site: [https://the-internet.herokuapp.com/iframe](https://the-internet.herokuapp.com/iframe)

---

## 12. 🖥️ Hands-on Demos

### Demo 1 – Login Form Interaction

```javascript
describe('Login Form Interaction', () => {
  it('should enter credentials and submit', () => {
    cy.visit('https://the-internet.herokuapp.com/login')
    cy.get('#username').type('tomsmith')
    cy.get('#password').type('SuperSecretPassword!')
    cy.get('button[type="submit"]').click()
    cy.get('.flash').should('contain', 'You logged into a secure area!')
  })
})
```

---

### Demo 2 – Dropdown & Checkbox

```javascript
describe('Dropdown and Checkbox Demo', () => {
  it('should select country and check checkbox', () => {
    cy.visit('https://demoqa.com/automation-practice-form')
    cy.get('#firstName').type('Jane')
    cy.get('#lastName').type('Doe')
    cy.get('#gender-radio-2').check({ force: true })
    cy.get('#state').click()
    cy.contains('NCR').click()
  })
})
```

---

### Demo 3 – Drag and Drop

```javascript
describe('Drag and Drop Demo', () => {
  it('should drag element into target', () => {
    cy.visit('https://demoqa.com/droppable')
    cy.get('#draggable').drag('#droppable')
    cy.get('#droppable p').should('have.text', 'Dropped!')
  })
})
```

---

## 13. 🏆 Best Practices

* ✅ Prefer **data-cy attributes** for stable selectors.
* ✅ Use `{ force: true }` carefully → avoid bypassing hidden/disabled logic unless necessary.
* ✅ For dynamic elements, use **contains()** with text.
* ✅ Use **plugins** for drag-drop, file upload, iframes.
* ✅ Reuse interactions with **custom commands** in `support/commands.js`.

---

## 14. 📚 Assignments

### Assignment 1 – Form Automation

Visit [https://demoqa.com/automation-practice-form](https://demoqa.com/automation-practice-form)

* Enter Name, Email, and Mobile Number.
* Select Gender & Hobbies.
* Upload a picture.
* Submit the form.
* Validate that the confirmation modal appears.

---

### Assignment 2 – File Upload

Visit [https://the-internet.herokuapp.com/upload](https://the-internet.herokuapp.com/upload)

* Upload a sample file.
* Verify success message.

---

### Assignment 3 – Advanced Interactions

Visit [https://demoqa.com/buttons](https://demoqa.com/buttons)

* Perform **double click** on “Double Click Me” button.
* Perform **right click** on “Right Click Me” button.
* Perform **single click** on “Click Me” button.
* Assert success messages.

---

✅ **Deliverable:** Push all tests into a suite `webElementInteractions.cy.js` in your GitHub repo.

---