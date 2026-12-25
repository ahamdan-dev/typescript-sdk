---
'@modelcontextprotocol/server': patch
'@modelcontextprotocol/server-legacy': patch
---

Reject bearer tokens with a non-finite `expiresAt`. Previously, a verifier returning `Infinity` passed the expiration check and the token never expired; `NaN`, `Infinity`, and `-Infinity` are now all rejected as having no expiration time.
