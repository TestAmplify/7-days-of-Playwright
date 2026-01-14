# 📘 **Day 02 — Lesson 5: `hands_on_locator_practice.md`**

## ✅ Goal

Practice using real locators on a sample website.

---

## 🟦 Practice Site

Use this Playwright demo site:

👉 [https://demo.playwright.dev/todomvc](https://demo.playwright.dev/todomvc)

---

## 🟦 Exercise 1 — Add a Todo

Try:

```js
await page.getByPlaceholder('What needs to be done?').fill('Buy milk');
await page.getByPlaceholder('What needs to be done?').press('Enter');
```

---

## 🟦 Exercise 2 — Assert Todo Exists

```js
await expect(page.getByText('Buy milk')).toBeVisible();
```

---

## 🟦 Exercise 3 — Complete a Todo

```js
await page.getByRole('checkbox').check();
```

---

## 🟦 Exercise 4 — Delete a Todo

Hover first → then click Trash icon.

```js
const todoItem = page.getByText('Buy milk');
await todoItem.hover();
await todoItem.getByRole('button').click();
```

---

## 🟦 Challenge for Newbies

Write a test that:

* Adds 2 todos
* Marks one completed
* Deletes the other
* Verifies counts

This builds locator confidence quickly.

---

## 🎉 Day 2 Complete

You now understand:

* What locators are
* How to use them correctly
* How to write assertions
* How Playwright test structure works
* How to practice on a real site