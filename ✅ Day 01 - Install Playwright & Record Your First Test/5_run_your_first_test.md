# 📘 **Day 01 — Lesson 5: `run_your_first_test.md`**

## ✅ Goal

Run your first Playwright test + understand what happens.

---

## 🟦 Run All Tests

```bash
npx playwright test
```

---

## 🟦 Run a Single Test File

```bash
npx playwright test tests/day1-first-test.spec.js
```

---

## 🟦 Expected Output

You should see:

```
Running 1 test using 1 worker
✔ My first recorded Playwright test (2.1s)
```

✔ A results summary
✔ A suggestion to view the HTML report

---

## 🟦 View Playwright HTML Report

```bash
npx playwright show-report
```

This opens a browser with:

* Test duration
* Screenshots
* Steps
* Attachments

---

## 🟦 Understanding the Auto-Created Structure

Playwright creates:

```
playwright.config.js
tests/
  example.spec.js
```

You can delete the example test and keep your own.

---

## 🟦 Success

You’ve:

* Installed everything
* Generated your first script
* Saved it
* Ran your first real test

Day 1 complete. 🎉