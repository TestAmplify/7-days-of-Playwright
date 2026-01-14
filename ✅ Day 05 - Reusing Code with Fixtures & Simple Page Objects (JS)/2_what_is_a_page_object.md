# 📘 **Day 05 — Lesson 2: `what_is_a_page_object.md`**

## ✅ Goal

Understand what a **Page Object** is in the simplest possible way.

---

## 🟦 What Is a Page Object?

A **Page Object** is a **JavaScript class** that represents a **single page** in your app.

It contains:

* Locators
* Reusable actions
* Optional assertions

---

## 🟦 Why Use Page Objects?

✔ Cleaner tests
✔ No repeated locators
✔ Reusable actions
✔ Easier maintenance

Example without Page Object:

```js
await page.getByRole('textbox', { name: 'Email' }).fill('user@example.com');
await page.getByRole('textbox', { name: 'Password' }).fill('pass123');
await page.getByRole('button', { name: 'Login' }).click();
```

This repeats across tests.

---

## 🟦 With a Page Object

```js
await loginPage.login('user@example.com', 'pass123');
```

MUCH cleaner.

---

## 🟦 Beginner Rule

A Page Object should only contain:

✔ Simple locators
✔ Simple actions
❌ No chaining
❌ No conditionals
❌ No complexity

---

## 🟦 What Not to Do (for now)

Do NOT add:

* multiple classes inside one file
* inheritance
* complex logic
* dynamic locators
* cross-page flow methods

Keep it simple.

---

## 📌 Takeaway

A Page Object = one page + its actions.