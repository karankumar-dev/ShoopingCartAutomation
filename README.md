# Shopping Cart Automation Testing with Selenium IDE

## Project objective

This college project uses the **Selenium IDE Chrome extension** to record and replay browser tests for the SauceDemo shopping-cart website. The deliverable is the native Selenium IDE project file `ShoppingCartAutomation.side`, together with this guide and the test-case record. It does not use Selenium WebDriver, Java, TestNG, or Maven.

## Tools

- Visual Studio Code, for storing and editing the project files
- Google Chrome
- Selenium IDE Chrome extension
- SauceDemo: <https://www.saucedemo.com/>

The active workspace used for these files is `D:\ShoopingCartAutomation`. The requested `D:\ShoppingCartAutomation` folder was not present.

## Install Selenium IDE in Chrome

1. Open Google Chrome and go to the [Chrome Web Store](https://chromewebstore.google.com/).
2. Search for **Selenium IDE**. Confirm the extension is the Selenium IDE published by Selenium.
3. Select **Add to Chrome**, then confirm **Add extension**.
4. Open Chrome's **Extensions** menu (the puzzle-piece icon) and pin Selenium IDE for easy access.
5. Select the Selenium IDE icon to launch it.

## Create and save the project

The project is provided as `ShoppingCartAutomation.side` in this workspace. To create or re-create it in Selenium IDE:

1. Launch Selenium IDE and choose **Open an existing project** if opening this file, or **Create a new project** to start from scratch.
2. Name a new project `ShoppingCartAutomation`.
3. Set the base URL to `https://www.saucedemo.com/`.
4. Save/export the project as `ShoppingCartAutomation.side` in this workspace.
5. To open the supplied project, use Selenium IDE's open-project control and select `ShoppingCartAutomation.side`.

The project contains one suite, **Shopping Cart Automation Suite**, with 12 independent test cases. Each test starts by opening the base URL, and login-dependent cases sign in with `standard_user` / `secret_sauce`.

## Test scenarios

| Test ID | Scenario |
| --- | --- |
| TC01 | Valid login |
| TC02 | Invalid login |
| TC03 | Locked-out user login |
| TC04 | Product listing verification |
| TC05 | Product price sorting (low-to-high and high-to-low) |
| TC06 | Add products to the shopping cart |
| TC07 | Verify cart item count |
| TC08 | Remove a product from the cart |
| TC09 | Continue shopping from the cart |
| TC10 | Checkout form validation (required first name, last name, and postal code) |
| TC11 | Successful checkout |
| TC12 | Logout |

Detailed steps, expected results, and unexecuted result fields are in [TEST-CASES.md](./TEST-CASES.md).

## Create, record, save, and replay tests in Selenium IDE

1. Open the project in Selenium IDE. To make a test, use **Add new test** and give it a meaningful name such as `TC01 - Valid login`.
2. To record a flow, select **Record**, switch to the SauceDemo browser tab, and perform the actions in order. Return to Selenium IDE and stop recording.
3. Review the generated commands. Prefer stable selectors such as `id=user-name` and `id=login-button`; add assertions at the important outcomes. The supplied project already uses commands such as `open`, `type`, `click`, `select`, `assert text`, `assert element present`, and `assert element not present`.
4. Use the test editor's **+** control to add or edit commands when needed. Enter the command, target, and value in their respective fields.
5. Use **Save project** (or the IDE's project save/export control) to save the `.side` file. Keep the file in this workspace so it remains alongside the documentation.
6. Select an individual test and use **Run current test**, or select **Shopping Cart Automation Suite** and use **Run all tests** to replay the suite.
7. Inspect the command results in Selenium IDE. Record the actual outcome and pass/fail status in `TEST-CASES.md` only after running the tests.

## Execute the supplied suite

1. Ensure Chrome has internet access and can open SauceDemo.
2. Open `ShoppingCartAutomation.side` in Selenium IDE.
3. Select **Shopping Cart Automation Suite**.
4. Select **Run all tests** and wait for the suite to finish. Avoid interacting with the browser while playback is in progress.
5. Review each test's command results. A test passes only when all its assertions pass; update the actual results and status in `TEST-CASES.md` from what Selenium IDE reports.

## Credentials and expected results

Use SauceDemo's public demo account:

- Standard account: `standard_user` / `secret_sauce`
- Locked account for the negative test: `locked_out_user` / `secret_sauce`

The valid login should open the Products page; invalid and locked-out logins should show their respective errors. Price sorting should put Sauce Labs Onesie ($7.99) first in ascending order and Sauce Labs Fleece Jacket ($49.99) first in descending order. Checkout should display “Thank you for your order!” when successful.

## Capture screenshots for college submission

1. Run a test or the suite and leave Selenium IDE's results visible.
2. Capture the IDE result panel with the test name and pass/fail status visible. For a significant flow, also capture the SauceDemo page showing the resulting state.
3. On Windows, press **Win+Shift+S**, select the area to capture, then save the snip as a PNG (for example, in a `screenshots` folder in this project).
4. Use clear filenames such as `TC01-valid-login.png` and `suite-results.png`. Do not include passwords or unrelated personal information in screenshots.
5. Update the test-case document with the actual status observed in the run; do not mark an unexecuted test as passed.

## Current execution status

The `.side` file and documentation have been prepared, but the browser tests have **not** been executed in Selenium IDE in this environment. Test results are therefore marked **Not Run** until you run them in Chrome.
