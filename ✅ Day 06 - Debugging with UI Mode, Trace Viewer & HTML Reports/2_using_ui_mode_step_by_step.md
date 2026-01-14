# 📘 **Day 06 — Lesson 2: `using_ui_mode_step_by_step.md`**

## ✅ Goal

Learn Playwright **UI Mode**, the most beginner-friendly way to run and debug tests.

---

# 🟦 1. Launch UI Mode

Run:

```bash
npx playwright test --ui
```

This opens a full interface for:
✔ Running tests
✔ Seeing results
✔ Debugging
✔ Viewing errors
✔ Inspecting steps

---

# 🟦 2. Explore the UI Mode Panels

UI Mode shows:

### ✔ Test List

All tests organized by file.

### ✔ Test Runner

Run individual tests or the whole suite.

### ✔ Step Viewer

Shows each interaction step-by-step.

### ✔ Locator Highlighting

Click a step → highlights that element in the browser.

### ✔ Visual History

Screenshots and actions recorded.

---

# 🟦 3. Running a Test Step-by-Step

Click a test → **Run**.

Then:

* Hover over steps
* Replay steps
* Inspect UI interactions
* View element locators

UI Mode is *the easiest way* for beginners to understand what tests are doing.

---

# 🟦 4. Editing a Test Live

Change your test file → UI Mode auto-refreshes → re-run with one click.

---

# 🟦 5. Record From UI Mode (Optional)

UI Mode includes a built-in **Codegen** panel:

* Click “Record”
* Interact with the website
* UI Mode generates steps live

---

# 🟦 Why UI Mode Matters

UI mode turns Playwright from a code tool into a **visual tool**.

✔ No need to run terminal commands
✔ No guessing what happened
✔ Test failure steps are clear
✔ Easy to rerun individual tests

---

## 📌 Takeaway

UI Mode = Playwright’s “Beginner Command Center.”

Turn it on anytime you're debugging.