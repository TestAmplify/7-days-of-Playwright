# 📘 **Day 06 — Lesson 3: `generate_and_view_trace_files.md`**

## ✅ Goal

Learn to generate and view Playwright **trace files**, which let you replay the entire test after it fails.

---

# 🟦 1. Enable Trace Collection

Add this to your config:

```js
use: {
  trace: 'on-first-retry'
}
```

This means:

* First test run → no trace
* If it fails → retry + collect trace

Best practice for beginners.

---

# 🟦 Other Trace Options

```js
trace: 'on',            // Always record
trace: 'retain-on-failure', // Keep only failure traces
trace: 'off'            // Disable traces
```

---

# 🟦 2. Where Traces Are Saved

After running tests, Playwright stores traces here:

```
test-results/
  <test-name>/
    trace.zip
```

---

# 🟦 3. View a Trace File

Use:

```bash
npx playwright show-trace trace.zip
```

This opens a browser-based viewer.

---

# 🟦 4. What You See in Trace Viewer

Trace Viewer shows:

### ✔ Timeline

Every action in order.

### ✔ DOM Snapshot

Application UI at every step.

### ✔ Network Logs

Requests + responses.

### ✔ Play Steps

Click steps to replay.

### ✔ Console Logs

JavaScript logs.

---

# 🟦 5. Why Tracing Is Powerful for Beginners

Traces let you:

* See what the test did
* See what element failed
* Replay slow-motion test runs
* Inspect screenshots
* Catch invisible UI issues

This is your “black box recorder.”

---

## 📌 Takeaway

Trace Viewer is your best friend when a test fails.
It shows **exactly** what happened, step by step.