## Refreshing JWT Tokens (Impersonating `Tom` for Checkout)

## Root cause
The token refresh or checkout endpoint trusts supplied token/user state or issues new tokens without properly binding and verifying authorization for the target user (`Tom`), allowing checkout/purchase actions to succeed as `Tom`.
![lab](../images/img-21.png)

## Evidence
![burp suit success](../images/img-22.png)

## Why my payload works
Inspecting the traffic in Burp History/Repeater reveals Tom's token and the checkout/refresh requests (`"user is not buy"` / purchase check). Adjusting the token (`alg`:`none` / `exp` / token values and re-sending the request in Repeater) satisfies the server's token check and completes the purchase flow as `Tom`.
![solve](../images/img-24.png)

![solve](../images/img-25.png)



## What I tried that failed
- Sending the request as an unauthorized user or with an unadjusted/expired token fails with `"user is not buy..."` / invalid token error.
- Re-sending before updating the token/algorithm/expiration or clicking the wrong repeat/send action fails until the corrected token is sent cleanly.


## Impact
An attacker can bypass purchase restrictions or perform transactions on behalf of another user (`Tom`), causing unauthorized orders or financial fraud.

## Prevention
Enforce strict server-side authentication, signature verification, and user/authorization checks on both token refresh and checkout endpoints.