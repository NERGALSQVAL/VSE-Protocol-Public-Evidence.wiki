# Machine-Verifiable Proof

> **The final output of the VSE Protocol is a proof that software can independently verify.**

A VSE proof is not merely a PDF, certificate image, or visual dashboard result.

The human-readable page is only a representation of the underlying verification state.

The real product is the cryptographic proof chain.

---

## What the Proof Represents

A valid final proof connects:

```text
PHYSICAL ENERGY PRODUCTION
        ↓
AUTHORITATIVE MACHINE DATA
        ↓
RAW EVIDENCE
        ↓
VALIDATION
        ↓
ENERGY CALCULATION
        ↓
AUDIT STATE
        ↓
VSE UNIT
        ↓
MINT
        ↓
ALLOCATION
        ↓
RETIREMENT
        ↓
FINAL PROOF
```

The proof is intended to allow an independent system to verify that the renewable-energy claim is linked to recorded evidence and final retirement state.

---

## Proof Contents

A final VSE proof may expose or reference:

- VSE Unit identifier;
- verified energy quantity;
- production interval;
- source evidence hash;
- source identity reference;
- previous audit hash;
- current audit hash;
- methodology hash;
- protocol version;
- mint transaction;
- retirement transaction;
- smart-contract address;
- network identifier;
- beneficiary hash;
- purpose hash;
- sale or allocation hash;
- proof creation timestamp;
- VSE cryptographic proof signature.

Not every field must necessarily be exposed as plain text.

Privacy-sensitive or commercial information may be represented through cryptographic hashes or controlled references.

---

## Source Evidence

The proof must remain traceable to the evidence that created the verified energy state.

```text
RAW SOURCE RESPONSE
        ↓
SOURCE EVIDENCE HASH
        ↓
VALIDATION RESULT
        ↓
VERIFIED ENERGY
```

The raw manufacturer evidence exists before the final proof.

> **THE PROOF DOES NOT CREATE THE EVIDENCE.  
> THE EVIDENCE CREATES THE VALID PROOF PATH.**

---

## Audit Verification

The proof may reference both the previous and current audit state.

```text
PREVIOUS AUDIT HASH
        +
CURRENT VERIFICATION EVENT
        ↓
CURRENT AUDIT HASH
```

This allows the verification state to be linked into the append-only VSE audit history.

> **NEW INFORMATION CREATES NEW STATE. IT DOES NOT REWRITE OLD STATE.**

---

## Methodology Verification

The proof may reference the methodology used to calculate verified energy.

This may include:

- methodology identifier;
- methodology version;
- methodology hash;
- protocol version.

This helps ensure that the result can be interpreted under the same calculation rules that were active when verification occurred.

---

## Blockchain Verification

Where blockchain state is used, the proof may reference:

- registry contract address;
- network identifier;
- VSE Unit ID;
- mint transaction;
- retirement transaction;
- final registry state.

An independent verifier may check that:

```text
UNIT EXISTS
    ↓
VALID MINT STATE
    ↓
VALID RETIREMENT STATE
    ↓
RETIRED = FINAL
```

Blockchain provides registry state and finality.

It does not prove physical energy production by itself.

---

## Retirement Verification

A final proof must reflect retirement state when the verified energy has been used.

The verifier should be able to determine that the Unit is no longer available for future allocation.

```text
UNIT STATUS
    =
RETIRED
```

A retired Unit must not:

- return to inventory;
- be sold again;
- be retired twice;
- be reactivated;
- support a second valid claim.

> **RETIREMENT IS FINAL.**

---

## Commercial Binding

A proof may cryptographically associate verified energy with its final enterprise use.

This may include:

- beneficiary hash;
- buyer reference;
- purpose hash;
- sale hash;
- allocation hash;
- contract reference.

These values allow the final claim to be linked to a specific use without requiring all commercial information to be publicly exposed.

---

## Cryptographic Signature

The proof envelope may be digitally signed by VSE infrastructure.

The signature can allow an independent verifier to check:

- that the proof was issued by an authorized VSE signer;
- that the proof contents were not modified after signing;
- that the signed proof corresponds to the expected protocol version.

```text
PROOF DATA
        +
AUTHORIZED SIGNING KEY
        ↓
DIGITAL SIGNATURE
```

The signature protects the proof envelope.

It does not replace source evidence or validation.

---

## Machine Verification

The intended verification model is software-first.

A verifier should be able to check the proof through a machine-readable representation such as JSON or API output.

Example logical checks:

```text
CHECK SOURCE HASH
        ↓
CHECK AUDIT STATE
        ↓
CHECK METHODOLOGY
        ↓
CHECK UNIT ID
        ↓
CHECK MINT
        ↓
CHECK RETIREMENT
        ↓
CHECK SIGNATURE
        ↓
VALID / INVALID
```

The objective is not:

> “Trust VSE because VSE says this proof is valid.”

The objective is:

> **VERIFY THE PROOF.**

---

## Human-Readable Representation

VSE may provide a human-readable proof page for buyers, producers, reviewers, and other authorized parties.

That page may display information such as:

- verified energy quantity;
- production period;
- Unit status;
- source evidence fingerprint;
- audit state;
- blockchain transaction references;
- retirement status;
- beneficiary reference;
- protocol version.

The visual page improves accessibility.

It is not the underlying source of validity.

> **THE HUMAN-READABLE PAGE REPRESENTS THE STATE.  
> THE CRYPTOGRAPHIC STATE IS THE EVIDENCE.**

---

## Proof Validity Rule

A final proof must not exist unless the required verification chain exists.

```text
NO SOURCE EVIDENCE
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
NO VALID RETIREMENT

NO VALID RETIREMENT
        ↓
NO FINAL PROOF
```

# NO EVIDENCE = NO VERIFIED UNIT = NO VALID PROOF

---

## Final Principle

The purpose of the VSE proof is to remove unnecessary trust from the final renewable-energy claim.

# WHO VERIFIED THE VERIFIER?

# VERIFY THE PROOF.

---

[**← VSE Unit & Retirement**](VSE-Unit-and-Retirement)

**VSE PROTOCOL · VERIFY. PROVE. RETIRE.**

Copyright © 2026 Tamás Varga ("NERGAL") / VSE Protocol  
All Rights Reserved