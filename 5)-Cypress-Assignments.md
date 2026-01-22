# Cypress Assignments

## Assignment 1: Basic Setup and Navigation

### Demo Site
https://example.cypress.io

### Task
- Visit a webpage
- Verify the page title

### Test Code
```js
describe('Assignment 1 - Basic Setup and Navigation', () => {
  it('should visit the page and verify title', () => {
    cy.visit('https://example.cypress.io')
    cy.title().should('include', 'Cypress')
  })
})
````

---

## Assignment 2: Interacting with Form Elements

### Demo Site

[https://www.techlistic.com/p/selenium-practice-form.html](https://www.techlistic.com/p/selenium-practice-form.html)

### Task

* Fill out a form
* Submit the form
* Verify form submission

### Test Code

```js
describe('Assignment 2 - Form Interaction', () => {
  it('should fill and submit the form', () => {
    cy.visit('https://www.techlistic.com/p/selenium-practice-form.html')

    cy.get('#firstname').type('Dnyaneshwar')
    cy.get('#lastname').type('Divekar')
    cy.get('#sex-0').check()
    cy.get('#exp-2').check()
    cy.get('#datepicker').type('22/01/2026')
    cy.get('#profession-1').check()
    cy.get('#tool-2').check()
    cy.get('#continents').select('Asia')

    cy.get('#submit').click()
  })
})
```

---

## Assignment 3: Testing User Authentication

### Demo Site

[https://the-internet.herokuapp.com/login](https://the-internet.herokuapp.com/login)

### Valid Credentials

* Username: tomsmith
* Password: SuperSecretPassword!

### Task

* Login with valid credentials
* Verify redirect to dashboard

### Test Code

```js
describe('Assignment 3 - User Authentication', () => {
  it('should login successfully and navigate to dashboard', () => {
    cy.visit('https://the-internet.herokuapp.com/login')

    cy.get('#username').type('tomsmith')
    cy.get('#password').type('SuperSecretPassword!')
    cy.get('button[type="submit"]').click()

    cy.url().should('include', '/secure')
    cy.get('.flash.success')
      .should('contain', 'You logged into a secure area')
  })
})
```

---

## Assignment 4: Testing Dropdown Functionality

### Demo Site

[https://the-internet.herokuapp.com/dropdown](https://the-internet.herokuapp.com/dropdown)

### Task

* Select an option from dropdown
* Verify selected option

### Test Code

```js
describe('Assignment 4 - Dropdown Functionality', () => {
  it('should select an option from dropdown and verify it', () => {
    cy.visit('https://the-internet.herokuapp.com/dropdown')

    cy.get('#dropdown').select('Option 2')

    cy.get('#dropdown')
      .find('option:selected')
      .should('have.text', 'Option 2')
  })
})

