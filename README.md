# Authentication-and-security
JWT,XSS,CSRF



What is JWT (JSON Web Token)?

JWT is a compact, secure way to transmit information between client and server.

📦 Structure of JWT (3 parts)

xxxxx.yyyyy.zzzzz

1. Header
Contains metadata
Example:
{
  "alg": "HS256",
  "typ": "JWT"
}

2. Payload
Actual data (called claims)
Example:

{
  "userId": "123",
  "role": "admin"
}

⚠️ Not encrypted → just Base64 encoded → don’t store sensitive data

3. Signature
   
Ensures token is not tampered
Created using:
Header + Payload + Secret Key

🔄 Flow (How JWT works)
User logs in
Server generates JWT
Client stores it
Client sends it in every request

👉 Sent in headers:

Authorization: Bearer <token>

✅ Advantages:
Stateless (no session storage on server)
Scalable
Fast

🔐 Q11. Where to store JWT?
✅ Best Option → HTTP-only Cookies
Cannot be accessed via JavaScript
Safe from XSS attacks
❌ Avoid → localStorage / sessionStorage
Accessible via JS → vulnerable to XSS
🤔 Comparison
Storage	Safe from XSS	Safe from CSRF
localStorage	❌ No	✅ Yes
HTTP-only cookie	✅ Yes	❌ Needs protection

👉 So best practice:

Store in HTTP-only cookie
Use SameSite + CSRF token
🔐 Q12. What is XSS (Cross-Site Scripting)?

XSS is when an attacker injects malicious JavaScript into your app.

💣 Example
<input value="<script>alert('Hacked')</script>" />

If rendered → script runs in browser 😨

🧠 Types of XSS
Stored XSS (saved in DB)
Reflected XSS (via URL)
DOM-based XSS
🛡️ Prevention

✔ Sanitize inputs (backend + frontend)
✔ Escape HTML
✔ Avoid innerHTML
✔ Use frameworks (Angular, React auto-protect)
✔ Use Content Security Policy (CSP)

🔐 Q13. What is CSRF (Cross-Site Request Forgery)?

CSRF tricks a user into making unauthorized requests.

💣 Example

User logged into bank → attacker sends link:

<img src="https://bank.com/transfer?amount=1000" />

Browser automatically sends cookies → 💸 money transferred

🛡️ Prevention

✔ CSRF Tokens (random, server-validated)
✔ SameSite cookies (Strict / Lax)
✔ Check Origin / Referer headers

🔥 Interview Pro Tip

👉 One-liner difference:

XSS → attacker injects JS into your app
CSRF → attacker tricks user’s browser to send request
