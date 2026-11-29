## 6. Asymmetric JWTs (`RS256` & JWKS / Key Injection) `[00:17:15]`

## Root cause
When using asymmetric signing (`RS256`), a server that trusts attacker-controlled key material (such as a `jku` URL or injected key) or fails to properly validate the key source allows an attacker to sign a JWT with their own key pair and pass verification.
![lab](../images/img-26.png)

## Evidence
![success](../images/img-28.png)

![success](../images/img-29.png)

![success](../images/img-27.png)

## Why my payload works
Asymmetric cryptography uses a private key to sign and a public key to verify. Generating an RSA key pair, exposing the public key in JWKS format (such as via WebWolf), referencing it properly in the request/header, and signing the modified JWT (`alg: RS256` with the target user claim) makes the server verify the signature against the attacker-supplied public key.


## What I tried that failed
- Trying to access/action without the required privileges/token fails with authorization/verification errors.
- Placing or formatting the JWKS/key or header in the wrong location or format fails verification until the JWKS JSON is hosted properly and matched to the token header and signature.

## Impact
An attacker can forge valid `RS256`-signed tokens for privileged accounts, bypassing authentication and gaining unauthorized access to protected resources.

## Prevention
Only fetch or trust public keys from a strictly allowlisted, server-controlled key source (never arbitrary `jku` URLs or untrusted client keys) and enforce the expected asymmetric algorithm.