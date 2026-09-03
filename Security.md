# VSE Security

> **Security protects the verification system. It does not replace mathematical validity.**

VSE Protocol is designed around least privilege, separated authority, protected secrets, auditable state transitions, and isolated signing operations.

The security objective is simple:

> **Compromise of one component must not automatically grant authority over the entire verification chain.**

---

## Security Model

```text
WEB APPLICATION
        ↓
BACKEND SERVICES
        ↓
VALIDATION / AUDIT LOGIC
        ↓
SIGNER SERVICE
        ↓
BLOCKCHAIN REGISTRY
```

Each layer should operate with only the permissions required for its specific role.

---

## Least Privilege

Users, services, API clients, and internal components should receive the minimum access required to perform their function.

This principle applies to:

- application users;
- administrators;
- enterprise organizations;
- API clients;
- backend services;
- database accounts;
- signer services;
- blockchain roles.

Administrative access must not automatically grant authority to create verified energy.

> **ADMINISTRATIVE PRIVILEGE ENDS WHERE MATHEMATICAL VERIFICATION BEGINS.**

---

## Separated Signing Authority

Blockchain signing authority should be separated from the public web application.

The intended model includes:

- dedicated minting signer;
- dedicated retirement signer;
- separate private keys;
- restricted signer endpoints;
- Safe-controlled administrative ownership.

```text
WEB BACKEND
    ↓
AUTHENTICATED INTERNAL REQUEST
    ↓
SIGNER SERVICE
    ↓
AUTHORIZED BLOCKCHAIN ACTION
```

Private blockchain keys should not be exposed directly to the public web application.

---

## Minter and Retirer Separation

Minting and retirement represent different protocol actions.

Where practical, they should use separate authorization roles and signing keys.

```text
MINTER
  ↓
CREATE VERIFIED REGISTRY STATE

RETIRER
  ↓
FINALIZE VERIFIED UNIT USE
```

This separation reduces the impact of a single compromised key or service.

---

## Safe-Controlled Administration

Administrative ownership of the registry may be controlled through a Safe or equivalent secure multisignature mechanism.

Administrative ownership may manage protocol-level configuration or authorized roles.

It must not be used to fabricate evidence or convert failed validation into valid energy.

---

## Internal Request Authentication

Requests to sensitive internal services should be authenticated.

Controls may include:

- HMAC-authenticated requests;
- request timestamps;
- nonce validation;
- replay protection;
- restricted network access;
- endpoint authorization.

```text
REQUEST
   +
TIMESTAMP
   +
NONCE
   +
AUTHENTICATION
        ↓
VALIDATE
        ↓
ACCEPT / REJECT
```

Invalid or replayed requests must not trigger sensitive signing operations.

---

## Secret Management

Sensitive secrets must remain outside the public repository.

Examples include:

- production database passwords;
- blockchain private keys;
- signer keys;
- API secrets;
- HMAC secrets;
- proof-signing secrets;
- manufacturer API credentials;
- administrative setup tokens.

> **SECRETS DO NOT BELONG IN PUBLIC SOURCE CONTROL.**

Production secrets should be managed through environment configuration or an appropriate secret-management system.

---

## Database Security

Database access should be restricted by role and purpose.

Security controls may include:

- dedicated application credentials;
- restricted administrative accounts;
- least-privilege database permissions;
- protected network access;
- backup encryption;
- access logging;
- recovery testing.

Raw evidence and audit history require particular protection because they form part of the verification chain.

---

## API Security

Enterprise and internal APIs should use controlled authentication and authorization.

Controls may include:

- hashed API credentials;
- scoped API keys;
- organization isolation;
- rate limits;
- request logging;
- expiration and revocation;
- signed webhook delivery.

An API client must not gain access to data or actions outside its authorized scope.

---

## Webhook Security

Where VSE sends events to external systems, webhook delivery should use authenticated HTTPS communication.

Controls may include:

- signed payloads;
- delivery timestamps;
- retry tracking;
- failure state;
- endpoint validation.

Consumers should be able to verify that a webhook originated from authorized VSE infrastructure.

---

## Proof Signing

The final proof envelope may be digitally signed.

Proof signing allows an independent verifier to detect modification of the proof after issuance.

```text
PROOF DATA
    ↓
AUTHORIZED SIGNER
    ↓
DIGITAL SIGNATURE
```

The signature protects the proof envelope.

It does not replace:

- source evidence;
- deterministic validation;
- audit integrity;
- retirement state.

---

## Audit Security

Accepted verification history should behave as append-only state.

Historical evidence must not be silently rewritten by:

- administrators;
- support staff;
- buyers;
- producers;
- automated jobs;
- external reviewers.

> **NEW INFORMATION CREATES NEW STATE. IT DOES NOT REWRITE OLD STATE.**

Corrections and security events create additional audit records.

---

## No Security Override of Mathematics

Security personnel may:

- investigate incidents;
- disable compromised accounts;
- rotate credentials;
- revoke API access;
- exclude compromised sources;
- suspend infrastructure;
- perform recovery operations.

They must not be able to declare mathematically failed evidence valid.

```text
FAILED VALIDATION
        ↓
REMAINS FAILED
```

Security authority protects the protocol.

It does not redefine the protocol result.

---

## Source Compromise

If a manufacturer source, account, credential, device, or integration is suspected to be compromised, VSE may create a new security state.

Possible actions include:

- source suspension;
- access revocation;
- credential rotation;
- future evidence rejection;
- investigation event;
- audit record creation.

Previously recorded history is not silently rewritten.

---

## Production Requirements

Before production use, the deployed environment should be validated for areas including:

- secret management;
- access control;
- database security;
- signer isolation;
- smart-contract permissions;
- API authentication;
- replay protection;
- backup and recovery;
- infrastructure hardening;
- monitoring;
- incident response.

Independent security or smart-contract review may assess implementation quality.

Such review does not override the mathematical validity of individual VSE proofs.

---

## Security Principle

```text
EVIDENCE
    ↓
VALIDATION
    ↓
AUDIT
    ↓
AUTHORIZED SIGNING
    ↓
FINAL STATE
```

Security protects every stage.

It must never become a shortcut around verification.

# CODE DOESN'T HAVE POCKETS.

---

[**← Machine-Verifiable Proof**](Machine-Verifiable-Proof)

**VSE PROTOCOL · VERIFY. PROVE. RETIRE.**

Copyright © 2026 Tamás Varga ("NERGAL") / VSE Protocol  
All Rights Reserved