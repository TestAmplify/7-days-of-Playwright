# 📘 **Day 01 — Lesson 4: `record_first_test_with_codegen.md`**

## ✅ Goal

Record your first real test using Codegen and save it into the project.

---

## 🟦 Step 1 — Run Codegen

```bash
npx playwright codegen https://playwright.dev
```

---

## 🟦 Step 2 — Perform a Simple Test Action

Example flow to record:

1. Load homepage
2. Click “Get started”
3. Verify navigation

Playwright generates something like:

```js
await page.goto('https://playwright.dev');
await page.getByRole('link', { name: 'Get started' }).click();
```

---

## 🟦 Step 3 — Save the Test

Create a test file:

```
tests/
 └── day1-first-test.spec.js
```

Add:

```js
const { test, expect } = require('@playwright/test');

test('My first recorded Playwright test', async ({ page }) => {
  await page.goto('https://playwright.dev');
  await page.getByRole('link', { name: 'Get started' }).click();

  await expect(page).toHaveURL(/docs/);
});
```

---

## 🟦 Step 4 — Run the Test

```bash
npx playwright test
```

✔ Browser launches
✔ Test runs
✔ Report generated

---

## 🟦 You Just Wrote Your First Test

…and you didn’t even write most of the code. 😎
This is why beginners love Playwright.