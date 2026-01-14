# 📘 **Day 02 — Lesson 4: `understanding_test_structure.md`**

## ✅ Goal

Understand how Playwright organizes tests.

---

## 🟦 Simple Test Structure

```js
const { test, expect } = require('@playwright/test');

test('example test', async ({ page }) => {
  await page.goto('https://example.com');
  await expect(page).toHaveTitle('Example Domain');
});
```

---

## 🟦 Breakdown

| Part                     | Meaning                                      |
| ------------------------ | -------------------------------------------- |
| `test()`                 | Defines a test                               |
| `'example test'`         | Name of the test                             |
| `async ({ page }) => {}` | Test body, Playwright injects a browser page |
| `expect()`               | Used for assertions                          |

---

## 🟦 Grouping Tests with `test.describe`

```js
test.describe('Login tests', () => {
  test('should show login page', async ({ page }) => {});
  test('should reject invalid login', async ({ page }) => {});
});
```

---

## 🟦 Hooks

Run code before/after tests.

```js
test.beforeEach(async ({ page }) => {
  await page.goto('https://example.com');
});
```

Use hooks sparingly.
Beginners should focus on writing clear tests first.

---

## 🟦 Tip

Keep tests short.
Each test → one behavior.