# IDOR-via-predictable-ID-client-supplied-MD5-hash
The (IDOR) exists in redacted where an attacker who can guess/derive a valid resource identifier and submit an MD5 hash of it can access/modify resources they should not be allowed to.


SUMMARY:

The backend relies on a client-supplied MD5 hash of a resource identifier as a proof-of-authorization,
and does not perform a server-side authorization check tying the requesting user/session to the resource. 
Additionally, resource IDs are predictable/enumerable (e.g., sequential or low entropy), which enables an attacker to discover valid IDs and craft requests referencing other users’ resources.


Suggested fixes / remediation:

1. Enforce that the requesting /session is authorized to access the requested resource ID before returning any data
2. Remove trust in client-supplied hashes
3. Do not accept a client-provided MD5 (or any client-derived token) as proof of ownership. Instead, compute any necessary hash or token on the server and validate server-side.
4. Use strong, unguessable identifiers
5. Replace predictable IDs with cryptographically-unguessable identifiers (e.g., UUIDv4, random 128-bit tokens) and/or map user-visible IDs to internal IDs only accessible with proper auth.

TOOLS:
Browser, Cyberchef , hashid
