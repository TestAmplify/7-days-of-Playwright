# 📘 **Day 07 — Lesson 2: `write_e2e_tests_with_page_objects.md`**

## ✅ Goal

Write the full end-to-end tests using a beginner-friendly Page Object.

---

# 🟦 1. Create the Page Object

File: `page-objects/TodoPage.js`

```js
class TodoPage {
  constructor(page) {
    this.page = page;
    this.todoInput = page.getByPlaceholder('What needs to be done?');
    this.todoItems = page.locator('.todo-list li');
  }

  async goto() {
    await this.page.goto('https://demo.playwright.dev/todomvc');
  }

  async addTodo(text) {
    await this.todoInput.fill(text);
    await this.todoInput.press('Enter');
  }

  async toggleTodo(index) {
    await this.todoItems.nth(index).locator('.toggle').check();
  }

  async deleteTodo(index) {
    const item = this.todoItems.nth(index);
    await item.hover();
    await item.locator('.destroy').click();
  }
}

module.exports = { TodoPage };
```

---

# 🟦 2. Write the End-to-End Tests

File: `tests/e2e/todo.spec.js`

```js
const { test, expect } = require('@playwright/test');
const { TodoPage } = require('../../page-objects/TodoPage');

test.describe('TodoMVC E2E Tests', () => {

  test('add todos', async ({ page }) => {
    const todo = new TodoPage(page);

    await todo.goto();
    await todo.addTodo('Buy milk');
    await todo.addTodo('Walk dog');

    await expect(todo.todoItems).toHaveCount(2);
  });

  test('complete a todo', async ({ page }) => {
    const todo = new TodoPage(page);

    await todo.goto();
    await todo.addTodo('Study Playwright');

    await todo.toggleTodo(0);

    await expect(todo.todoItems.first()).toHaveClass(/completed/);
  });

  test('delete a todo', async ({ page }) => {
    const todo = new TodoPage(page);

    await todo.goto();
    await todo.addTodo('Clean room');

    await todo.deleteTodo(0);

    await expect(todo.todoItems).toHaveCount(0);
  });

});
```

---

# 🟦 3. Why This Test Suite Is Beginner-Friendly

✔ Clear Page Object with few methods
✔ Stable locators
✔ Readable assertions
✔ Covers 3 real user flows
✔ No complex logic

This style is what you will also use in real companies.

---

## 📌 Takeaway

You now have a full, working, real-world E2E suite using Page Objects.