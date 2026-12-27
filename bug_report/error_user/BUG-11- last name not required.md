## BUG-11: Last Name cannot be typed, but checkout still continues
Severity: High
Priority: High
Requirement: REQ-06
Test case: TC-41, TC-42
Date found: 27 December 2026
Environment: Google Chrome on desktop

## Steps to reproduce
Open https://www.saucedemo.com and log in with error_user / secret_sauce.
Add Sauce Labs Backpack to the cart, open the cart and click Checkout.
Enter a first name, try to type a last name, enter a postal code and click Continue.

## Expected result
Last Name accepts text, and checkout is blocked while it is empty.

## Actual result
Nothing can be typed in Last Name, but Continue still opens the order summary.

## Screenshot
![alt text](BUG-11-screenshot-1.png)
![alt text](BUG-11-screenshot-2.png)