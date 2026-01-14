# 📘 **Day 04 — Lesson 1: `playwright_config_basics.md`**

## ✅ Goal

Understand how to use the Playwright configuration file (`playwright.config.js`) to control timeouts, retries, browsers, and more.

---

# 🟦 What Is the Playwright Config?

When you installed Playwright, it created a file:

```
playwright.config.js
```

This file lets you define how all tests should run.

---

# 🟦 Basic Example of a Config

```js
// playwright.config.js
const { defineConfig } = require('@playwright/test');

module.exports = defineConfig({
  timeout: 30000,
  retries: 1,
  use: {
    headless: true,
  }
});
```

---

# 🟦 Understanding the Common Settings

## ✔ **Global Timeout (timeout)**

How long each test is allowed to run.

```js
timeout: 30000, // 30 seconds
```

If a test takes too long, Playwright stops and marks it failed.

---

## ✔ **Retries (retries)**

How many times Playwright retries a failed test.

```js
retries: 2
```

Useful for:

* Slow apps
* Flaky environments
* CI pipelines

---

## ✔ **Browser Settings (`use`)**

```js
use: {
  headless: true,
  viewport: { width: 1280, height: 720 }
}
```

These settings apply to *all* tests.

---

# 🟦 Add Browsers (Optional, but Good Practice)

```js
projects: [
  { name: 'chromium', use: { browserName: 'chromium' } },
  { name: 'firefox', use: { browserName: 'firefox' } },
  { name: 'webkit', use: { browserName: 'webkit' } }
]
```

Each project = test run on a different browser.

---

# 🟦 Full Beginner-Friendly Config

```js
// playwright.config.js
const { defineConfig } = require('@playwright/test');

module.exports = defineConfig({
  timeout: 30000,       // Each test has 30s timeout
  retries: 1,           // Retry failing tests once
  reporter: 'html',     // Generate HTML reports
  use: {
    headless: true,     // Run tests in headless mode
    viewport: { width: 1280, height: 720 }
  },
  projects: [
    { name: 'chromium', use: { browserName: 'chromium' } }
  ]
});
```

---

## 📌 Takeaway

The config lets you control:

* Timeouts
* Retries
* Browser behavior
* Reporting
* Browser projects

You’ll update it more as tests grow.