# Test Plan

## 1. Introduction

This document describes the testing plan for the Library Management System web application. The testing process was conducted to evaluate the application's functionality and identify potential software defects.

## 2. Testing Objectives

The objectives of this testing project are:

- To verify that the main application features work as expected.
- To identify defects in the handling of invalid input.
- To perform unit testing and automation testing to evaluate the main application workflows.
- To collect user feedback and compare it with the technical testing results.

## 3. Scope of Testing

### 3.1 Features Included

The testing process covers the following application features:

| Feature | Description |
|---|---|
| Add Books | Add new books by entering the title and author. |
| Add Users | Register new users by entering their name and user type. |
| Borrow Book | Process book borrowing using User ID and Book ID. |
| Return Book | Process book returns using User ID and Book ID. |
| Books Table | Display book information and borrowing status. |
| Users Table | Display registered user information. |

### 3.2 Features Excluded

The testing project does not include:

- Performance and load testing.
- Security testing.

## 4. Testing Strategy and Methodology

The project uses several testing techniques:

### 4.1 Black-box Testing

Manual testing was conducted using Google Chrome to verify application functionality based on input and expected output.

**Testing Output:** 9 test cases (BB-01 to BB-09), including screenshots.

### 4.2 White-box Testing

Unit testing was performed using Python's unittest module to examine application logic, branches, and Flask routes.

**Testing Output:** 23 unit tests.

### 4.3 Automation Testing

End-to-end testing was conducted using Selenium WebDriver with Google Chrome to test the application's main workflows.

**Testing Output:** 2 automated test cases.

### 4.4 User Testing

A questionnaire using a 1–5 rating scale was included in the testing plan to collect user evaluations and comments.

## 5. Testing Environment

| Component | Description |
|---|---|
| Operating System | Windows |
| Programming Environment | Python with virtual environment (.venv) |
| Framework | Flask |
| Database | SQLite |
| Application Address | 127.0.0.1:5000 |
| Browser | Google Chrome |
| Unit Testing Tool | Python unittest |
| Automation Testing Tool | Selenium WebDriver |
| Testing Period | December 9–10, 2026 |

## 6. Testing Criteria

### 6.1 Test Status

- **Pass:** The actual result matches the expected result.
- **Fail:** The actual result differs from the expected result.
- **Not Executed:** The test case has not been performed.

### 6.2 Bug Severity

- **High:** A major function fails or data is damaged.
- **Medium:** The function works but accepts or produces invalid data.
- **Low:** A minor or cosmetic issue occurs.

## 7. Testing Results Overview

The testing activities produced the following results:

| Testing Method | Total Tests | Passed | Failed | Not Executed |
|---|---:|---:|---:|---:|
| Black-box Testing | 9 | 6 | 1 | 2 |
| White-box Testing | 23 | 23 | 0 | 0 |
| Automation Testing | 2 | 2 | 0 | 0 |

## 8. Conclusion

The testing plan provides a structured approach to evaluating the Library Management System. Multiple testing techniques were used to examine application functionality, internal logic, and end-to-end workflows.

The combination of manual testing, unit testing, and automation testing helped identify defects and evaluate the overall quality of the application.
