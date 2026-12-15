**Playwright** is an open-source browser automation and end-to-end (E2E) testing framework developed by Microsoft. It allows developers and software testers to automate web browsers, test web applications, simulate real user interactions, and verify that websites work correctly.

Imagine you have developed an e-commerce website.

A user should be able to:

1. Open the website.
2. Log in using an email and password.
3. Search for a product.
4. Add the product to the shopping cart.
5. Complete the checkout process.
6. Receive an order confirmation.

Normally, a human tester performs these actions manually.

With Playwright, you can write a program that performs these steps automatically. Playwright controls a browser programmatically.

## Browser Support

One of Playwright's biggest advantages is cross-browser testing.

It supports three major browser engines.

1. **Chromium**: Used by Google Chrome, Microsoft Edge, and other Chromium-based browsers.
2. **Firefox**: Allows you to test web applications using Mozilla Firefox's browser engine.

3. **WebKit**: Tests applications using the browser engine associated with Apple Safari.

This is important because a website may work perfectly in Chrome but have problems in Firefox or Safari.

Playwright helps identify these differences automatically.

## Playwright architecture

Understanding the architecture helps you understand how Playwright works internally.

The basic architecture consists of:

1. **Test Runner:** Executes test cases and manages test results.
2. **Browser:** Launches Chromium, Firefox, or WebKit.
3. **Browser Context:** Provides an isolated browser session.
4. **Page:** Represents an individual browser tab.
5. **Locator:** Identifies elements on the page.
6. **Assertions:** Verify whether the application behaves as expected.

### Browser

The browser instance that Playwright launches.

```ts
const browser = await chromium.launch();
```

### Browser Context

An isolated browsing session. Multiple contexts can use separate cookies, local storage, and sessions.

```ts
const context = await browser.newContext();
```

### Page

Represents a browser tab.

```ts
const page = await context.newPage();
```

### Locator

Identifies a particular element on the page.

```ts
const loginButton = page.getByRole('button', {
    name: 'Login'
});
```

### Assertion

Checks whether the expected result is achieved.

```ts
await expect(loginButton).toBeVisible();
```

## Main features of Playwright

Let's examine its most important features.

### Browser automation

Playwright can automatically control browser activities.

Examples:

- Open websites.
- Click buttons.
- Enter text.
- Select dropdown options.
- Scroll pages.
- Upload files.
- Download files.
- Navigate between pages.
- Handle browser dialogs.

```ts
const { chromium } = require('playwright');

(async () => {
    const browser = await chromium.launch();
    const page = await browser.newPage();

    await page.goto('https://example.com/login');

    await page.locator('#username').fill('admin');

    await page.locator('#password').fill('password123');

    await page.locator('button[type="submit"]').click();

    await browser.close();
})();
```

This program:

- Launches a Chromium browser.
- Opens a new browser page.
- Visits a website.

This example automatically fills in login credentials and clicks the login button.

### End-to-End Testing (E2E)

End-to-end testing checks whether an entire application workflow works correctly.

For example, in an online banking application:

- Login.
- View account balance.
- Transfer money.
- Verify transaction history.
- Logout.

Playwright can automate the complete workflow and verify expected results.

```ts
const { test, expect } = require('@playwright/test');

test('Homepage should load successfully', async ({ page }) => {

    await page.goto('https://example.com');

    await expect(page).toHaveTitle(/Example Domain/);

});
```

Here:

- `test()` defines a test case.
- `page` represents a browser page.
- `goto()` opens the website.
- `expect()` verifies the expected result.
- `toHaveTitle()` checks the page title.

### Auto-waiting

This is one of Playwright's most useful features.

Suppose you click a login button, but the website takes three seconds to process the login.

Traditional automation scripts may fail if they try to interact with elements before they are ready.

Playwright automatically waits for certain conditions before performing actions.

```ts
await page.locator('#login-button').click();
```

Playwright waits for the element to become actionable before clicking it.

It checks conditions such as:

- Element is visible.
- Element is stable.
- Element is enabled.
- Element can receive pointer events.

This reduces flaky tests (tests that pass or fail inconsistently).

### Locators

Locators are used to identify elements on a webpage.

Common locator methods include:

| Locator              | Purpose                               |
| -------------------- | ------------------------------------- |
| `getByRole()`        | Finds elements by accessible role     |
| `getByText()`        | Finds elements using text             |
| `getByLabel()`       | Finds form elements using labels      |
| `getByPlaceholder()` | Finds elements using placeholder text |
| `locator()`          | Uses CSS or XPath selectors           |
| `getByTestId()`      | Finds elements using test IDs         |

Example:

