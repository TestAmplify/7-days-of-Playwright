# 📘 **Day 07 — Lesson 1: `project_setup_and_test_scenarios.md`**

## ✅ Goal

Set up a small end-to-end test project and define simple test scenarios for a mini automation project.

---

# 🟦 1. Mini Project Overview

We will test the **TodoMVC Playwright Demo App**:

👉 [https://demo.playwright.dev/todomvc](https://demo.playwright.dev/todomvc)

You will:

✔ Use a **Page Object**
✔ Write **3 end-to-end tests**
✔ Run everything as a full suite

This simulates real-world automation work.

---

# 🟦 2. Create Project Folders

```
tests/
  e2e/
page-objects/
  TodoPage.js
```

---

# 🟦 3. Install Dependencies (If Not Installed Yet)

```bash
npm install -D @playwright/test
npx playwright install
```

---

# 🟦 4. Create Test Scenarios

We will automate the most common TodoMVC flows.

---

## 🟧 **Scenario 1 — Add Todos**

**Steps:**

1. Open the app
2. Add 2 todos
3. Verify both appear

---

## 🟧 **Scenario 2 — Complete a Todo**

**Steps:**

1. Add a todo
2. Mark it complete
3. Verify it is crossed out

---

## 🟧 **Scenario 3 — Delete a Todo**

**Steps:**

1. Add a todo
2. Hover to reveal delete button
3. Delete the todo
4. Verify it is removed

---

# 🟦 5. Keep This Project Beginner-Friendly

We are focusing on:

✔ Clear Page Objects
✔ Simple locators
✔ Clean assertions
✔ Easy-to-read tests

No advanced patterns. No abstractions.
Just real testing.

---

## 📌 Takeaway

You’ve planned a small, realistic test suite.
Next, we will write the tests using Page Objects.