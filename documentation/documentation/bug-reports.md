# Bug Reports

## 1. Overview

This document describes the software defects identified during the testing process of the Library Management System application.

A total of three findings were documented through Black-box Testing, White-box Testing, and Selenium Automation Testing.

## 2. Bug Summary

| Bug ID | Bug Description | Severity | Status |
|---|---|---|---|
| BUG-01 | Invalid user type validation | Medium | Open |
| BUG-02 | SQLite database connection not properly closed | Low | Open |
| BUG-03 | Missing favicon resulting in 404 response | Low | Open |

## 3. Detailed Bug Reports

### BUG-01 – Invalid User Type Validation

**Severity:** Medium  
**Testing Method:** Black-box Testing  
**Related Test Case:** BB-04  
**Status:** Open

**Description:**

The application accepts invalid user type values outside the allowed options, Student and Teacher.

**Steps to Reproduce:**

1. Open the Library Management System application.
2. Navigate to the Add Users form.
3. Enter "Budi" in the Name field.
4. Enter "Police" in the Type field.
5. Click the Add User button.

**Expected Result:**

The system should reject user types other than Student or Teacher.

**Actual Result:**

The system accepts and saves user Budi with the user type "Police" and ID 21.

**Recommendation:**

Implement server-side validation to allow only Student and Teacher values. The Type field can also be changed into a dropdown selection.

---

### BUG-02 – SQLite Database Connection Not Properly Closed

**Severity:** Low  
**Testing Method:** White-box Testing  
**Related Test:** Unit Test Execution  
**Status:** Open

**Description:**

A ResourceWarning appeared during unit test execution because an SQLite database connection was not properly closed.

**Steps to Reproduce:**

1. Run the unit tests.
2. Observe the test execution output.
3. Check the warning related to the SQLite database connection.

**Expected Result:**

The database connection should be closed after it is used.

**Actual Result:**

The execution displayed a warning:

`ResourceWarning: unclosed database in <sqlite3.Connection ...>`

The unit tests still passed.

**Recommendation:**

Close database connections explicitly or use a context manager (`with`) when opening database connections. Further investigation is needed to determine whether the source is in the test code or application code.

---

### BUG-03 – Missing Favicon (404 Response)

**Severity:** Low  
**Testing Method:** Selenium Automation Testing  
**Related Test:** Selenium E2E Testing  
**Status:** Open

**Description:**

The application does not provide a favicon file when the browser requests `/favicon.ico`.

**Steps to Reproduce:**

1. Open the Library Management System application.
2. Observe the server log when the browser loads the main page.
3. Check the request for `/favicon.ico`.

**Expected Result:**

The favicon should be available, or the request should be handled without an error.

**Actual Result:**

The server log records the following response:

`GET /favicon.ico HTTP/1.1` – 404

**Recommendation:**

Add a favicon file to the application's static folder.

---

## 4. Additional Observation

### CATATAN-01 – No Feedback for Invalid Return Transaction

During test case BB-09, the system rejected an invalid book return transaction without displaying a warning or error message.

Although the book data remained unchanged and the test case passed, the user did not receive feedback explaining why the transaction was unsuccessful.

**Recommendation:**

Display a clear error message when an invalid borrowing or return transaction is rejected.

## 5. Conclusion

The testing process identified three software defects:

- One medium-severity issue related to invalid user type validation.
- Two low-severity issues related to SQLite database connection handling and the missing favicon.

All three findings were documented with reproduction steps, expected results, actual results, and recommendations for improvement.

The findings remained open in the original testing report.
