SSDLC Security Project – README
Project Overview
This project demonstrates the application of Secure Software Development Life Cycle (SSDLC)
principles on a vulnerable Node.js / Express application. The goal is to identify, exploit,
analyze, and fix security vulnerabilities using both Dynamic and Static testing techniques.
Team Members
- Omar Talal Talaat (2305007)
- Mohamed Ahmed (2305052)
- Ahmed Wessam (2305034)
Technologies & Tools
- Node.js / Express
- OWASP ZAP (DAST)
- Postman (Manual Testing)
- Semgrep (SAST)
- Sequelize ORM
Phase 0 – Setup
Clone the repository and run the vulnerable application locally.
Phase A – Dynamic Application Security Testing (DAST)
Automated testing was performed using OWASP ZAP.
Identified vulnerabilities included:
- Missing Content Security Policy (CSP)
- Missing Anti-Clickjacking Header
- Cookie without HttpOnly flag
- X-Powered-By Information Disclosure
Manual testing using Postman identified:
- SQL Injection
- Cross-Site Scripting (XSS)
- Insecure Direct Object Reference (IDOR)
- Broken Access Control
Phase B – Static Application Security Testing (SAST)
Semgrep was used to scan the source code using JavaScript and Node.js rule sets.
Detected issues included:
- SQL Injection
- XSS
- Insecure JWT handling
- Path Traversal
- Open Redirect
- Insecure Cookies
Custom Semgrep rules were written for:
- SQL Injection
- XSS
- IDOR
- JWT vulnerabilities
Phase C – Fixes & Mitigations
- Parameterized queries replaced vulnerable SQL code
- User input escaped to prevent XSS and SSTI
- Authorization checks added to prevent IDOR and access control issues
- Secure HTTP headers added (CSP, X-Frame-Options)
- Cookies secured with HttpOnly and SameSite flags
- X-Powered-By header removed
Results
After applying fixes, Semgrep and OWASP ZAP scans showed a significant reduction
in security findings, confirming the effectiveness of the applied mitigations.
Conclusion
Combining DAST and SAST provides comprehensive security coverage.
The project demonstrates how early detection and proper fixes significantly
improve application security
