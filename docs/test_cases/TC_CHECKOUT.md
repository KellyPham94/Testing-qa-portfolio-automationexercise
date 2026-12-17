# Test Cases: Registered User Checkout Flow

## 1. Module Overview
- **Feature:** E-commerce Checkout & Payment Process (Registered User)
- **Target Application:** [Automation Exercise](https://automationexercise.com)
- **Objective:** Verify that a registered user can successfully add products to the cart, complete the checkout process, submit payment details, and place an order successfully.



## 2. Test Cases List

### TC_CHECKOUT_001: Complete checkout and payment as a logged-in user.
- **Priority:** High (Critical / Smoke Test)
- **Pre-conditions:** 
  - User has an active account and is logged in `https://automationexercise.com`.
  - At least one product is added to the cart and the user is on the Cart page
- **Test Data:**
  - Email: softwaretest@gmail.com
  - password: ngocpham94
  - Card details: 
    - Name: Amanda Pham
    - Card's number: 1234567812345678
    - Date: 09/2027
    - CVC: 123
- **Test Steps:**
  1. Verify that the added product is displayed in the cart table (item name, quantity, and price).
  2. Click on "Proceed To Checkout".
  3. Review the Address Details and Order Review sections.
  4. Enter a description/comment (optional).
  5. Click on "Place Order".
  6. Enter valid payment details on the payment page.
  7. Click on "Pay and Confirm Order".
- **Expected Result:** 
  - System successfully processes the payment.
  - Order confirmation message (`ORDER PLACED!`) is displayed.
  - Options to "Download Invoice" and "Continue" are available.

---

### TC_CHECKOUT_002: Complete checkout and payment after registering during checkout as a guest.
- **Priority:** High.
- **Pre-condition:**
  - User is not logged in and is on the cart page.
  - At least one product is added to the cart.
- **Test Data:**
  - Signup details: Name, a new email, valid password, and required account/address fields.
  - Card details: 
    - Name: Amanda Pham
    - Card's number: 1234567812345678
    - Date: 09/2027
    - CVC: 123
- **Test Steps:**
  1. Verify that the added item is displayed in the cart table (item name, quantity, and price).
  2. Click on "Proceed To Checkout".
  3. Click on "Signup/login".
  4. Fill in signup details,the account information, address information. 
  5. Click on "Create Account". 
  6. Verify 'ACCOUNT CREATED!' and click 'Continue' button. 
  7. Verify ' Logged in as username' is displayed at the top.
  8. Click on "Cart" menu item in the top navigation bar to view  the cart table. 
  9. Click on "Proceed To Checkout" button. 
  10. Review the Address Details and Order Review. 
  11. Enter a description/comment (optional). 
  12. Click on "Place Order". 
  13. Enter valid Payment Details on the payment page. 
  14. Click on "Pay and Confirm Order".
- **Expected Result:**
  - Payment is processed successful.
  - Order confirmation message (`ORDER PLACED!`) is displayed.
  - Options to "Download Invoice" and "Continue" are available.

___

### TC_CHECKOUT_003: Verify payment validation when a required card field is left blank.
- **Priority:** High.
- **Pre-condition:**
  - User is logged in and has at least one item in cart.
  - User is on Cart page.
- **Test Data:**
  - | Dataset | Name on card | Card Number      | CVC       | Expiration | Missing Field |
    |:--------|:-------------|:-----------------|:----------|:-----------|:--------------| 
    | Case 1  | *(blank)*    | 1234567812345678 | 123       | 09/2027    | Name on card  |
    | Case 2  | Amanda Pham  | *(blank)*        | 123       | 09/2027    | Card Number   |
    | Case 3  | Amanda Pham  | 1234567812345678 | *(blank)* | 09/2027    | CVC           |
    | Case 4  | Amanda Pham  | 1234567812345678 | 123       | *(blank)*  | Expiration    |
    | Case 5  | *(blank)*    | *(blank)*        | *(blank)* | *(blank)*  | *(blank)*     |
     
- **Test Steps:**
  1. Click on the 'Proceed to checkout' button.
  2. Review the address and order details, then click on **'place order'**.
  3. On the Payment page, enter the card details according to **Case 1**.
  4. Click on **'pay and confirm order'**.
  5. Repeat steps 3-4 independently for **Case 2, Case 3, Case 4, and Case 5**.
- **Expected Result:**
  - For each case, system displays the validation message : `Please fill out this field`.
  - Payment is not processed and the user remains on the Payment page.

___

### TC_CHECKOUT_004: Verify checkout behavior when the cart is empty.
- **Priority:** Medium
- **Pre-condition:**
  - User is logged in and on the home page.
- **Test Data:**
  - Zero item in cart.
- **Test Steps:**
  1. Click on the **Cart** button on the top of the navigation bar.
  2. Observe the Cart stage and available checkout actions/messages.
- **Expected Result:**
  - The "Proceed to checkout" button is invisible.
  - Cart displays an empty cart message and a click `Here` option to return to the **Products** page.

---

### TC_CHECKOUT_005 Verify cart is cleared after placing an order successfully.
- **Priority:** Medium
- **Pre-condition:**
  - Order has just been completed with `'ORDER PLACED!'` displayed on the Payment page.
- **Test Data:**
  - A completed order from a valid checkout flow.
- **Test Steps:**
  1. Click on **Continue**.
  2. Click on **Cart** on top of the navigation bar on the home page, then inspect the cart content.
- **Expected Result:**
  - The previous purchased items are no longer present in cart after order completion.
  - Cart displays an empty cart message and a click `Here` option to return to the **Products** page.

---

### TC_CHECKOUT_006: Verify order comment is accepted before placing order.
- **Priority:** Low
- **Pre-condition:** 
  - User is logged in, has at least one item in cart, and is on the Checkout page.
- **Test Data:**
  - Comment text: `I would like to get the package before Christmas! Thanks`
- **Test Steps:**
  1. Enter the comment text into the comment textarea on the Checkout page.
  2. Click on **Place Order**.
- **Expected Result:**
  - System accepts the comment and navigate to the Payment page without errors.

---

### TC_CHECKOUT_007: Verify Downloading and validating the invoice after placing an order.
- **Priority:** Medium.
- **Pre-condition:**
  - User is logged in, and just has completed an order with `'ORDER PLACED` on the Payment Done page.
- **Test Data:**
  - A completed order details (Customer name, Total amount).
- **Test Steps:**
  1. Click on **Invoice** button on the Payment Done page.
  2. Check the browser's default **Downloads** folder for the downloaded invoice file.
  3. Open the downloaded file (`invoice.txt`) and inspect its contents.
- **Expected Result:**
  - The invoice file is downloaded successfully.
  - The file content accurately displays the customer's name and the total purchase amount matching the placed order.
  
