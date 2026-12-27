# BUG-08: Typing in Last Name changes First Name at checkout

- **Severity:** High
- **Priority:** High
- **Requirement:** REQ-06
- **Test case:** TC-35
- **Date found:** 27 December 2026
- **Environment:** Google Chrome on desktop

## Steps to reproduce
1. Open https://www.saucedemo.com and log in with problem_user / secret_sauce.
2. Add Sauce Labs Backpack to the cart, open the cart and click Checkout.
3. Type "Test" in First Name.
4. Type "User" in Last Name.
5. Type "1234" in Zip/Postal Code and click Continue.

## Expected result
Each field keeps what was typed and the order summary opens.

## Actual result
Text typed in Last Name appears in First Name and replaces what was there. Last Name stays empty, so "Error: Last Name is required" is shown and checkout cannot be completed.

## Screenshot
![alt text](<Screenshot 2026-12-27 191730.png>)