# 📘 **Day 06 — Lesson 4: `using_html_reporter.md`**

## ✅ Goal

Generate and view HTML test reports in Playwright.

---

# 🟦 1. Enable HTML Reporting

Inside `playwright.config.js`:

```js
reporter: 'html',
```

Playwright will now build an HTML report after each run.

---

# 🟦 2. Run Tests (Reporter Auto-Generates)

```bash
npx playwright test
```

When complete, Playwright outputs:

```
To open last HTML report run:

npx playwright show-report
```

---

# 🟦 3. View the HTML Report

```bash
npx playwright show-report
```

This opens a full visual report including:

✔ Passed tests
✔ Failed tests
✔ Duration
✔ Fail messages
✔ Screenshots
✔ Attachments
✔ Slow tests
✔ Retries

---

# 🟦 4. Understand the Report Layout

### **Test List**

Shows test names and status.

### **Failure Detail Panel**

Shows:

* Assertion logs
* Errors
* Test steps
* Trace link if enabled

### **Attachments Panel**

Contains:

* Screenshots
* Videos (if enabled)
* Traces

---

# 🟦 5. Open a Specific Report Folder Manually

Reports live here:

```
playwright-report/
```

You can open:

```
playwright-report/index.html
```

in any browser.

---

# 🟦 6. Optional: Enable Screenshots

Add:

```js
use: {
  screenshot: 'only-on-failure'
}
```

Now screenshots appear inside reports.

---

## 📌 Takeaway

HTML reports give a clean summary of all results and help you quickly understand test failures.