# 📘 **Day 01 — Lesson 2: `install_playwright_with_cli.md`**

## ✅ Goal

Install Playwright using the official CLI.

---

## 🟦 Step 1: Initialize a Node project

```bash
npm init -y
```

This creates a `package.json`.

---

## 🟦 Step 2: Install Playwright

```bash
npm install -D @playwright/test
```

---

## 🟦 Step 3: Install Browsers

Playwright includes browser binaries.

```bash
npx playwright install
```

---

## 🟦 Step 4: Verify Installation

```bash
npx playwright --version
```

You should see something like:

```
Version 1.xx.x
```

Done ✔️
Your Playwright test environment is now installed.