# 📘 **Day 02 — Lesson 3: `writing_basic_assertions.md`**

## ✅ Goal

Learn how to verify things using Playwright’s built-in `expect` library.

---

## 🟦 Check Page URL

```js
await expect(page).toHaveURL(/dashboard/);
```

---

## 🟦 Check Text Content

```js
await expect(page.getByText('Welcome')).toBeVisible();
```

---

## 🟦 Check Input Value

```js
await expect(page.locator('#email')).toHaveValue('test@example.com');
```

---

## 🟦 Check Element Is Disabled

```js
await expect(page.getByRole('button', { name: 'Submit' })).toBeDisabled();
```

---

## 🟦 Common Assertions Table

| Assertion           | Meaning                   |
| ------------------- | ------------------------- |
| `toBeVisible()`     | Element should be visible |
| `toBeEnabled()`     | Should be clickable       |
| `toHaveText()`      | Match exact text          |
| `toContainText()`   | Match partial text        |
| `toHaveAttribute()` | Check an attribute        |
| `toHaveURL()`       | URL contains pattern      |
| `toHaveTitle()`     | Check page title          |

---

## 🟦 Tip

Assertions **wait automatically**, so no need for manual waits.