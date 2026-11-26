# Shopping Cart Automation Test Cases

**Project:** ShoppingCartAutomation  
**Target:** <https://www.saucedemo.com/>  
**Execution tool:** Selenium IDE Chrome extension  
**Result note:** Tests have not been run in Selenium IDE from this workspace. Record actual results and change status only after executing each case.

| Test ID | Test case | Steps | Expected result | Actual result | Status |
| --- | --- | --- | --- | --- | --- |
| TC01 | Valid login | Open SauceDemo; enter `standard_user` / `secret_sauce`; click Login. | Products page is displayed. | Not run. | Not Run |
| TC02 | Invalid login | Open SauceDemo; enter `standard_user` / `wrong_password`; click Login. | Error says the username and password do not match; products are not displayed. | Not run. | Not Run |
| TC03 | Locked-out user login | Open SauceDemo; enter `locked_out_user` / `secret_sauce`; click Login. | Locked-out error is displayed; products are not displayed. | Not run. | Not Run |
| TC04 | Product listing verification | Log in as `standard_user`; inspect the Products page. | Products title and at least one inventory item are present. | Not run. | Not Run |
| TC05 | Product price sorting | Log in; choose price low-to-high, then high-to-low. | First product is Sauce Labs Onesie ($7.99) ascending and Sauce Labs Fleece Jacket ($49.99) descending. | Not run. | Not Run |
| TC06 | Add products to cart | Log in; add Sauce Labs Backpack and Sauce Labs Bike Light; open the cart. | Both selected products appear in the cart. | Not run. | Not Run |
| TC07 | Verify cart item count | Log in; add Backpack and Bike Light. | Cart badge displays `2`. | Not run. | Not Run |
| TC08 | Remove products from cart | Log in; add Backpack; open cart; remove it. | Cart item and cart count badge are absent. | Not run. | Not Run |
| TC09 | Continue shopping | Log in; add Backpack; open cart; select Continue Shopping. | Products page is displayed again. | Not run. | Not Run |
| TC10 | Checkout form validation | Log in; add Backpack; open cart and checkout; submit empty form, then submit with first name only, then with first and last name. | Required-field errors appear in sequence for First Name, Last Name, and Postal Code. | Not run. | Not Run |
| TC11 | Successful checkout | Log in; add Backpack; open cart; checkout with first name, last name, and postal code; continue and finish. | Checkout completes and “Thank you for your order!” is displayed. | Not run. | Not Run |
| TC12 | Logout | Log in; open the menu; select Logout. | Login button is displayed and inventory is no longer present. | Not run. | Not Run |

## Execution record

After running a case in Selenium IDE, replace its **Actual result** with the observed result and set **Status** to **Pass** or **Fail** based on the IDE command results. Add the run date and any failure details here if required by your college:

- Run date: Not run
- Browser / version: Not recorded
- Notes: The test suite has not yet been executed in Selenium IDE.
