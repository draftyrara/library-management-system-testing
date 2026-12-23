# Testing Results

## 1. Overview

This document presents the results of the software testing activities performed on the Library Management System web application.

Three testing approaches were conducted: Black-box Testing, White-box Testing, and Selenium Automation Testing.

The testing activities were carried out on December 9–10, 2026.

## 2. Black-box Testing Results

Black-box Testing was performed to evaluate the application's functionality based on predefined test cases, input data, and expected outputs.

| Test Result | Total |
|---|---:|
| Passed | 6 |
| Failed | 1 |
| Not Executed | 2 |
| **Total** | **9** |

### Findings

- **Passed:** Six test cases worked according to their expected results.
- **Failed:** One test case failed because the system accepted an invalid user type value.
- **Not Executed:** Two test cases were not executed during the testing process.

The failed test case was BB-04, which identified an input validation issue in the Add Users feature.

## 3. White-box Testing Results

White-box Testing was conducted using Python's unittest framework to examine the application's internal logic and functionality.

| Test Result | Total |
|---|---:|
| Passed | 23 |
| Failed | 0 |
| **Total** | **23** |

All 23 unit tests passed successfully.

However, a ResourceWarning related to an unclosed SQLite database connection was observed during testing. This issue was documented separately as BUG-02.

## 4. Selenium Automation Testing Results

End-to-end automation testing was performed using Selenium WebDriver and Google Chrome.

| Test Result | Total |
|---|---:|
| Passed | 2 |
| Failed | 0 |
| **Total** | **2** |

Both automated tests passed successfully.

During execution, a 404 response for the `/favicon.ico` resource was observed in the server log. This finding was documented as BUG-03.

## 5. Summary of Testing Results

| Testing Method | Total Tests | Passed | Failed | Not Executed |
|---|---:|---:|---:|---:|
| Black-box Testing | 9 | 6 | 1 | 2 |
| White-box Testing | 23 | 23 | 0 | 0 |
| Selenium Automation | 2 | 2 | 0 | 0 |
| **Total** | **34** | **31** | **1** | **2** |

## 6. Overall Analysis

The testing results indicate that most of the tested application functions operated according to their expected behavior.

However, several findings require further improvement:

1. The Add Users feature needs stronger input validation to prevent invalid user types.
2. SQLite database connections should be properly closed to avoid resource warnings.
3. The application should include a favicon to prevent unnecessary 404 responses.

Two Black-box test cases were not executed, so their expected behavior has not been verified.

## 7. Conclusion

The testing activities provided an overview of the Library Management System's functionality and identified several areas for improvement.

The combination of Black-box Testing, White-box Testing, and Selenium Automation Testing helped evaluate the application from different perspectives.

The documented findings can be used as a reference for future maintenance and software quality improvements.
