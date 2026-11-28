# CREDUENT-004: Creduent URI Resolution

**Status:** Active  
**Version:** 0.4  
**Author:** IDevSec  
**Date:** 2026-11-28  
**Related:** [CREDUENT-001](../SPEC.md), [CREDUENT-003](CREDUENT-003-registry-api.md)

---

## 1. Introduction

The `creduent://` URI scheme (IANA Provisional, CRI Scheme Number 1045) provides a globally unique, human-readable identifier for autonomous AI agents. This document specifies:
- The syntax of `creduent://` URIs (and legacy `agent://` fallback).
- The resolution algorithm: how any verifier translates a `creduent://` URI into a fetchable `creduent.json` document (with fallback to `agent.json`).
- Fallback and offline resolution behaviour.

---

## 2. URI Syntax

```
creduent://<domain>[/<agent-path>]
```

| Component | Description | Constraints |
|:---|:---|:---|
| `domain` | Authority domain name (`reg-name`) controlling the agent. | Valid DNS hostname (lowercase IDNA). |
| `agent-path` | Optional path identifying the agent under that domain. | URL-safe path segments; `.` and `..` MUST be rejected. |

**Valid examples:**
```
creduent://idevsec.com
creduent://idevsec.com/steward
creduent://example.com/finance/payroll-bot
```

**Invalid examples:**
```
creduent://example.com/..       (path traversal not allowed)
creduent://127.0.0.1/bot        (loopback / private IP not allowed in production)
creduent://example.com/bot@v2   (unencoded reserved characters in host not allowed)
```

---

## 3. Resolution Algorithm

A resolver MUST attempt the following steps in order, stopping at the first successful result.

### Step 1: Registry Lookup (Recommended Primary Path)

Query the Creduent registry for a known agent record:

```
GET https://creduent.idevsec.com/attest/<uri-encoded-agent-id>
```

If the registry returns a 200 response with a valid attestation, extract the `domain` field and proceed to Step 2 for document retrieval. If the registry returns 404, proceed to Step 2 with namespace-derived domain heuristics.

### Step 2: Well-Known URL Construction

Construct the primary `creduent.json` URL directly from `<domain>`:

```
https://<domain>/.well-known/creduent.json
```

For path-scoped agents (`creduent://<domain>/<agent-path>`):

```
https://<domain>/.well-known/creduent/<agent-path>.json
```

*(Backward compatibility: if HTTP 404 is returned, resolvers MAY fall back to `/.well-known/agent.json` or `/.well-known/agent/<agent-path>.json`.)*

### Step 3: Local Registry Lookup (Offline Fallback)

Check for a local `examples/registry.json` file mapping agent URIs to local file paths. This supports development and testing without network access.

```json
{
  "creduent://idevsec.com/steward": "examples/example-agent.json"
}
```

### Step 4: Fail

If all steps fail, the resolver MUST return a structured error indicating that the agent could not be resolved.

---

## 4. Resolution Flow Diagram

```
Resolver receives creduent:// URI
          |
          v
   Query Registry API
          |
     +-----------+
     | 200 OK?   |
     +-----------+
       Yes  |  No
            |    |
            |    v
            |  Extract domain from URI
            |  Try /.well-known/creduent.json
            |  (fallback: /.well-known/agent.json)
            |         |
            |   +------+------+
            |   | Reachable?  |
            |   +------+------+
            |    Yes |  No
            v        |       v
      Fetch doc       |   Local registry
      Validate        |   lookup (offline)
      Return          |          |
                      |     Not found?
                      |          |
                      v          v
                   Resolution Error
```

---

## 5. DNS TXT Verification

To confirm that a domain actually claims a given `agent_id`, verifiers SHOULD perform a DNS TXT lookup:

**Record name:** `_creduent.<domain>`  
**Expected value:** The full `creduent://domain/agent-name` URI string (or legacy `agent://`).

Example:
```
_creduent.example.com TXT "creduent://example.com/mybot"
```

This step is performed by the registry during `/register`. Client-side verifiers MAY perform it independently for additional assurance.

---

## 6. W3C DID Interoperability (`did:creduent` & `did:web`)

