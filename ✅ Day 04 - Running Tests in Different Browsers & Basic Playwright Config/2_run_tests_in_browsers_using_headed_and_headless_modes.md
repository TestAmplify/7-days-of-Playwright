# 📘 **Day 04 — Lesson 2: `run_tests_in_browsers_using_headed_and_headless_modes.md`**

## ✅ Goal

Learn to run tests in different browsers and switch between headed/headless modes.

---

# 🟦 Running Tests in Different Browsers

Playwright includes **3 browsers**:

* Chromium
* Firefox
* WebKit

Run tests in a specific browser:

```bash
npx playwright test --project=chromium
```

```bash
npx playwright test --project=firefox
```

```bash
npx playwright test --project=webkit
```

---

# 🟦 Enable Browsers Inside Config

```js
projects: [
  { name: 'chromium', use: { browserName: 'chromium' } },
  { name: 'firefox',  use: { browserName: 'firefox' } },
  { name: 'webkit',   use: { browserName: 'webkit' } },
]
```

Then run:

```bash
npx playwright test
```

Playwright will run your suite **in all browsers**.

---

# 🟦 Headed vs Headless

## ✔ Headless (default)

Runs without opening the browser window.

```js
use: { headless: true }
```

## ✔ Headed (opens the browser UI)

Great for debugging:

```bash
npx playwright test --headed
```

Or set in config:

```js
use: { headless: false }
```

---

# 🟦 Run a Single Test File in Headed Mode

```bash
npx playwright test tests/example.spec.js --headed
```

---

# 🟦 Run Tests Slower (Useful For Learning)

```bash
npx playwright test --headed --slow-mo=500
```

This makes the browser pause 500ms after each action.

---

## 📌 Takeaway

You now know how to run Playwright tests in:

✔ Any browser
✔ Headed mode
✔ Headless mode
✔ Slow-motion debugging mode