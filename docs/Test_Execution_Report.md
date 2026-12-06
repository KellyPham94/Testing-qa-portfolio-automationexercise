# Test Execution Report

- **Application:** AutomationExercise.
- **Module:** Auth (Signup/login).
- **Test cases:** [TC_AUTH.md](test_cases/TC_AUTH.md).
- **Cycle:** 1.
- **Environment:** Chrome(Version 158.0.8127.108), Windows, https://automationexercise.com
- **Executed by:** Kelly Pham
- **Executed date:** 2026-12-06

---

## 1. Summary
 | Module | Total | Pass | Fail | Blocked | Not Run |
 |---|---:|---:|---:|---:|---:|
 | Auth | 9 | 9 | 0 | 0 | 0 |
 | **Total** | 9 | 9 | 0 | 0 | 0 |



---

## 2. Detailed Execution Results

| ID | Title                                                               | Priority | Status   | Actual Result                                                             | Defect ID | Evidence                                         |
|:----------------|:--------------------------------------------------------------------|:---------|:---------|:--------------------------------------------------------------------------|:----------|:-------------------------------------------------|
| **TC_AUTH_001** | Successful User Registration (Signup)                               | High     | **Pass** | Account created, user is navigated to dashboard after click "continue".   | -         | [[TC_AUTH_001.jpg](screenshots/TC_AUTH_001.jpg)] |
| **TC_AUTH_002** | Register account with existing user (Negative Test)                 | Medium   | **Pass** | An error message displays: *"Email Address already exist"*                | -         | -                                                |
| **TC_AUTH_003** | Unsuccessful user registration (Name field is blank-Negative Test)  | Medium   | **Pass** | Displays an error message: *please fill out this field*.                  | -         | -                                                |
| **TC_AUTH_004** | Unsuccessful user registration (Email field is blank-Negative Test) | Medium   | **Pass** | Displays an error message: *"Please fill out this field"*.                | -         | -                                                |
| **TC_AUTH_005** | Successful User Login (Valid Credentials)                           | High     | **Pass** | User is navigated to the dashboard and 'logged in as username' is visible | -         | [[TC_AUTH_005.jpg](screenshots/TC_AUTH_005.jpg)] |
| **TC_AUTH_006** | Unsuccessful Login (using wrong password / Negative Test)           | Medium   | **Pass** | Displays an error message: *"Your email or password is incorrect!"*.      | -         | -                                                |
| **TC_AUTH_007** | Unsuccessful Login (Using wrong email address / Negative Test)      | Medium   | **Pass** | Displays an error message: *"Your email or password is incorrect!"*.      | -         | -                                                |
| **TC_AUTH_008** | Unsuccessful login (Email text box field is blank/Negative Test)    | Medium   | **Pass** | Displays un error message: *"Please fill out this field"*.                | -         | -                                                |
| **TC_AUTH_009** | Logout User successfully                                            | Medium   | **Pass** | User logout successfully and is navigated to the signup/login page.       | -         | [[TC_AUTH_009.jpg](screenshots/TC_AUTH_009.jpg)] |


---

## 3. Defects Found: 
 - No defects found in this cycle.

## 4. Observation/Note:
 - No observations in this cycle.

## 5. Next Steps:
   - Write and run test cases of Checkout module.

