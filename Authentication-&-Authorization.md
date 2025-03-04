This page goes into Okane's authentication and authorization. Credit: This implementation was heavily inspired by https://jasonwatmore.com/net-6-jwt-authentication-with-refresh-tokens-tutorial-with-example-api. Note that there are some differences in Okane's implementation, like the use of `UserManager` to create and authenticate users.


## Tokens
### JWT token
JWT tokens are used to:
- identify the request user
- authorization: granting access to protected routes

In terms of personal identifying information, the JWT tokens contain only the user ID and no other user fields.

By default, the JWTs are short-lived and expire after 15 minutes. If an attacker somehow gets a hold of a user's JWT, the short time frame limits how long they can mess with the user's account. (On the other hand, an attacker wouldn't need a lot of time to wreak havoc. For example, there's no support for soft-deletion at the moment, so if an attacker were to delete a user's account, all that data would be permanently deleted. Something to look into in the future...)


### Refresh token
The sole purpose of a refresh token is to request new JWT tokens without having to re-authenticate. Refresh tokens are stored in HTTP-only cookies, which prevents against XSS attacks. Refresh tokens don't give you access to protected routes, so they can't be used in CSRF attacks.


## Authentication flows
### Login
- client makes request to `/api/auth/login`
- API validates credentials and generates both a JWT token and a refresh token
- API returns both tokens and the user's data
- client saves the JWT token and the user's data in a global (Pinia) store
- client sets a repeating timeout to refresh the JWT token one minute before it expires

### Refresh JWT token
- client makes request to `/api/auth/refresh-token`
- API validates cookie refresh token, checking that:
    + the token exists
    + the token isn't expired
    + the token isn't revoked
- API revokes the existing token
- API generates and returns a new JWT token + refresh token
- client saves the JWT token
- client sets a repeating timeout to refresh the JWT token one minute before it expires


### Subsequent visits
- client visits the site
- client attempts to grab a JWT token using their refresh token (see [Refresh JWT tokens](#refresh-jwt-token))
- if client doesn't have a valid refresh token, the API will return an error. The client won't be automatically authenticated
- else, client receives JWT token and new refresh token


## Authorization
- client makes a request with the `Authorization` header set to `Bearer <JWT token>`
- API parses the header and validates the token
- if token is valid, the user ID extracted and added to the request context
    + user ID can be accessed via the `ClaimsPrincipal.GetUserId()` extension method