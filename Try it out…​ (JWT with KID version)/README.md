## 7. JWT Header Injection (`kid` / Base64 Manipulation) 

## Root cause
The server uses a user-controlled JWT header parameter (such as `kid`) or unvalidated header/payload fields when looking up the verification key or processing the token, enabling header manipulation to control key selection or bypass validation.
![lab](../images/img-31.png)

## Evidence
![success](../images/img-30.png)

![success](../images/img-32.png)

## Why my payload works
Base64-decoding the JWT header/payload, modifying the header/claim values (such as `kid` / signing parameters and claims), Base64-encoding the updated parts, and signing/submitting the crafted JWT causes the server to resolve or accept the token under the attacker-controlled header parameters.

## What I tried that failed
- Sending a token with mismatched Base64 encoding or an invalid/unmatched signature or wrong `kid`/header value fails token validation.
![fail](../images/img-33.png)
- Submitting before re-encoding/signing or fixing typoed header/payload edits results in a rejected token.

## Impact
An attacker can manipulate key lookup behavior or forge tokens for arbitrary users, leading to authentication bypass and unauthorized access to sensitive endpoints.

## Prevention
Strictly validate and sanitize header parameters like `kid` against an allowlist of known keys—never allowing path traversal, injection, or arbitrary key selection—and always verify signatures properly.