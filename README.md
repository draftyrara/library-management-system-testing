# Library Management System – Software Testing & QA

A software testing and quality assurance project focused on evaluating a Library Management System web application using Black-box Testing, White-box Testing, and Selenium Automation Testing.

## Project Overview

This project focuses on analyzing and testing the software quality of a Library Management System web application.

The main objective is to evaluate application functionality, identify potential defects, and ensure that the system operates according to its expected requirements.

**Project Type:** Academic Group Project  
**Category:** Software Testing & Quality Assurance  
**Testing Period:** December 9–10, 2026

## Application Features

- **Add Books:** Add new books with title and author information.
- **Add Users:** Register new library users.
- **Borrow Book:** Process book borrowing transactions.
- **Return Book:** Process book return transactions.
- **Books and Users Tables:** Display book and user information.

## Tools & Technologies

- Python
- Flask
- SQLite
- Google Chrome
- Python Unittest
- Selenium WebDriver

## Testing Methodologies

### 1. Black-box Testing

Manual testing was performed to evaluate application functionality based on input and expected output.

| Testing Results | Total |
|---|---:|
| Passed | 6 |
| Failed | 1 |
| Not Executed | 2 |
| **Total Test Cases** | **9** |

### 2. White-box Testing

Unit testing was conducted using Python's unittest module to examine application logic, branches, and routes.

| Testing Results | Total |
|---|---:|
| Passed | 23 |
| Failed | 0 |
| **Total Unit Tests** | **23** |

### 3. Automation Testing

End-to-end testing was performed using Selenium WebDriver with Google Chrome.

| Testing Results | Total |
|---|---:|
| Passed | 2 |
| Failed | 0 |
| **Total Automated Tests** | **2** |

## Bug Findings

Three findings were documented during the testing process.

| Bug ID | Description | Severity |
|---|---|---|
| BUG-01 | Invalid user type values were accepted by the system. | Medium |
| BUG-02 | SQLite database connection was not properly closed. | Low |
| BUG-03 | Missing favicon resulted in a 404 response. | Low |

All findings were documented with reproduction steps, expected results, actual results, and improvement recommendations.

## Testing Results Summary

The testing process demonstrated that most tested application functionalities worked as expected. However, manual testing identified an input validation issue that required further improvement.

Combining Black-box Testing, White-box Testing, and Automation Testing provided a broader evaluation of the application's quality and reliability.

## Project Documentation

Detailed testing documentation, test cases, screenshots, and bug reports are organized in the project repository.

## My Contribution

[Add your individual responsibilities and contributions to this group project.]

## Project Team

This project was completed as a group academic assignment.

## Conclusion

This project provided practical experience in software testing, test case design, test execution, automation testing, defect identification, and software quality analysis.
