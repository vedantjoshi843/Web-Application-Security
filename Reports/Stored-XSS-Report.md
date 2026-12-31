
# Stored XSS - Security Lab Report

## 1. Overview

- Vulnerability: Stored Cross-Site Scripting
- Platform: PortSwigger Web Security Academy
- Environment: Authorized Training Lab
- Status: Completed

## 2. Objective

To understand how stored user input
can create an XSS vulnerability.

## 3. Vulnerability Description

Stored XSS happens when an application
stores untrusted input and later displays
it without proper output encoding.

## 4. Testing Environment

- Browser: Firefox
- Platform: PortSwigger
- Testing: Authorized Lab

## 5. Observation

Submitted comment remained visible
after refreshing the page.

The lab demonstrated improper handling
of stored user input.

## 6. Security Impact

Stored XSS can affect users viewing
the vulnerable application content.

## 7. Recommended Fix

- Apply context-aware output encoding.
- Validate user input appropriately.
- Sanitize HTML where necessary.
- Use Content Security Policy.

## 8. Evidence

See the lab screenshot in the repository.

## 9. Final Result

Lab Successfully Completed.

## 10. Author

Vedant Joshi
GitHub: https://github.com/vedantjoshi843/

## Stored XSS Evidence

![Stored XSS](./stored%20xss.jpg)
