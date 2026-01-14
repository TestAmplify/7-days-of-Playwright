# 📘 **Day 06 — Lesson 1: `using_debug_mode_and_common_debugging_tips.md`**

## ✅ Goal

Learn how to debug Playwright tests using debug mode and simple debugging tricks.

---

# 🟦 1. Run Tests in Debug Mode

Debug mode pauses your tests, opens the browser, and shows detailed logs.

Run:

```bash
npx playwright test --debug
```

This opens:

* A headed browser
* Playwright Inspector
* Execution timeline
* Step-by-step controls

Perfect for beginners.

---

# 🟦 2. Add `test.pause()` Inside a Test

You can freeze execution at a specific line:

```js
test('debug test', async ({ page }) => {
  await page.goto('https://example.com');

  await test.pause(); // ⏸ Pauses here

  await page.click('text=Next');
});
```

This launches:

* Interactive inspector
* Browser with live control
* Ability to step through actions

---

# 🟦 3. Use `console.log()` for Quick Checks

Example:

```js
console.log(await page.url());
```

Useful for:

* Checking values
* Printing text
* Validating selectors

---

# 🟦 4. Use Headed Mode for Visibility

```bash
npx playwright test --headed
```

This shows the browser so you can visually follow actions.

---

# 🟦 5. Slow Down the Test

```bash
npx playwright test --headed --slow-mo=500
```

This adds a 500ms delay after each action.
Great for beginners learning flow.

---

# 🟦 6. Check Your Locators Manually

Use DevTools selector testing:

```js
await page.locator('css=selector').highlight();
```

or inside Inspector.

---

# 🟦 7. Avoid Debugging with Waits

Do **not** use:

```js
await page.waitForTimeout(3000);
```

Bad practice. Slows tests.
Use **auto-waiting locators** instead.

---

## 📌 Takeaway

Playwright debugging =
**debug mode + pause + headed mode + slow-mo + logs**.