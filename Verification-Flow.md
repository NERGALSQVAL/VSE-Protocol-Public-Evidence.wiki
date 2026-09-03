# VSE Verification Flow

> **From authenticated physical production data to final machine-verifiable proof.**

The VSE verification flow is designed as a strict sequence.

A later state must not exist unless the required earlier evidence exists.

```text
PHYSICAL ENERGY PRODUCTION
        ↓
MANUFACTURER-AUTHORITATIVE DATA
        ↓
RAW RESPONSE CAPTURE
        ↓
SOURCE EVIDENCE HASH
        ↓
SOURCE / DEVICE VALIDATION
        ↓
TIME / INTERVAL VALIDATION
        ↓
DETERMINISTIC ENERGY CALCULATION
        ↓
AUDIT STATE CREATION
        ↓
VSE UNIT CREATION
        ↓
MINT
        ↓
BUYER ALLOCATION
        ↓
RETIREMENT
        ↓
FINAL MACHINE-VERIFIABLE PROOF
```

---

## 1. Physical Production

The process begins with a real renewable-energy asset.

Examples include:

- solar inverter;
- smart meter;
- approved hardware logger;
- other identifiable renewable-energy production equipment.

The physical asset creates the underlying renewable-energy production.

---

## 2. Manufacturer-Authoritative Data

Production telemetry is retrieved through an approved machine-authoritative source.

```text
PHYSICAL DEVICE
        ↓
MANUFACTURER INFRASTRUCTURE
        ↓
AUTHENTICATED API / OPENAPI
        ↓
VSE ORACLE
```

Manual production values are not considered primary authoritative evidence.

---

## 3. Raw Evidence Capture

The original manufacturer response is captured before verified state is created.

The raw response may contain:

- source identity;
- plant identity;
- inverter identity;
- logger or meter identity;
- timestamps;
- production samples;
- interval information;
- manufacturer metadata.

> **EVIDENCE FIRST. PROOF LAST.**

---

## 4. Cryptographic Fingerprint

VSE calculates its own cryptographic fingerprint of the received evidence.

The protocol does not trust a supplied hash merely because another party claims it is valid.

Where supported, VSE may also verify:

- authenticated requests;
- digital signatures;
- HMAC values;
- equivalent integrity controls.

---

## 5. Source Validation

The evidence must correspond to the expected physical source.

Validation may include:

- plant ID;
- inverter ID;
- logger ID;
- meter ID;
- authorization context;
- manufacturer account relationship;
- source metadata.

If source identity cannot be validated, the evidence is rejected.

---

## 6. Time and Interval Validation

VSE validates the production period represented by the source data.

Checks may include:

- interval start;
- interval end;
- timestamp ordering;
- missing samples;
- excessive sampling gaps;
- future timestamps;
- duplicate intervals;
- previously processed intervals.

The same production interval must not create new verified inventory twice.

---

## 7. Deterministic Energy Calculation

VSE calculates the verified energy quantity according to the active methodology.

The protocol does not simply accept a claimed production total.

> **THE SAME VALID EVIDENCE + THE SAME METHODOLOGY + THE SAME PROTOCOL VERSION SHOULD PRODUCE THE SAME RESULT.**

If the calculation or validation fails, processing stops.

```text
PASS
 ↓
CONTINUE

FAIL
 ↓
REJECT
```

---

## 8. Audit State

A successful verification event creates a new audit state.

The new state may reference the previous audit state.

```text
PREVIOUS AUDIT HASH
        +
CURRENT VERIFIED STATE
        ↓
NEW AUDIT HASH
```

Historical accepted evidence is not silently rewritten.

> **NEW INFORMATION CREATES NEW STATE. IT DOES NOT REWRITE OLD STATE.**

---

## 9. VSE Unit Creation

After successful validation, verified renewable-energy state may be represented by a VSE Unit.

The Unit links the verified energy quantity to the relevant source, interval, methodology, and audit state.

Duplicate source evidence or production intervals must not create multiple valid Units for the same underlying energy.

---

## 10. Mint

Authorized VSE infrastructure may mint the verified Unit into the registry layer.

Minting must be supported by valid verification state.

> **ADMINISTRATORS CANNOT CREATE ENERGY.**

A mint operation does not create physical production.

It records verified state derived from existing evidence.

---

## 11. Buyer Allocation

Verified inventory may be allocated to an enterprise buyer.

Allocation may be associated with:

- buyer identity;
- beneficiary;
- purpose;
- sale;
- contract;
- requested energy quantity.

Commercial relationships do not change evidence validity.

---

## 12. Retirement

Allocated verified energy is permanently retired when used.

```text
AVAILABLE
    ↓
ALLOCATED
    ↓
RETIRED
```

A retired VSE Unit must not:

- return to active inventory;
- be sold again;
- be retired twice;
- be reactivated;
- be silently assigned to another buyer.

> **RETIREMENT IS FINAL.**

---

## 13. Final Proof

After retirement, VSE can produce the final machine-verifiable proof.

The proof may include:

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
- proof signature.

---

## Verification Rule

```text
NO SOURCE
    ↓
NO EVIDENCE

NO EVIDENCE
    ↓
NO VALIDATION

NO VALIDATION
    ↓
NO VERIFIED ENERGY

NO VERIFIED ENERGY
    ↓
NO VSE UNIT

NO VSE UNIT
    ↓
NO RETIREMENT

NO RETIREMENT
    ↓
NO FINAL PROOF
```

# NO EVIDENCE = NO VERIFIED UNIT = NO VALID PROOF

---

[**← Architecture**](Architecture)

**VSE PROTOCOL · VERIFY. PROVE. RETIRE.**

Copyright © 2026 Tamás Varga ("NERGAL") / VSE Protocol  
All Rights Reserved