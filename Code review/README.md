## Code review

The Decoding become
![decoding](../images/img-10.png)
header say: "alg":"none" ( no signature)
payload says: "admin": true

the Code
![code](../images/img-11.png)
.parseClaimsJws(accessToken) : need signature ( unsign token reject)
.parse(accessToken) : no signature check (token accepted)

## Evidence

![result](../images/img-12.png)

## Why my payload works

My payload is the unsigned token the lesson gives. Step by step:

1.  A JWT has three parts split by dots: header, payload, signature. This token's signature is empty (it ends with a dot).
2.  The header is {"alg":"none","typ":"JWT"}, so the token says "no signature needed".
3.  The payload says "admin": true, so the user looks like an admin.
4.  The second snippet calls parse(accessToken). It does not check a signature, so it accepts the token and returns the claims with no error.
5.  isAdmin becomes true, so line 7 runs removeAllUsers().
6.  The first snippet calls parseClaimsJws(accessToken). It needs a signed token, so it throws a JwtException. Line 11 catches it and line 12 throws InvalidTokenException.

## Impact

A real attacker could make a fake token for any user and set "admin": true, with no secret key. If the server accepts it, as the second snippet does, the attacker could act as an admin. Here that means deleting all users. In a real app it could also mean taking over accounts and reading or changing other people's data. OWASP and PortSwigger both warn that forged tokens can let an attacker pretend to be other users and gain higher access.

## Prevention

Always check the token's signature with a secret key: use parseClaimsJws (not parse), and reject alg: none and any algorithm you did not expect. Keep the JWT library up to date.
