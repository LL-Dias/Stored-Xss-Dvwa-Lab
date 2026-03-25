# Web Exploitation Lab — Stored XSS (DVWA)

## Overview
This project demonstrates the exploitation of a Stored Cross-Site Scripting (XSS) vulnerability in a deliberately vulnerable web application.

The objective was to simulate a real-world attack scenario where malicious JavaScript code is injected and permanently stored by the application, leading to automatic execution whenever the affected page is accessed.

---

## Lab Environment

- Attacker Machine: Kali Linux
- Target Machine: Metasploitable2
- Application: DVWA (Damn Vulnerable Web Application)
- Virtualization: VirtualBox
- Network: Host-Only Adapter

---

## Tools Used

- Web Browser (Firefox)
- DVWA
- Kali Linux
- VirtualBox

---

## Application Access

The DVWA application was accessed via:
# Web Exploitation Lab — Stored XSS (DVWA)

---

## Lab Environment

- Attacker Machine: Kali Linux
- Target Machine: Metasploitable2
- Application: DVWA (Damn Vulnerable Web Application)
- Virtualization: VirtualBox
- Network: Host-Only Adapter

---

## Tools Used

- Web Browser (Firefox)
- DVWA
- Kali Linux
- VirtualBox

---

## Application Access

The DVWA application was accessed via:
```http
http://<TARGET_IP>/dvwa
```

---


Default credentials:

- Username: admin
- Password: password

Security level:

- Low

---

## Vulnerability: Stored XSS

Stored Cross-Site Scripting occurs when user input is stored by the application without proper sanitization or encoding.

This allows an attacker to inject malicious scripts that are permanently saved and executed in the browser of any user who accesses the affected page.

---

## Testing Input Behavior

A normal message was submitted to observe standard application behavior:

```html
hello
```
![normal-input.png](https://github.com/user-attachments/assets/02932339-dcf2-4347-8652-a60aadc38d61)

---

## Exploitation

A malicious payload was injected into the message field:
```html
<script>alert('Stored XSS')</script>
```

---

## Proof of Concept (PoC)

After submitting the payload, the script was stored by the application.
When the page was reloaded, the JavaScript code executed automatically, confirming that the input was stored and rendered without proper sanitization or output encoding
![xss-execution.png](https://github.com/user-attachments/assets/c94b01b9-1e89-43c2-9464-ca2780ebf18a)

---

## Impact

An attacker could:
- Execute arbitrary JavaScript in multiple users' browsers
- Steal session cookies
- Perform actions on behalf of authenticated users
- Launch persistent attacks against all visitors

---

## Mitigation
- Validate and sanitize all user inputs
- Implement proper output encoding
- Use Content Security Policy (CSP)
- Store and render user input safely

---

## Conclusion

This lab demonstrates how stored user input can lead to persistent client-side vulnerabilities.
Stored XSS is more severe than reflected XSS, as it does not require user interaction after the initial injection, making it a powerful attack vector in real-world applications.
