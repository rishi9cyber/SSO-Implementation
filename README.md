# Federation and SSO | Learning Lab

Illustrative Java and Node.js snippets introducing SAML and OAuth 2.0. These snippets do not implement a working identity provider or validate authentication assertions.

## Concepts
SAML exchanges signed assertions; OAuth 2.0 delegates authorization; OpenID Connect adds authentication to OAuth 2.0.

## Repository
- `Java`: illustrative Java snippet.
- `Node.js File`: illustrative Express endpoint.

## Security design checklist
A real integration must validate signatures, issuer, audience, expiration and replay protections. OIDC authorization code flows should use PKCE, state and nonce as appropriate. Use established libraries and HTTPS.

## Next milestone
Build a local OIDC integration with a test identity provider and negative token-validation tests. No working federation or compliance claim is made here.
