# Cypress Cheat Sheet: Locators, Assertions & Web Interactions

---

## 🔎 Most Useful Locators in Cypress

| Locator Type  | Syntax                 | Example                           | Usage                   |
| ------------- | ---------------------- | --------------------------------- | ----------------------- |
| ID            | `#id`                  | `cy.get('#username')`             | Fastest, unique element |
| Class         | `.class`               | `cy.get('.login-btn')`            | Multiple elements       |
| Attribute     | `[attr=value]`         | `cy.get('[type="submit"]')`       | Stable when IDs missing |
| data-testid   | `[data-testid]`        | `cy.get('[data-testid="login"]')` | **Best practice**       |
| Name          | `[name=value]`         | `cy.get('[name="email"]')`        | Forms                   |
| Tag           | `tag`                  | `cy.get('input')`                 | Generic selection       |
| Child         | `parent > child`       | `cy.get('form > input')`          | Direct child            |
| Descendant    | `parent child`         | `cy.get('form input')`            | Nested elements         |
| Contains text | `cy.contains()`        | `cy.contains('Submit')`           | Visible text            |
| Index         | `.eq()`                | `cy.get('li').eq(0)`              | Specific element        |
| First / Last  | `.first()` / `.last()` | `cy.get('li').first()`            | List handling           |

---

## ✅ Most Used Assertions in Cypress

| Assertion Type | Syntax                  | Example                                                |
| -------------- | ----------------------- | ------------------------------------------------------ |
| Text contains  | `should('contain')`     | `cy.get('.msg').should('contain','Success')`           |
| Exact text     | `should('have.text')`   | `cy.get('h1').should('have.text','Login')`             |
| Visible        | `should('be.visible')`  | `cy.get('#btn').should('be.visible')`                  |
| Exists         | `should('exist')`       | `cy.get('.alert').should('exist')`                     |
| Enabled        | `should('be.enabled')`  | `cy.get('#submit').should('be.enabled')`               |
| Disabled       | `should('be.disabled')` | `cy.get('#submit').should('be.disabled')`              |
| Checked        | `should('be.checked')`  | `cy.get('#remember').should('be.checked')`             |
| URL contains   | `cy.url()`              | `cy.url().should('include','/dashboard')`              |
| Title check    | `cy.title()`            | `cy.title().should('eq','Home')`                       |
| Attribute      | `should('have.attr')`   | `cy.get('a').should('have.attr','href')`               |
| Value          | `should('have.value')`  | `cy.get('#email').should('have.value','abc@test.com')` |
| Length         | `should('have.length')` | `cy.get('li').should('have.length',5)`                 |

---

## 🖱️ Common Web Interactions in Cypress

| Interaction     | Command                 | Example                                  |
| --------------- | ----------------------- | ---------------------------------------- |
| Visit URL       | `cy.visit()`            | `cy.visit('/login')`                     |
| Click           | `click()`               | `cy.get('#login').click()`               |
| Type text       | `type()`                | `cy.get('#email').type('test@mail.com')` |
| Clear text      | `clear()`               | `cy.get('#search').clear()`              |
| Checkbox        | `check()` / `uncheck()` | `cy.get('#terms').check()`               |
| Radio button    | `check()`               | `cy.get('[value="male"]').check()`       |
| Dropdown        | `select()`              | `cy.get('#country').select('India')`     |
| Hover           | `trigger()`             | `cy.get('.menu').trigger('mouseover')`   |
| Scroll          | `scrollIntoView()`      | `cy.get('#footer').scrollIntoView()`     |
| Force action    | `{ force: true }`       | `cy.get('#hidden').click({force:true})`  |
| Wait            | `cy.wait()`             | `cy.wait(2000)`                          |
| Reload          | `cy.reload()`           | `cy.reload()`                            |
| Go back/forward | `cy.go()`               | `cy.go('back')`                          |
| Screenshot      | `cy.screenshot()`       | `cy.screenshot('home-page')`             |

---

