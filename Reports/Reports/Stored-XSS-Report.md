
# Stored XSS - Security Lab Report

## 1. Overview

Vulnerability: Stored Cross-Site Scripting

Platform: PortSwigger Web Security Academy

Environment: Authorized Training Lab

Status: Completed

## 2. Objective

To understand how stored user input
can create an XSS vulnerability.

## 3. Vulnerability Description

Stored XSS occurs when untrusted user input
is saved by an application and later displayed
to users without proper output encoding.

## 4. Testing Environment

- Platform: PortSwigger
- Browser: Firefox
- Testing: Authorized Training Lab

## 5. Observation

During the lab exercise, submitted content
remained visible after refreshing the page.

The exercise demonstrated the risk of
improperly handling stored user input.

## 6. Security Impact

Stored XSS may affect users who view
the vulnerable application content.

## 7. Recommended Fix

- Apply context-aware output encoding.
- Validate input appropriately.
- Sanitize HTML where necessary.
- Use Content Security Policy.
- Follow secure coding practices.

## 8. Final Result

Status: Lab Successfully Completed.

## 9. Learning Outcome

Learned the difference between Reflected XSS
and Stored XSS and their security implications.

## 10. Author

Vedant Joshi

GitHub:
https://github.com/vedantjoshi843/
