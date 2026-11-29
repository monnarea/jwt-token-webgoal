## Jwt cracking

## Root cause

The server signs JWTs using an HMAC algorithm (such as HS256) with a weak, guessable secret key, allowing an offline attacker to crack the secret and mint valid signed tokens with modified claims and expiration times.

## Evidence

The original token the app issued, decoded: admin is "false" and user is "Tom".
![jwt.io](../images/img-16.png)

![screenshot of sunmit success](../images/img-15.png)

## Why your payload works

Saving the JWT into `jwt.txt` and cracking the HMAC secret with `john` recovers the weak secret . Using that secret to re-sign a modified token—setting `username` to `WebGoat` and updating `exp` (`expiration`) so the token is not expired—produces a valid signature accepted by the server.
![screenshot of recover secret](../images/img-19.png)

![screenshot of recover secret](../images/img-14.png)

![screenshot of input secret](../images/img-17.png)

## What I tried that failed

- Running `john` with `sudo` / `--show` or initial command flags before using `rockyou.txt` without `sudo` did not immediately yield the cracked secret.
  ![fail](../images/img-20.png)

- Submitting a token with `username` changed to `WebGoat` while leaving an expired `exp` timestamp failed because the server rejects expired tokens.
  ![fail](../images/img-18.png)

## Impact

An attacker who cracks a weak HMAC secret can forge valid tokens for any user and set long expiration windows, achieving full account takeover and privilege escalation.

## Prevention

Use a cryptographically strong, high-entropy secret key (and validate expiration claims properly) so tokens cannot be brute-forced or replayed past their intended lifetime.
