## JWT Signing
## Root cause
In this challenge, we have to change the token we receive and become an admin user by changing the token and then reset the votes.
![Screenshot 4](../images/img-4.png)

## Evidence
I first changed by user from guest to “Tom” and got its access_token from the storage tab in Dev Tools.
![Screenshot 5](../images/img-5.png)

use burp suit to get the POST 
![Screenshot 6](../images/img-6.png)

the original token the app issued, decoded: admin is "false" and user is "Tom".
First guess at the signing secret (a well-known "sample secret" string) entered in jwt.io against the tampered (admin:true) HS512 token — jwt.io itself reports the signature as invalid.
The same forged HS512 token replayed against the real server in Burp. The JSON response confirms the guess was wrong: io.jsonwebtoken.SignatureException: JWT signature does not match locally computed signature.
![Screenshot 7](../images/img-7.png)

The working forgery: header changed to {"alg":"none"}, payload changed to "admin":"true", signature left empty. jwt.io labels this "Unsecured JWT" but still renders it as a syntactically valid token.
![Screenshot 8](../images/img-8.png)

That token sent as the access_token cookie to POST /WebGoat/JWT/votings. The server replies "feedback":"Congratulations. You have successfully completed the assignment." and "lessonCompleted":true.
![Screenshot 9](../images/img-9.png)

## Why the payload works
1.  The app's login flow (/JWT/votings/login) issues a token signed with HS512 and a hard-coded server-side secret. As a normal user the claims are {"admin":"false","user":"Tom", ...}.
2.  I took that token into jwt.io, changed the payload claim to "admin":"true", and tried to re-sign it with HS512 using a secret I guessed (a commonly published "example" HMAC secret). This produced a well-formed token.
3.  I sent that forged token as the access_token cookie to POST /WebGoat/JWT/votings in Burp Repeater. The server rejected it, because my guessed secret did not match the real signing key.
4.  I then changed the approach instead of the secret: in jwt.io I set the header to {"alg":"none"}, kept the payload {"admin":"true","user":"Tom",...}, and left the signature segment empty, giving a token of the form header.payload. (three dot-separated parts, no signature bytes).
5.  I sent this as the access_token cookie to the same endpoint. The server's JWT library parsed the token, saw alg:none, skipped signature verification entirely, and read admin:true straight out of the unsigned payload.
6.  Because the endpoint only checks claims.get("admin") after parsing, and parsing succeeded, the server treated the request as an authenticated admin and reset the votes.

## What I tried that failed
I first tried to keep the token signed and just guess the HMAC secret (a-string-secret-at-least-256-bits-long, a secret commonly used in JWT tooling examples) while changing admin to true and re-signing with HS512. This failed: both jwt.io and the live server rejected the signature (Figures 2 and 3), because the real secret is unknown to the client and brute-forcing a 256-bit HMAC key is not practical. Switching to the alg:none technique avoided needing the secret at all, since it removes the signature check altogether.

## Impact
Any user who can read and rewrite their own token can escalate to any role encoded in the claims — here, from a normal voter to an admin able to reset all votes. In a real application the same flaw would let an attacker forge arbitrary identities, roles, or permissions (not just a vote-reset flag) with no need to know any secret, cracking the signature, or even holding valid credentials, since the token's claims are trusted without the one check (signature verification) that is supposed to make them trustworthy.

## Prevention
When verifying a JWT, the server must pin the expected algorithm itself (e.g. explicitly require HS512) rather than reading alg from the attacker-controlled token header, and must reject "alg":"none" and any algorithm it did not choose. Modern JWT libraries support passing an explicit allow-list of algorithms to the parser/verifier for exactly this reason; this check should be enforced before any claim is trusted, and sensitive authorization decisions (like "is this user an admin") should never rely solely on a client-supplied token without that check.