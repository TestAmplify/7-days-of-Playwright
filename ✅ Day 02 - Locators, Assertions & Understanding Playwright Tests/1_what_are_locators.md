# 📘 **Day 02 — Lesson 1: `what_are_locators.md`**

## ✅ Goal

Understand what *locators* are and why they matter in Playwright.

---

## 🟦 What Is a Locator?

A **locator** tells Playwright *which element* on the page you want to interact with.

Example:

```js
await page.getByRole('button', { name: 'Login' }).click();
```

This means:

* Find a **button**
* With the visible text **Login**
* Then click it

---

## 🟦 Why Locators Matter

Because they make your test stable and readable:

✔ Don’t break easily
✔ Reflect real user behavior
✔ Use accessibility attributes behind the scenes

---

## 🟦 Common Locator Types

Playwright supports powerful locator engines:

* **getByRole** → based on accessibility roles
* **getByText** → match visible text
* **getByLabel** → form labels
* **getByPlaceholder** → input placeholders
* **CSS locators** → fallback
* **XPath** → avoid unless necessary

---

## 🟦 Tip for Beginners

Always try the “ByRole” locator first.
It’s the most stable.