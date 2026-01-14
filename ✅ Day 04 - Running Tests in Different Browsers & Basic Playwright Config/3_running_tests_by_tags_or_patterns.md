# 📘 **Day 04 — Lesson 3: `running_tests_by_tags_or_patterns.md`**

## ✅ Goal

Learn how to run specific tests using **tags**, **patterns**, and **grep** filters.

---

# 🟦 1. Running Tests Using File Patterns

Run only tests matching a pattern:

```bash
npx playwright test login
```

Matches:

```
tests/login.spec.js  
tests/login-flow.spec.js  
tests/auth/login-basic.spec.js  
```

You can also specify an exact file:

```bash
npx playwright test tests/auth/login.spec.js
```

---

# 🟦 2. Filter Tests Using `test.only`

```js
test.only('runs this test only', async ({ page }) => {
  // test
});
```

Runs only this test → good for debugging.

---

# 🟦 3. Tag Tests Using `@tags`

Add a tag in the title:

```js
test('@smoke user can log in', async ({ page }) => {});
```

Run only smoke tests:

```bash
npx playwright test --grep @smoke
```

Run all tests *except* smoke tests:

```bash
npx playwright test --grep-invert @smoke
```

---

# 🟦 4. Tag a Whole Group

```js
test.describe('@regression Login Flow', () => {
  test('valid login', async () => {});
  test('invalid login', async () => {});
});
```

Run group:

```bash
npx playwright test --grep @regression
```

---

# 🟦 5. Filter by Title Text

Run all tests containing “dashboard”:

```bash
npx playwright test --grep "dashboard"
```

---

# 🟦 6. Combine Patterns & Tags (Optional)

```bash
npx playwright test tests/dashboard --grep @smoke
```

---

## 📌 Takeaway

You can target tests using:

✔ File names
✔ Folder patterns
✔ Tags
✔ Titles
✔ `test.only` for focused debugging

This is extremely helpful for real-world automation.