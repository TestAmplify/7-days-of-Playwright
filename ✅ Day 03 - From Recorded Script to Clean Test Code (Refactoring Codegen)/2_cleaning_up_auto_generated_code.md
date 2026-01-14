# 📘 **Day 03 — Lesson 2: `cleaning_up_auto_generated_code.md`**

## ✅ Goal

Learn how to simplify and clean the noisy code produced by Codegen.

---

## 🟦 Example: Raw Codegen Output

```js
await page.goto('https://example.com/');
await page.getByRole('link', { name: 'More information' }).click();
await page.getByRole('heading', { name: 'Example Domain' }).click();
await page.getByText('Example Domain').click();
```

Problems:

* Duplicate clicks
* Repeated locators
* Unnecessary interactions
* No assertions

---

## 🟦 Step 1 — Remove Redundant Actions

Bad:

```js
await page.getByRole('heading', { name: 'Example Domain' }).click();
await page.getByText('Example Domain').click();
```

Good:

```js
// No need to click a heading to validate it
```

---

## 🟦 Step 2 — Replace Long Locators With Clean Ones

Bad:

```js
page.locator('div:nth-child(2) > button')
```

Good:

```js
page.getByRole('button', { name: 'Start' })
```

---

## 🟦 Step 3 — Add Assertions Manually

This makes your test meaningful.

Before:

```js
await page.getByRole('link', { name: 'More information' }).click();
```

After:

```js
await page.getByRole('link', { name: 'More information' }).click();
await expect(page).toHaveURL(/more/);
```

---

## 🟦 Step 4 — Keep Only the Steps Needed

A clean test should follow this pattern:

1. Go somewhere
2. Do an action
3. Assert an outcome

If a Codegen step doesn’t fit this pattern → delete it.

---

## 📌 Takeaway

Your test should read like a short, simple user story — not a robot script.



# 📘 **Day 03 — Lesson 3: `extracting_reusable_steps.md`**

## ✅ Goal

Learn how to extract repeated steps so your tests stay clean and easy to update.

---

## 🟦 Why Extract Steps?

Beginners often copy/paste recorded steps across tests:

```js
await page.goto('https://app.com/login');
await page.getByLabel('Email').fill('user@example.com');
await page.getByLabel('Password').fill('pass123');
await page.getByRole('button', { name: 'Login' }).click();
```

You don’t want this repeated in **10 different tests**.

---

## 🟦 Step 1 — Create a Helper Function

Example: **login helper**

```js
async function login(page, email, password) {
  await page.goto('https://app.com/login');
  await page.getByLabel('Email').fill(email);
  await page.getByLabel('Password').fill(password);
  await page.getByRole('button', { name: 'Login' }).click();
}
```

---

## 🟦 Step 2 — Use It in Tests

```js
test('view dashboard', async ({ page }) => {
  await login(page, 'user@example.com', 'pass123');
  await expect(page).toHaveURL(/dashboard/);
});
```
