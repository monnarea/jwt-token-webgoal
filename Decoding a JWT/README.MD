WebGoat Write-up: JWT Tokens
## Decoding a JWT
## Root cause
The token in this lesson is signed but not encrypted. Its header and claims are only Base64URL-encoded, so anyone holding the token can read the username, roles and other claims without knowing the secret. The mistake in a real application would be treating those claims as hidden. The signature (HS256) protects against changes, not against reading.
Evidence
![Screenshot 1](../images/img-1.png)


## Evidence
The given token decoded in jwt.io. The highlighted claim shows user_name is user.
![Screenshot 2](../images/img-2.png)

user submitted to WebGoat, which replies that the assignment is complete (both highlighted).
![Screenshot 3](../images/img-3.png)

## Why the payload works
1.  A JWT has three parts separated by dots: header.payload.signature.
2.  I copied the given token into jwt.io, which Base64URL-decodes the first two parts. No secret or key was entered.
3.  The header shows "alg": "HS256".
4.  The payload shows authorities (ROLE_ADMIN, ROLE_USER), client_id, exp, jti, scope (read, write) and "user_name": "user".
5.  The assignment asks for the user inside the token, so I submitted user in the Username field. It is sent as the parameter jwt-encode-user.
6.  The server checks that this value equals user and marks the assignment as solved.
The token's exp value (1607099608) is a date in December 2020, so it has expired. This does not stop decoding, because reading a token involves no validity check.

## Impact
An attacker who gets hold of a real token (for example from logs, an intercepted request, or script access to browser storage) can read the account name, roles, client ID and permissions inside it. That shows which tokens belong to privileged accounts and helps plan further attacks. If the token is still valid, it could also be replayed to act as that user. Decoding alone does not let the attacker change the claims on a server that verifies the signature properly.

## Prevention
Do not put personal or sensitive information in JWT claims, and encrypt the token if such data must be included. Protect the token itself by sending it only over HTTPS, preferably in a cookie marked HttpOnly and Secure, with CSRF protection.
