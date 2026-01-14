## 🟦 Step 3 — Where to Put Reusable Steps

Create a folder:

```
helpers/
  login.js
```

Inside `login.js`:

```js
exports.login = login;
```

Import it:

```js
const { login } = require('../helpers/login');
```

---

## 🟦 What Makes a Step Reusable?

A step is reusable if it:

✔ Appears in more than one test
✔ Represents a clear user action
✔ Reduces code duplication
✔ Simplifies test readability

Examples:

* Login
* Logout
* Navigate to a dashboard
* Add an item
* Search

---

## 🟦 What Not to Extract Too Early

Don’t extract tiny things like:

❌ One field
❌ One button click
❌ One locator

Beginners should extract at the **action level**, not at the **locator level**.

---

## 🟦 Tip

Reusable steps make your tests *faster to write* and *easier to maintain*.