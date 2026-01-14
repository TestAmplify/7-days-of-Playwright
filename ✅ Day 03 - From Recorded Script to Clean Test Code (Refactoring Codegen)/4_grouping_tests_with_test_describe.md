# 📘 **Day 03 — Lesson 4: `grouping_tests_with_test_describe.md`**

## ✅ Goal

Organize tests into groups using `test.describe()`.

---

## 🟦 Why Group Tests?

Grouping helps you:

* Keep related tests together
* Add shared setup for a group
* Improve readability
* Run a specific group only
* Maintain clarity in your repo

---

## 🟦 Basic Grouping

```js
const { test, expect } = require('@playwright/test');

test.describe('Login', () => {
  test('valid login', async ({ page }) => {
    // test code
  });

  test('invalid login', async ({ page }) => {
    // test code
  });
});
```

---

## 🟦 Add Before Each (Optional)

```js
test.describe('Dashboard', () => {
  test.beforeEach(async ({ page }) => {
    await page.goto('https://app.com/dashboard');
  });

  test('shows header', async ({ page }) => {
    await expect(page.getByRole('heading', { name: 'Dashboard' })).toBeVisible();
  });

  test('shows widgets', async ({ page }) => {
    await expect(page.getByText('Analytics')).toBeVisible();
  });
});
```

Use this sparingly.
Beginners should avoid overusing hooks.

---

## 🟦 Grouping by Feature (Recommended)

```
tests/
  login/
    valid_login.spec.js
    invalid_login.spec.js
  dashboard/
    dashboard_ui.spec.js
    dashboard_widgets.spec.js
```

---

## 🟦 Run a Group Only

```bash
npx playwright test --grep "@dashboard"
```

Tag your suite:

```js
test.describe('@dashboard Dashboard tests', () => {});
```

---

## 🟦 Tip

A grouped test suite should read like a small chapter in a book.
Clear. Organized. Focused.

---

## 🎉 Day 03 Complete

You now know:

* How to read Codegen output
* How to clean noisy test code
* How to extract reusable actions
* How to group tests professionally