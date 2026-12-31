
# Reflected XSS - Security Lab Report

## 1. Overview

Vulnerability: Reflected Cross-Site Scripting (XSS)

Platform: PortSwigger Web Security Academy

Environment: Authorized Training Lab

Status: Completed

## 2. Objective

To understand how reflected user input
can create a Cross-Site Scripting vulnerability.

## 3. Vulnerability Description

Reflected XSS occurs when an application
includes untrusted user input in its response
without proper output encoding.

## 4. Testing Environment

- Platform: PortSwigger
- Browser: Firefox
- Testing Type: Authorized Lab Testing

## 5. Observation

During the authorized lab exercise,
the application reflected user-controlled
input in its response.

The lab demonstrated the security risk
of improper output handling.

## 6. Impact

Depending on the application context,
XSS may affect users and application security.

## 7. Recommended Fix

- Apply context-aware output encoding.
- Validate input where appropriate.
- Use a suitable Content Security Policy.
- Follow secure coding practices.

## 8. Final Result

Status: Lab Successfully Completed.

## 9. Learning Outcome

Learned the basic concept of Reflected XSS,
its security impact and prevention methods.

## 10. Author

Vedant Joshi

GitHub:
https://github.com/vedantjoshi843/


## Lab Evidence

### Reflected XSS
![Reflected XSS](../Screenshots/reflected-xss.jpg)

### Stored XSS
![Stored XSS](../Screenshots/stored-xss.jpg)

### SQL Injection UNION
![SQL Injection](../Screenshots/sql-injection-union.jpg)

