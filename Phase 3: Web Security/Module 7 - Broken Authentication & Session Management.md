<span style="color:rgb(0, 176, 80)">authentication</span> is the process of verifying who the user is.
<span style="color:rgb(0, 176, 80)">session management</span> is process of maintaining a users state after authentication .
- Types of Authentication Mechanisms
	common Auth Types
		- HTTP Basic Auth-credentials in headers (base64)
		- Cookies-based sessions - sessions id stired in browser
		- Token-based (jwt . OAuth2) stateless sent in header Authorization header then signing key
		- Saml- xml-based, used in enterprise sso
		- OAuth 2.0 delegated auth (login vis google)
		- Apl-tokens(headers) -x-api-token, api-key
##### secure cookie flags
	httponly secure samesite
##### <span style="color:rgb(255, 255, 0)">JWT Authentication </span>(Token-based)
structure: <span style="color:rgb(255, 0, 0)">Header.Payload.Signature.</span>  Each part is Base64URL-encoded and by dots
		<span style="color:rgb(255, 0, 0)">Header:</span> Metadata, typically contain the type jwt and singing algorith (HS256,RS256)
		<span style="color:rgb(255, 0, 0)">Payload</span> : contains clams main data (user info, permissions, expiry)
		<span style="color:rgb(255, 0, 0)">signature</span>: Ensures the token wasn't tampered with(generated using sevret)
To Decod for jwt http://jwt.io or http://token.dev/