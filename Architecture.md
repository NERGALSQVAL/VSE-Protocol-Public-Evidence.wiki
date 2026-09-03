# VSE Protocol Architecture

> **A layered verification system from physical energy production to final machine-verifiable proof.**

VSE Protocol is designed as a sequence of independent but cryptographically connected layers.

Each layer has a specific responsibility.

```text
PHYSICAL LAYER
        ↓
MANUFACTURER LAYER
        ↓
EVIDENCE LAYER
        ↓
VALIDATION LAYER
        ↓
AUDIT LAYER
        ↓
REGISTRY LAYER
        ↓
ENTERPRISE LAYER
        ↓
PROOF LAYER
```

---

## 1. Physical Layer

The Physical Layer is the origin of renewable-energy production.

Examples include:

- solar inverter;
- smart meter;
- approved hardware logger;
- other identifiable renewable-energy production equipment.

The physical asset produces the underlying energy.

VSE does not manually create or declare that production.

---

## 2. Manufacturer Layer

The Manufacturer Layer provides the machine-authoritative data path.

```text
PHYSICAL DEVICE
        ↓
MANUFACTURER INFRASTRUCTURE
        ↓
AUTHENTICATED API / OPENAPI
        ↓
VSE ORACLE
```

The objective is to retrieve production telemetry through an authenticated infrastructure associated with the actual physical device.

Manual values, screenshots, spreadsheets, edited payloads, and unverifiable production totals are not accepted as primary authoritative evidence.

---

## 3. Evidence Layer

The Evidence Layer preserves the original source response before verified state is created.

VSE records the raw manufacturer evidence and calculates its own cryptographic fingerprint.

Typical evidence information may include:

- raw source payload;
- source identity;
- plant identifier;
- inverter identifier;
- logger or meter identifier;
- timestamps;
- production interval;
- source metadata;
- cryptographic evidence hash.

> **RAW EVIDENCE EXISTS BEFORE VERIFIED STATE.**

---

## 4. Validation Layer

The Validation Layer determines whether evidence may continue through the protocol.

Validation may include:

- source identity verification;
- device identity verification;
- timestamp validation;
- production interval validation;
- missing sample detection;
- excessive gap detection;
- future timestamp rejection;
- duplicate evidence detection;
- previously processed interval detection;
- methodology version validation.

```text
VALID
    ↓
CONTINUE

INVALID
    ↓
REJECT
```

No human operator may convert mathematically failed evidence into valid verified energy.

---

## 5. Audit Layer

Accepted verification events are connected through an append-only cryptographic audit history.

```text
VSE_GENESIS
      ↓
AUDIT_HASH_0001
      ↓
AUDIT_HASH_0002
      ↓
AUDIT_HASH_0003
      ↓
...
```

Each new accepted state may reference the state that existed before it.

> **NEW INFORMATION CREATES NEW STATE. IT DOES NOT REWRITE OLD STATE.**

Corrections, investigations, exclusions, and security events therefore create new auditable states.

---

## 6. Registry Layer

The Registry Layer manages verified VSE Units.

A VSE Unit represents verified renewable-energy state.

The intended registry model includes:

- authorized VSE minting only;
- VSE-controlled registry ownership;
- no unrestricted public transfer;
- no open secondary market;
- no arbitrary approval mechanism;
- duplicate source protection;
- duplicate interval protection;
- duplicate audit protection;
- one-time retirement;
- permanent retired state.

Blockchain supports registry integrity and retirement finality.

Blockchain is not the original source of the energy measurement.

---

## 7. Enterprise Layer

The Enterprise Layer connects verified renewable-energy inventory with enterprise buyers.

It may support:

- organizations;
- users and roles;
- buyer identities;
- contracts;
- subscriptions;
- service plans;
- API credentials;
- usage metering;
- billing;
- SLA controls;
- webhooks;
- allocation;
- retirement;
- proof retrieval.

Commercial rules operate outside mathematical evidence validity.

A larger buyer does not receive weaker validation.

---

## 8. Proof Layer

The Proof Layer exposes the final verification state.

A machine-verifiable VSE proof may include:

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

> **THE HUMAN-READABLE PAGE REPRESENTS THE STATE.  
> THE CRYPTOGRAPHIC STATE IS THE EVIDENCE.**

---

## Architecture Principle

The layers are designed so that no later stage can legitimately exist without the required earlier evidence.

```text
NO AUTHORITATIVE SOURCE
        ↓
NO VALID EVIDENCE

NO VALID EVIDENCE
        ↓
NO VERIFIED ENERGY

NO VERIFIED ENERGY
        ↓
NO VSE UNIT

NO VSE UNIT
        ↓
NO VALID RETIREMENT

NO VALID RETIREMENT
        ↓
NO FINAL PROOF
```

> **NO EVIDENCE = NO VERIFIED UNIT = NO VALID PROOF**

---

[**← Overview**](Overview)

**VSE PROTOCOL · VERIFY. PROVE. RETIRE.**

Copyright © 2026 Tamás Varga ("NERGAL") / VSE Protocol  
All Rights Reserved