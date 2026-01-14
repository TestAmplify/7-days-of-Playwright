# 📘 **Day 02 — Lesson 2: `common_locator_strategies.md`**

## ✅ Goal

Learn the most useful locator strategies beginners should rely on.

---

## 🟦 1. Role-Based Locators (Recommended)

```js
page.getByRole('button', { name: 'Submit' })
```

Roles include:

* button
* link
* textbox
* checkbox
* heading

---

## 🟦 2. Text-Based Locators

```js
page.getByText('Learn More')
```

Matches visible text exactly.

---

## 🟦 3. Label-Based Locators

Great for form fields:

```js
page.getByLabel('Email')
```

---

## 🟦 4. Placeholder Locators

```js
page.getByPlaceholder('Search')
```

---

## 🟦 5. CSS Selectors (Use as fallback)

```js
page.locator('#username')
page.locator('.card-title')
page.locator('input[name="email"]')
```

---

## 🟦 6. Chained Locators

```js
page.getByRole('list').getByRole('listitem')
```

---

## 🟦 Tip

Avoid **XPath**.
Use **Role** → **Text** → **Label** → **CSS** as your locator priority order.