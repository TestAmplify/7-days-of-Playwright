# 📘 **Day 01 — Lesson 3: `using_playwright_test_generator.md`**

## ✅ Goal

Use Playwright’s **Test Generator** to automatically record interactions.

This is the fastest way for beginners to get started.

---

## 🟦 Start the Test Generator

Run:

```bash
npx playwright codegen https://example.com
```

This opens two things:

1. A **browser window**
2. A **side panel** that generates Playwright code as you click

---

## 🟦 How It Works

* Every click → becomes a line of code
* Every input → auto-recorded
* Navigation is captured automatically

Example generated code:

```js
await page.goto('https://example.com');
await page.getByRole('link', { name: 'More information' }).click();
```

Don't worry about the details yet — the goal is *speed*.

---

## 🟦 Stop Recording

Just close the browser.
Playwright prints all recorded code to your terminal.

Copy & paste it into a test file later.

---

## 🟦 Tip

Use codegen for:

* Repetitive steps
* Learning selectors
* Speeding up test creation
* Seeing how Playwright interacts with elements