```ts
await page.getByRole('button', {
    name: 'Login'
}).click();

await page.getByPlaceholder('Enter email')
    .fill('test@gmail.com');

await page.getByText('Welcome').isVisible();
```

Using accessible roles and labels is generally preferable because it makes tests more representative of how users interact with websites.

### Screenshots and video recording

Playwright can capture screenshots and videos during test execution.

```ts
await page.screenshot({
    path: 'homepage.png',
    fullPage: true
});
```

This captures the entire webpage.

You can also configure automatic screenshots and video recording in your Playwright test configuration.

These features are useful for:

- Debugging test failures.
- Documenting UI defects.
- Comparing application interfaces.
- Maintaining testing evidence.

### Network interception

Playwright can monitor, modify, or mock network requests.

```ts
await page.route('**/api/users', async route => {

    await route.fulfill({
        status: 200,
        contentType: 'application/json',
        body: JSON.stringify([
            { id: 1, name: 'John' },
            { id: 2, name: 'David' }
        ])
    });

});
```

This intercepts requests matching the API pattern and returns mock user data.

It is especially useful when:

- Backend services are unavailable.
- You want predictable test data.
- You need to simulate API errors.
- You want to test slow network conditions.

### Parallel testing

Playwright can execute multiple tests simultaneously.

For example, instead of running 100 tests sequentially, it can distribute them across multiple workers.

Benefits include:

- Faster test execution.
- Better CI/CD performance.
- Reduced overall testing time.

Parallel execution requires attention to test isolation so that tests do not interfere with shared data or accounts.

## Playwright vs Selenium vs Cypress

These are three popular browser automation frameworks.

| Feature                  | Playwright               | Selenium                                    | Cypress                               |
| ------------------------ | ------------------------ | ------------------------------------------- | ------------------------------------- |
| Cross-browser testing    | Yes                      | Yes                                         | Yes, with browser support limitations |
| Auto-waiting             | Built in                 | Requires explicit waits or other strategies | Built in                              |
| Parallel execution       | Yes                      | Usually configured separately               | Supported                             |
| API testing              | Yes                      | Requires additional libraries               | Yes                                   |
| Multiple tabs            | Yes                      | Yes                                         | More limited                          |
| Language support         | JS, TS, Python, Java, C# | Multiple languages                          | Primarily JavaScript/TypeScript       |
| Mobile browser emulation | Yes                      | Via additional setup                        | Limited compared with Playwright      |
| Network interception     | Yes                      | Requires additional tools                   | Yes                                   |

**Which should you choose?**

- Playwright: Excellent for modern web application testing and cross-browser automation.
- Selenium: Useful for established enterprise automation environments and broad language/ecosystem support.
- Cypress: Useful for frontend developers who want an integrated JavaScript testing experience.

## Language Support

Playwright supports several programming languages.

| Language   | Package / Library    |
| ---------- | -------------------- |
| JavaScript | Playwright           |
| TypeScript | Playwright           |
| Python     | Playwright           |
| Java       | Playwright           |
| C#         | Microsoft.Playwright |

JavaScript and TypeScript are particularly common when using the official Playwright Test runner.

Python is also popular for automation and testing workflows.

## Installation

**Install Playwright**

```bash
npm install -D playwright@latest @playwright/test
```

The installation wizard helps you configure:

- JavaScript or TypeScript.
- Test directory.
- GitHub Actions workflow.
- Browser installation.

**Install browsers**

If required:

```bash
npx playwright install chromium
```

**Configure Playwright**

```ts
const { defineConfig } = require('@playwright/test');

module.exports = defineConfig({
    testDir: './tests',
    testMatch: '**/*.spec.js',
    testIgnore: [],
    // reporter: 'list'
    reporter: 'html'
});
```

**Run tests**

```bash
npx playwright test
```

**To see the browser**

```bash
npx playwright test --headed
```

**View the test report**

```bash
npx playwright show-report
```

## Advanced Playwright concepts

Once you understand the basics, these are important topics to learn:

1. **Fixtures:** Reusable test setup and teardown mechanisms.
2. **Page Object Model (POM):** Organizing page interactions into reusable classes.
3. **Authentication State:** Reusing login sessions across tests.
4. **Test Hooks:** `beforeEach`, `afterEach`, `beforeAll`, and `afterAll`.
5. **API Testing:** Sending HTTP requests and validating responses.
6. **Visual Testing:** Comparing screenshots to identify UI differences.
7. **Trace Viewer:** Investigating test execution step by step.
8. **CI/CD Integration:** Running automated tests through GitHub Actions, Jenkins, or other CI systems.
9. **Sharding:** Distributing test suites across multiple machines.
10. **Mobile Emulation:** Simulating different mobile devices, screen sizes, and browser settings.
