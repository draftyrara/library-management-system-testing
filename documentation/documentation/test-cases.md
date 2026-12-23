# Black-box Testing – Test Cases

## 1. Overview

This document contains the Black-box Testing scenarios conducted on the Library Management System web application.

A total of nine test cases were prepared to evaluate the main application features, including adding books, adding users, borrowing books, and returning books.

## 2. Test Case Summary

| Test Case ID | Feature | Test Type | Status |
|---|---|---|---|
| BB-01 | Add Books | Positive | Pass |
| BB-02 | Add Books | Negative | Pass |
| BB-03 | Add Users | Positive | Pass |
| BB-04 | Add Users | Negative / Boundary | Fail |
| BB-05 | Borrow Book | Positive | Pass |
| BB-06 | Borrow Book | Negative | Not Executed |
| BB-07 | Borrow Book | Negative | Not Executed |
| BB-08 | Return Book | Positive | Pass |
| BB-09 | Return Book | Negative | Pass |

## 3. Detailed Test Cases

### BB-01 – Add Books (Positive)

- **Input:** Title: "Atomic Habits"; Author: "James Clear".
- **Expected Result:** The new book appears in the Books table with Available status and "-" in Borrowed By.
- **Actual Result:** Book "Atomic Habits" appears with ID 14, Available status, and "-" in Borrowed By.
- **Status:** Pass.

### BB-02 – Add Books (Negative)

- **Input:** Leave the Title field empty and click Add.
- **Expected Result:** The system rejects the input and does not add empty data.
- **Actual Result:** The browser displays "Please fill out this field." No new book is added.
- **Status:** Pass.

### BB-03 – Add Users (Positive)

- **Input:** Name: "Budi"; Type: "Student".
- **Expected Result:** A new user appears in the Users table with a new ID.
- **Actual Result:** User Budi with Student type appears with ID 20.
- **Status:** Pass.

### BB-04 – Add Users (Negative / Boundary)

- **Input:** Name: "Budi"; Type: "Police".
- **Expected Result:** The system rejects an invalid user type outside Student or Teacher.
- **Actual Result:** The system accepts and saves user Budi with Type "Police" and ID 21.
- **Status:** Fail.
- **Finding:** BUG-01 – Invalid user type validation.

### BB-05 – Borrow Book (Positive)

- **Input:** User ID: 15; Book ID: 12.
- **Expected Result:** The book status changes to Borrowed and the borrower's name appears in the Borrowed By column.
- **Actual Result:** Book ID 12, "Rich Dad Poor Dad", changes to Borrowed and displays "Aniket" in Borrowed By.
- **Status:** Pass.

### BB-06 – Borrow Book (Negative)

- **Input:** User ID: 16; Book ID: 12, which already has Borrowed status.
- **Expected Result:** The system rejects the transaction and does not replace the existing borrower.
- **Actual Result:** Not recorded.
- **Status:** Not Executed.

### BB-07 – Borrow Book (Negative)

- **Input:** Enter a User ID or Book ID that does not exist in the table, such as 999.
- **Expected Result:** The system displays an error or rejects the transaction without damaging existing data.
- **Actual Result:** Not recorded.
- **Status:** Not Executed.

### BB-08 – Return Book (Positive)

- **Input:** User ID: 20; Book ID: 14.
- **Expected Result:** The book status changes to Available and Borrowed By changes to "-".
- **Actual Result:** Book ID 14, "Atomic Habits", changes to Available and Borrowed By displays "-".
- **Status:** Pass.

### BB-09 – Return Book (Negative)

- **Input:** User ID: 16; Book ID: 13, which already has Available status.
- **Expected Result:** The system rejects the transaction without changing the book status incorrectly.
- **Actual Result:** No data changes. Book ID 13 remains Available. However, the system does not display a warning message.
- **Status:** Pass.
- **Note:** The lack of a warning message was recorded separately as CATATAN-01.

## 4. Testing Results

| Result | Number of Test Cases |
|---|---:|
| Passed | 6 |
| Failed | 1 |
| Not Executed | 2 |
| **Total** | **9** |

## 5. Conclusion

The Black-box Testing process identified that most tested application scenarios worked as expected.

However, BB-04 revealed an input validation issue because the application accepted an invalid user type. Two additional negative test cases, BB-06 and BB-07, were prepared but had not been executed during the documented testing period.
