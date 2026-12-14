# Test Cases: User Authentication (Signup & Login)

## 1. Module Overview
- **Feature:** User Authentication & Account Management
- **Target Application:** [Automation Exercise](https://automationexercise.com)
- **Objective:** Verify that users can successfully register a new account and log into the system with valid credentials, while properly handling invalid inputs.

---

## 2. Test Cases List

### TC_AUTH_001: Successful User Registration (Signup)
- **Priority:** High (Smoke Test)
- **Pre-conditions:** 
  - User is on the Home Page (`https://automationexercise.com`).
  - User is not logged in.
- **Test Steps:**
  1. Click on the "Signup / Login" menu item in the top navigation bar.
  2. Enter valid Name and unique Email address in the "New User Signup!" section.
  3. Click the "Signup" button.
  4. Verify navigation to the account information page (`ENTER ACCOUNT INFORMATION`).
  5. Fill in all mandatory fields (Password, Date of Birth, First Name, Last Name, Address, Country, State, City, Zipcode, Mobile Number).
  6. Click the "Create Account" button.
- **Expected Result:** 
  - System successfully creates the account.
  - Displays the `ACCOUNT CREATED!` success message and a "Continue" button.
  - Top navigation shows "Logged in as [Username]".

---

### TC_AUTH_002: Register account with existing user (Negative Test)
- **Priority:** Medium
- **Pre-conditions:** User is on login page (`/login`)
- **Test Data:** 
  - email: softwaretest@gmail.com
  - name: Amanda Pham
- **Test Steps:**
  1. Enter the registered name (Amanda Pham) into the name textbox field under the New User Signup section.
  2. Enter the registered email into the email textbox field under the New User Signup section.
  3. Click the Signup button.
- **Expected Result:**
  -Displays an error message: *"Email Address already exist"*.
  -User remains on the Signup page (`/signup`).

---

### TC_AUTH_003: Unsuccessful user registration (Name field is blank-Negative Test)
- **Priority:** Medium
- **Pre-condition:** User is on the login page
- **Test Steps:**
  1. Leave the name field blank.
  2. Enter an email address into the Email text box field.
  3. Click on Signup button.
- **Expected Result:**
  - Displays an error message: *"Please fill out this field"*.
  - User remains on the signup/login page.
  
---

### TC_AUTH_004: Unsuccessful user registration (Email field is blank-Negative Test)
- **Priority:** Medium
- **Pre-condition:** User is on the login page
- **Test Steps:**
  1. Enter a name into the Name text box field.
  2. Leave the Email text box field blank.
  3. Click on Signup button.
- **Expected Result:**
  - Displays an error message: *"Please fill out this field"*.
  - User remains on the Signup/login page.

---

### TC_AUTH_005: Successful user login (valid credentials)
- **Priority:** High (Smoke Test)
- **Pre-conditions:** 
  - An active user account already exists in the system.
  - User is on the login page (`/login`).
- **Test Data:** 
  - email: softwaretest@gmail.com
  - Password: ngocpham94
- **Test Steps:**
  1. Enter a registered Email address in the "Login to your account" section.
  2. Enter the correct Password.
  3. Click the "Login" button.
  4. Verify that 'Logged in as username'(Amanda Pham) is visible.
- **Expected Result:** 
  - User is successfully authenticated.
  - Redirected to the home page or account dashboard.
  - Top navigation displays "Logged in as [Username]".

---

### TC_AUTH_006: Unsuccessful login (using wrong password / negative test)
- **Priority:** Medium
- **Pre-conditions:** User is on the Login page (`/login`).
- **Test Data:** 
  - email: softwaretest@gmail.com
- **Test Steps:**
  1. Enter a registered Email address into the Email field under the Login section.
  2. Enter a wrong password into the Password field.
  3. Click the "Login" button.
- **Expected Result:** 
  - System denies access.
  - Displays an error message: *"Your email or password is incorrect!"*.
  - User remains on the login page.

---

### TC_AUTH_007: Unsuccessful login (using wrong email address / negative test)
- **Priority:** Medium
- **Pre-condition:** User is on the Signup/login page
- **Test Steps:**
  1. Enter a new/unregistered email into the Email text box field under the Login section.
  2. Enter a correct password into the Password textbox field.
  3. Click the "login" button.
- **Expected Result:**
  - System denies access.
  - Displays an error message: *"Your email or password is incorrect!"*.
  - User remains on the login page.

---

### TC_AUTH_008: Unsuccessful login (Email text box field is blank/negative test)
- **Priority:** Medium
- **Pre-condition:** The user is on the Signup/login page.
- **Test Steps:**
  1. Leave the Email textbox field under the Login section blank.
  2. Enter a wrong/correct password into the Password textbox field.
  3. Click on the login button.
- **Expected Result:**
  - System denies access.
  - Displays an error message: *"Please fill out this field"*.
  - User remains on the Signup/login page.

---

### TC_AUTH_009: Logout user successfully
- **Priority:** Medium
- **Pre-condition:** user is on the Signup/login page.
- **Test Data:** 
  - email: softwaretest@gmail.com
  - Password: ngocpham94
- **Test Steps:**
  1. Enter a registered email into the Email textbox field under the Login section.
  2. Enter a correct password into the Password textbox field.
  3. Click on login button.
  4. Verify that 'Logged in as username'(Amanda Pham) is visible.
  5. Click on the Logout button.
  6. Verify that the user is navigated to the Signup/login page.
- **Expected Result:**
  - User logout successfully.
  - User is navigated to the Signup/login page.

---









  

