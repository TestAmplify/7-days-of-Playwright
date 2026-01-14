# 📘 **Day 05 — Lesson 3: `building_a_simple_page_object.md`**

## ✅ Goal

Build a **very simple**, beginner-friendly Page Object using Playwright + JavaScript.

---

# 🟦 Step 1: Create the Folder

```
page-objects/
  LoginPage.js
```

---

# 🟦 Step 2: Build the Simple Class

Inside `LoginPage.js`:

```js
class LoginPage {
  constructor(page) {
    this.page = page;
    this.emailInput = page.getByLabel('Email');
    this.passwordInput = page.getByLabel('Password');
    this.loginButton = page.getByRole('button', { name: 'Login' });
  }

  async goto() {
    await this.page.goto('https://app.com/login');
  }

  async login(email, password) {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    await this.loginButton.click();
  }
}

module.exports = { LoginPage };
```

---

# 🟦 Step 3: Use It in a Test

```js
const { test, expect } = require('@playwright/test');
const { LoginPage } = require('../page-objects/LoginPage');

test('user can log in', async ({ page }) => {
  const loginPage = new LoginPage(page);

  await loginPage.goto();
  await loginPage.login('user@example.com', 'password123');

  await expect(page).toHaveURL(/dashboard/);
});
```

---

# 🟦 Step 4: Why This Works Well for Beginners

✔ All locators live in one place
✔ Tests become readable
✔ Page actions are reusable
✔ No unnecessary complexity

---

# 🟦 Optional: Add Simple Assertions

Inside the `LoginPage` class:

```js
async expectErrorMessage(text) {
  await expect(this.page.getByText(text)).toBeVisible();
}
```

Still simple. No advanced patterns.

---

## 📌 Takeaway

A simple Page Object is just:

* A class
* Some locators
* Some actions

That’s it.
This is enough for 90% of beginner test automation work.