# Test Execution Report

- **Application:** AutomationExercise.
- **Module:** Auth (Signup/login), Shopping Cart.
- **Test cases:** [TC_AUTH.md](test_cases/TC_AUTH.md), [TC_CART.md](test_cases/TC_CART.md) .
- **Cycle:** 1.
- **Environment:** Chrome(Version 158.0.8127.108), Windows, https://automationexercise.com
- **Executed by:** Kelly Pham
- **Executed date:** Auth (`2026-12-06`) | Cart (`2026-12-14`) 

---

## 1. Summary
 | Module    | Executed Date |  Total |   Pass |  Fail | Blocked | Not Run |
 |-----------|--------------:|-------:|-------:|------:|--------:|--------:|
 | Auth      |    2026-12-06 |      9 |      9 |     0 |       0 |       0 |
 | Cart      |    2026-12-14 |      5 |      5 |     0 |       0 |       0 |
 | **Total** |             - | **14** | **14** | **0** |   **0** |   **0** |



---

## 2. Detailed Execution Results

### Auth Module (Executed: 2026-12-06)

| ID              | Title                                                               | Priority | Status   | Actual Result                                                             | Defect ID | Evidence                                        |
|:----------------|:--------------------------------------------------------------------|:---------|:---------|:--------------------------------------------------------------------------|:----------|:------------------------------------------------|
| **TC_AUTH_001** | Successful User Registration (Signup)                               | High     | **Pass** | Account created, user is navigated to dashboard after click "continue".   | -         | ![TC_AUTH_001.jpg](screenshots/TC_AUTH_001.jpg) |
| **TC_AUTH_002** | Register account with existing user (Negative Test)                 | Medium   | **Pass** | An error message displays: *"Email Address already exist"*                | -         | -                                               |
| **TC_AUTH_003** | Unsuccessful user registration (Name field is blank-Negative Test)  | Medium   | **Pass** | Displays an error message: *please fill out this field*.                  | -         | -                                               |
| **TC_AUTH_004** | Unsuccessful user registration (Email field is blank-Negative Test) | Medium   | **Pass** | Displays an error message: *"Please fill out this field"*.                | -         | -                                               |
| **TC_AUTH_005** | Successful User Login (Valid Credentials)                           | High     | **Pass** | User is navigated to the dashboard and 'logged in as username' is visible | -         | ![TC_AUTH_005.jpg](screenshots/TC_AUTH_005.jpg) |
| **TC_AUTH_006** | Unsuccessful Login (using wrong password / Negative Test)           | Medium   | **Pass** | Displays an error message: *"Your email or password is incorrect!"*.      | -         | -                                               |
| **TC_AUTH_007** | Unsuccessful Login (Using wrong email address / Negative Test)      | Medium   | **Pass** | Displays an error message: *"Your email or password is incorrect!"*.      | -         | -                                               |
| **TC_AUTH_008** | Unsuccessful login (Email text box field is blank/Negative Test)    | Medium   | **Pass** | Displays un error message: *"Please fill out this field"*.                | -         | -                                               |
| **TC_AUTH_009** | Logout User successfully                                            | Medium   | **Pass** | User logout successfully and is navigated to the signup/login page.       | -         | ![TC_AUTH_009.jpg](screenshots/TC_AUTH_009.jpg) |

---

### Cart Module (Executed: 2026-12-14)

| ID              | Title                                                      | Priority | Status   | Actual Result                                                                                                               | Defect ID | Evidence                                             |
|:----------------|:-----------------------------------------------------------|:---------|:---------|:----------------------------------------------------------------------------------------------------------------------------|:----------|:-----------------------------------------------------|
| **TC_CART_001** | Add a single item to the cart                              | High     | **Pass** | The added item is displayed in the cart table and the name, unit price, and quantity displays accurately.                   | -         | ![TC_CART_001.jpg](screenshots/TC_CART_001.jpg)      |
| **TC_CART_002** | Add multiple items to the cart and verify the total price  | High     | **Pass** | All the added items are displayed in the cart table with their item names, prices, and quantities. Total amount is correct. | -         | ![TC_CART_002.jpg](screenshots/TC_CART_002.jpg)      |
| **TC_CART_003** | Remove an item from the cart and verify the total price    | High     | **Pass** | The selected item is remove from the cart table. Total amount is updated.                                                   | -         | ![TC_CART_003.jpg](screenshots/TC_CART_003.jpg)      |
| **TC_CART_004** | Remove the last remaining item and verify empty cart state | Medium   | **Pass** | The item is removed from the cart table. The empty cart message and the link to Product page are displayed.                 | -         | ![TC_CART_004.jpg](screenshots/TC_CART_004.jpg)      |
| **TC_CART_005** | Verify cart persistence after page reload or navigation    | Medium   | **Pass** | Added product(s), quantities, and prices remain intact after reload and navigation.                                         | -         |                                                      |



## 3. Defects Found: 
 - No defects found in this cycle.

## 4. Observation/Note:
 - About Cart Module: Order total summary (Total Amount) is displayed ont the Checkout/Order Review page after clicking 'Proceed to checkout', and the cart items persist properly across page reload.


## 5. Next Steps:
   - Write and run test cases of Checkout module.

