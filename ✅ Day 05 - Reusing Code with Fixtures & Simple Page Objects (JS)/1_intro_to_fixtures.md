# 📘 **Day 05 — Lesson 1: `intro_to_fixtures.md`**

## ✅ Goal

Understand what a **fixture** is in Playwright and why beginners should use only the simplest version.

---

## 🟦 What Is a Fixture?

A **fixture** is a piece of reusable setup that Playwright gives you *for free*.

Example:
Playwright provides the **`page`** fixture automatically:

```js
test('example', async ({ page }) => {
  await page.goto('https://example.com');
});
```

You didn't create `page`.
Playwright injected it for you.

That is a fixture.

---

## 🟦 Why They Matter

Fixtures help you:

✔ Reuse browser pages
✔ Share setup between tests
✔ Keep tests clean
✔ Avoid repeating code

---

## 🟦 The Only Fixture Beginners Need

A **custom fixture** that logs in once per test.

Create a helper file:

```
fixtures/
  loginFixture.js
```

Inside:

```js
exports.login = async (page) => {
  await page.goto('https://app.com/login');
  await page.fill('#email', 'user@example.com');
  await page.fill('#password', 'password123');
  await page.click('button[type="submit"]');
};
```

Then use it:

```js
const { login } = require('../fixtures/loginFixture');

test('dashboard loads', async ({ page }) => {
  await login(page);
  await expect(page).toHaveURL(/dashboard/);
});
```

---

## 🟦 When Should Beginners Use Fixtures?

Use a fixture when:

✔ It prevents repeating the same steps
✔ It matches a clear user action (ex: login)
✔ It keeps tests readable

Don’t use fixtures for:
❌ complex browser states
❌ databases
❌ advanced injection
❌ multi-fixture systems

Keep it simple.

---

## 📌 Takeaway

A fixture = reusable setup.
As a beginner → just learn the login fixture pattern.