To enable seamless interoperability with standard W3C Decentralized Identifier (DID) resolvers and Self-Sovereign Identity (SSI) wallets without altering native `creduent://` ergonomics, Creduent defines a bi-directional mapping rule between `creduent://` URIs and W3C DIDs.

### 6.1 Syntax Mapping Rules

1. **`did:creduent` Scheme**:
   $$\text{creduent://}\langle\text{domain}\rangle/\langle\text{agent-name}\rangle \;\Longleftrightarrow\; \text{did:creduent:}\langle\text{domain}\rangle:\langle\text{agent-name}\rangle$$
   *Example:* `creduent://idevsec.com/steward` maps to `did:creduent:idevsec.com:steward`.

2. **`did:web` Scheme**:
   $$\text{creduent://}\langle\text{domain}\rangle/\langle\text{agent-name}\rangle \;\Longleftrightarrow\; \text{did:web:}\langle\text{domain}\rangle:\text{creduent}:\langle\text{agent-name}\rangle$$
   *Example:* `creduent://idevsec.com/steward` maps to `did:web:idevsec.com:creduent:steward`.

### 6.2 Dynamic W3C DID Document Generation

Resolvers conforming to CREDUENT-004 MUST be capable of auto-generating a valid W3C DID Document (JSON-LD) from a Creduent `creduent.json` (or legacy `agent.json`) identity document:

```json
{
  "@context": [
    "https://www.w3.org/ns/did/v1",
    "https://w3id.org/security/suites/ed25519-2020/v1"
  ],
  "id": "did:creduent:idevsec.com:steward",
  "alsoKnownAs": [
    "creduent://idevsec.com/steward"
  ],
  "verificationMethod": [
    {
      "id": "did:creduent:idevsec.com:steward#key-1",
      "type": "Ed25519VerificationKey2020",
      "controller": "did:creduent:idevsec.com:steward",
      "publicKeyMultibase": "z6Mkh..."
    }
  ],
  "authentication": [
    "did:creduent:idevsec.com:steward#key-1"
  ],
  "assertionMethod": [
    "did:creduent:idevsec.com:steward#key-1"
  ],
  "service": [
    {
      "id": "did:creduent:idevsec.com:steward#endpoint",
      "type": "AgentServiceEndpoint",
      "serviceEndpoint": "https://api.idevsec.com"
    }
  ]
}
```

---

## 7. Resolver Reference Implementation

The reference implementation is at `creduent.idevsec.com/resolver`. It accepts a `creduent://` URI (or legacy `agent://`) and returns:
- The resolved `creduent.json` (or fallback `agent.json`) document.
- The resolution path taken (registry, well-known, or local).
- Self-verification result.
- Registry attestation status.

The resolver UI is accessible in a browser at `creduent.idevsec.com/resolver`.

---

## 7. Python SDK Usage

```python
from creduent import verify

# Resolve and verify by creduent:// URI
result = verify("creduent://idevsec.com/steward")
print(result.valid)       # True/False
print(result.agent_id)    # "creduent://idevsec.com/steward"
```

## 8. JavaScript SDK Usage

```typescript
import { resolveAgent } from "@idevsec/creduent";

const record = await resolveAgent("creduent://idevsec.com/steward");
console.log(record.agent_id);
console.log(record.level); // "verified" | "unverified" | "revoked"
```

---

## 9. Security Considerations

- Resolvers MUST validate the Ed25519 signature of the fetched `creduent.json` (or fallback `agent.json`) before trusting any fields.
- Resolvers MUST apply SSRF protections when fetching remote identity documents.
- The namespace-to-domain heuristic (`api.<namespace>.ai`) is a best-effort fallback and SHOULD NOT be trusted without signature verification.
- DNS TXT records are advisory. They cannot substitute for cryptographic verification.

---

## 10. Changelog

| Version | Date | Notes |
|:---|:---|:---|
| 0.3 | 2026-05-30 | Formalized from SPEC.md and MCP server logic into standalone document. |
| 0.2 | 2026-05-27 | Added local registry fallback. |
| 0.1 | 2026-05-01 | Initial URI syntax and resolution algorithm. |
