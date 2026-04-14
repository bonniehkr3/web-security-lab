
# Web Application Security Lab

![DVWA](https://img.shields.io/badge/DVWA-Labs-red?logo=php&logoColor=white)

A practical lab report demonstrating the exploitation of critical web vulnerabilities: **SQL Injection** and **Cross-Site Scripting (XSS)** using the Damn Vulnerable Web Application (DVWA).

## 🎯 Objective
To understand the impact of input validation failures and how attackers can manipulate backend databases and client-side browsers to steal data or execute malicious code.

## 🛠️ Lab Environment
- **Platform:** Localhost (XAMPP Stack)
- **Target Application:** DVWA (Damn Vulnerable Web App)
- **Security Level:** Low (No protections applied)

---

## Vulnerability 1: SQL Injection (SQLi)

### The Concept
SQL Injection occurs when untrusted user input is sent directly to a database query without sanitization. This allows the attacker to alter the logic of the SQL statement.

### The Attack
I targeted the User ID field with the payload:
```sql
1' OR '1'='1
```

### Explanation
*   The application constructs a query like: `SELECT first_name, last_name FROM users WHERE user_id = '$id'`
*   By entering `' OR '1'='1`, the query becomes: `SELECT ... WHERE user_id = '1' OR '1'='1'`
*   Since `'1'='1'` is always true, the database returns **all rows** instead of just one.

### Proof of Concept
![SQL Injection Proof](sqli_attack.png)

---

## Vulnerability 2: Cross-Site Scripting (Reflected XSS)

### The Concept
Reflected XSS occurs when an application accepts user input and immediately displays it back on the page without encoding it. This allows malicious JavaScript to run in the victim's browser.

### The Attack
I injected a JavaScript payload into the Name field:
```html
<script>alert('HACKED')</script>
```

### Explanation
The server reflected the input directly into the HTML source code. The browser interpreted `<script>` tags as executable code rather than text, triggering an alert box.

### Proof of Concept
![XSS Proof](xss_attack.png)

---

## 🚧 Remediation
How to fix these vulnerabilities:
1.  **SQLi:** Use **Prepared Statements** (Parameterized Queries) instead of concatenating strings.
2.  **XSS:** Implement **Output Encoding** (convert special characters like `<` and `>` into HTML entities) and validate input on the server side.

## 👨‍💻 Author
Lab performed by Bonniehkr3
