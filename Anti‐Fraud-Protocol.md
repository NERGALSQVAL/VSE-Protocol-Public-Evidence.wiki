# VSE Anti-Fraud Protocol

> **Technical admission and validation rules for the VSE network.**

The VSE Anti-Fraud Protocol defines the conditions under which renewable-energy evidence may enter the verified state.

These rules are technical, deterministic, and independent of commercial relationships.

# I AM THE MATH.

No administrator, buyer, producer, reviewer, partner, investor, or commercial relationship may override failed mathematical validation.

---

## 1. Authoritative Machine Source

VSE accepts production evidence only from an approved machine-authoritative source associated with an identifiable physical energy asset.

```text
PHYSICAL DEVICE
        ↓
MANUFACTURER INFRASTRUCTURE
        ↓
AUTHENTICATED DATA ACCESS
        ↓
VSE VERIFICATION ENGINE
```

Manual production values, spreadsheets, screenshots, human declarations, edited payloads, and unverifiable production totals are not accepted as primary authoritative evidence.

---

## 2. Raw Evidence First

The original source response must exist before verified state is created.

```text
SOURCE RESPONSE
        ↓
RAW EVIDENCE
        ↓
CRYPTOGRAPHIC HASH
        ↓
VALIDATION
        ↓
VERIFIED STATE
```

A proof must not be created first and justified with evidence afterward.

> **NO EVIDENCE = NO VERIFIED UNIT = NO VALID PROOF**

---

## 3. Source Identity Must Match

The evidence must correspond to the expected physical source.

Validation may include:

- plant identifier;
- inverter identifier;
- logger identifier;
- meter identifier;
- manufacturer account relationship;
- authorization context;
- source metadata;
- timestamps;
- production interval.

If source identity cannot be validated, the evidence is rejected.

---

## 4. Cryptographic Integrity

VSE calculates its own cryptographic fingerprint of received evidence.

A hash is not trusted merely because another party supplied it.

Where supported, VSE may additionally verify:

- authenticated API requests;
- digital signatures;
- HMAC values;
- replay protection;
- equivalent cryptographic integrity mechanisms.

---

## 5. Deterministic Validation

The same valid evidence processed under the same methodology and protocol version should produce the same result.

```text
VALIDATION PASS
        ↓
CONTINUE

VALIDATION FAIL
        ↓
REJECT
```

A human operator must not be able to transform invalid evidence into valid verified energy.

---

## 6. Time Integrity

VSE may validate:

- source timestamps;
- production interval start;
- production interval end;
- sample ordering;
- missing samples;
- excessive sampling gaps;
- future timestamps;
- duplicate intervals;
- previously processed intervals.

A production interval already accepted by the protocol must not become new verified inventory again.

---

## 7. Zero Double Counting

The same underlying renewable-energy production must not be accepted repeatedly as new verified energy.

Duplicate protection may operate across:

- source identity;
- raw evidence hash;
- production interval;
- audit identifier;
- VSE Unit identifier;
- registry state;
- retirement state.

The same energy must not become valid again through another:

- account;
- organization;
- API key;
- customer;
- request;
- transaction.

> **ONE PHYSICAL PRODUCTION EVENT = ONE VALID VERIFICATION PATH.**

---

## 8. No Human Override

Administrative access does not grant authority to create renewable-energy production.

Administrators must not be able to:

- fabricate production;
- manually approve failed evidence;
- bypass duplicate protection;
- alter deterministic calculation results;
- create unsupported verified Units;
- restore retired inventory;
- silently rewrite accepted historical evidence.

Human review may exist for:

- support;
- compliance;
- investigation;
- security;
- legal review;
- enterprise assurance.

Human review does not replace mathematical validity.

---

## 9. Append-Only Audit History

Accepted verification events are linked into an append-only cryptographic audit history.

> **NEW INFORMATION CREATES NEW STATE. IT DOES NOT REWRITE OLD STATE.**

Historical accepted evidence is not silently modified.

Corrections, investigations, exclusions, and security actions create new auditable states.

---

## 10. No Retroactive Manipulation

Historical evidence must not be silently altered to improve a commercial result.

If new information indicates:

- manipulation;
- source compromise;
- authorization revocation;
- identity mismatch;
- invalid telemetry;
- security breach;

VSE records a new state instead of rewriting the old one.

---

## 11. Source Exclusion

A source may be rejected or excluded when the protocol detects conditions such as:

- authentication failure;
- authorization revocation;
- source identity mismatch;
- repeated duplicate evidence;
- impossible timestamps;
- cryptographic mismatch;
- repeated malformed payloads;
- detected manipulation;
- protocol-rule violations.

Excluded sources must not create new verified energy while the exclusion state remains active.

---

## 12. Administrators Cannot Create Energy

Administrative privileges control the platform.

They do not create physical renewable-energy production.

> **ADMINISTRATIVE PRIVILEGE ENDS WHERE MATHEMATICAL VERIFICATION BEGINS.**

No administrative action may legitimately create verified energy without valid source evidence.

---

## 13. Commercial Neutrality

Commercial importance does not alter validation.

The following must not change mathematical evidence rules:

- buyer size;
- contract value;
- subscription level;
- partnership status;
- investment relationship;
- strategic importance;
- sales volume.

> **ONE PROTOCOL. SAME MATHEMATICS FOR EVERYONE.**

---

## 14. VSE Unit Rules

A VSE Unit is a verification instrument, not a freely tradable speculative cryptocurrency.

The intended model includes:

- authorized VSE minting only;
- VSE-controlled registry ownership;
- no unrestricted public transfer;
- no open secondary market;
- no arbitrary approval mechanism;
- duplicate source prevention;
- duplicate interval prevention;
- duplicate audit prevention;
- one-time retirement;
- no reactivation after retirement.

---

## 15. Retirement Is Final

A retired VSE Unit must not:

- return to available inventory;
- be sold again;
- be retired twice;
- be reactivated;
- be silently reassigned.

> **RETIREMENT IS FINAL.**

---

## 16. Machine-Verifiable Proof

A valid final proof may reference:

- VSE Unit ID;
- verified energy quantity;
- production interval;
- source evidence hash;
- previous audit hash;
- current audit hash;
- methodology hash;
- mint transaction;
- retirement transaction;
- beneficiary hash;
- purpose hash;
- sale or allocation hash;
- smart-contract address;
- network identifier;
- protocol version;
- cryptographic proof signature.

The human-readable page represents the verification state.

> **THE CRYPTOGRAPHIC STATE IS THE EVIDENCE.**

---

## 17. No Fabricated State

Unavailable remains unavailable.

Pending remains pending.

Failed remains failed.

Unverified remains unverified.

VSE must not fabricate:

- manufacturer confirmations;
- live production;
- blockchain transactions;
- audit results;
- verified inventory;
- retirement events.

---

## Final Rule

```text
VALID EVIDENCE
        ↓
VALIDATION
        ↓
VERIFIED STATE

INVALID OR MISSING EVIDENCE
        ↓
REJECTION
```

# I AM THE MATH.

**CODE DOESN'T HAVE POCKETS.**

**WHO VERIFIED THE VERIFIER?**

# VERIFY THE PROOF.

---

[**← Verification Flow**](Verification-Flow)

**VSE PROTOCOL · VERIFY. PROVE. RETIRE.**

Copyright © 2026 Tamás Varga ("NERGAL") / VSE Protocol  
All Rights Reserved