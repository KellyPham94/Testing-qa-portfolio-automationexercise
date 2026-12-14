# Shopping Cart Test Cases

### TC_CART_001: Add a single item to the cart.
- **Priority:** High.
- **Pre-condition:**
  - Browser is launched and user is on `https://automationexercise.com` home page.
- **Test Data:**
  - 1 product item from the Products/Home page.
- **Test Steps:**
  1. Hover over a product item and click on **Add to Cart**.
  2. Click on **View cart** in the modal popup (or navigate via **Cart** in the top navigation bar).
- **Expected Result:**
  - The added item is displayed in the cart table.
  - Item name, unit price, quantity (`1`), and total price are displayed accurately.
  
---

### TC_CART_002: Add multiple items to the cart and verify the total price.
- **Priority:** High.
- **Pre-condition:**
  - User has a valid account and is logged in to `https://automationexercise.com`.
  - Shopping cart is empty.
- **Test Data:**
  - At least 3 distinct product items from the Products/Home page.
  - Account details:
    - `email`: softwaretest@gmail.com
    - `password`: ngocpham94
- **Test Steps:**
  1. Hover over the first  product item and click on **Add to Cart**, then click **Continue Shopping**.
  2. Hover over the second product item and click on **Add to Cart**, then click **Continue Shopping**.
  3. Hover over the third  product item and click on **Add to Cart**, then click **View cart** in the modal popup (or navigate via **Cart** in the top navigation bar).
  4. Verify that the added items are displayed in the cart table with their item names, unit prices, and quantities.
  5. Click on **Proceed to checkout** to view the order summary.
- **Expected Result:**
  - All the added items are displayed in the cart table with their item names, prices, and quantities.
  - On the Checkout page, the **Total Amount** matches the sum of all 3 added items.
 
---

### TC_CART_003: Remove an item from the cart and verify the total price.
- **Priority:** High.
- **Pre-condition:**
  - User has a valid account and is logged in to `https://automationexercise.com`.
  - User is on Cart page with at least 2 items already in the cart.
- **Test Data:**
  - At least 2 distinct product items in the cart (one item to remove, remaining item(s) to verify).
  - Account details:
    - `email`: softwaretest@gmail.com
    - `password`: ngocpham94
- **Test Steps:**
  1. Locate a product item row in the cart table and click the remove (`X`) button on the right side of that item.
  2. Verify that the item is removed in the cart table and the remaining item(s) are still visible.
  3. Click on **Proceed to checkout** to view the updated order review summary.
- **Expected Result:**
  - The selected item is remove from the cart table.
  - Remaining item(s) remain visible in the cart.
  - The total price in the Checkout page updates accurately.

---

### TC_CART_004: Remove the last remaining item and verify empty cart state.
- **Priority:** Medium.
- **Pre-condition:**
  - User is on the Cart page with exactly 1 item in the cart.
- **Test Data:**
  - One item currently in the cart.
- **Test Steps:**
  1. Click the remove (`X`) button on the right side of the item.
- **Expected Result:**
  - The item is removed from the cart table.
  - Cart displays an empty cart message and a click `Here` option to return to the **Products** page. 

---

### TC_CART_005: Verify cart persistence after page reload or navigation.
- **Priority;** Medium.
- **Pre-condition:** 
  - Browser is launched and user is on `https://automationexercise.com` home page.
- **Test Data:**
  - At least one item added to the cart.
- **Test Steps:**
  1. Add at least one product to the cart.
  2. Click on the **View cart** in the modal popup (or on the **Cart** button on the navigation bar).
  3. Reload/refresh the Cart page.
  4. Navigate to another page (e.g., **Product**), then return to the **Cart** page.
- **Expected Result:**
  - Added product(s), quantities, and prices remain intact after reload and navigation.

