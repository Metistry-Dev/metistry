# 7. Proof of Change

**Status: early access.** The Nexus Seal is in production use in early implementations. This page says what an implementer needs: what a seal holds, how another specification points at one, and how one is checked. The exact serialization of a sealed entry is available to implementers on request: write to [contact@proofofchange.org](mailto:contact@proofofchange.org).

The design reasoning behind the seal is in the Metistry whitepapers and is not repeated here.

## 7.1 What a seal holds

A Nexus Seal binds a state change to the evidence for it. A seal is recorded as:

| Part | What it is |
|---|---|
| Digest | A hash over the sealed entry: its subject, its state before and after, its evidence and its Authority |
| Signature | The attesting party's signature over the digest |
| Key identifier | Which of the attesting party's keys signed |
| Parent | The seal before this one, or none for the first seal of a subject |
| Time | When the entry was sealed |

Sealing is deterministic and uses no model. An implementation refuses to seal an entry whose Authority is inconsistent, for example a model-driven actor that claims Tier 0.

## 7.2 PROVES is a kit of parts

PROVES (section 3) names six elements an entry can carry. An entry uses the elements its use needs. The Seal is the one that makes an entry sealed, so a sealed entry always has it. A specification that maps its records onto PROVES names the elements it uses and leaves out the rest.

## 7.3 Checking a seal

| Check | What it confirms | What it needs |
|---|---|---|
| Signature | The attesting party signed this digest | The digest, the signature, and the attesting party's public key |
| Integrity | The entry was not altered after sealing | The sealed entry, to recompute the digest |
| Lineage | Each parent seal back to the first one holds | The chain of seals |
| Evidence | The supporting evidence is what the entry says | Access through the entry's Meta Key |

A signature check alone does not show that the entry is unaltered, and an integrity check alone does not show who sealed it. A verifier says which checks it ran.

## 7.4 Keys

An implementation that seals MUST publish the public keys needed to verify its seals, each with its key identifier and algorithm. A key that no longer signs stays published, so the seals it signed can still be checked.

## 7.5 Verifiers

Verification is federated. Each implementation that seals MAY run its own verifier for its own seals, and names it in a seal reference's `verifier` field.

Metistry runs a verifier at [dev.metistry.org/verify](https://dev.metistry.org/verify) that can check any Nexus Seal whose attesting party publishes its keys. A specification built on Metistry MAY present the same verification, limited to its own records.

## 7.6 Referencing a seal from another specification

<a id="seal-reference"></a>
**Status: draft, published in full.** Other specifications need to point at a sealed entry without embedding it. They do so with a **seal reference**.

### 7.6.1 Form

A seal reference is a JSON object:

| Field | Required | Meaning |
|---|---|---|
| `standard` | Yes | The string `metistry/nexus-seal` |
| `id` | Yes | The seal's identifier: its digest (7.6.2) |
| `at` | Yes | When the seal was generated, as an RFC 3339 timestamp |
| `key_id` | No | The identifier of the key that signed the seal |
| `signature` | No | The attesting party's signature over the digest, in base64 |
| `parent` | No | The `id` of the seal before this one. Omitted for the first seal of a subject |
| `entry` | No | The identifier of the sealed entry |
| `verifier` | No | A URI where the seal can be resolved for verification |

```json
{
  "standard": "metistry/nexus-seal",
  "id": "sha256:18f93bff2bc7864abef59198010e0e3921f0f1fd2c308531c4aa6c7c8667e9a2",
  "at": "2026-12-21T16:31:00Z",
  "parent": "sha256:ead6f6a14f969dab93ede991bf1e9a623aa3e3267fb4e70ecc534d30803e0e72"
}
```

### 7.6.2 The identifier

A seal's identifier is its digest, written as the name of the hash function, a colon, and the digest in lowercase hexadecimal: `sha256:` followed by 64 characters.

The identifier is derived from the sealed entry. The same entry always has the same identifier, and an identifier cannot be moved to a different entry.

An implementation MAY also give people a short code to read, type or scan. A short code is a way to look a seal up. It is not the seal's identifier and MUST NOT be used as `id`. Where a short code resolves at a URL, that URL MAY be given as `verifier`.

### 7.6.3 Rules

1. A seal reference MUST NOT carry the evidence it seals, or any factor value. Evidence is reached only through the entry's Meta Key, under the entry's visibility rules.
2. A seal reference MUST be verifiable without trusting the party that published it (7.3).
3. `at` MUST be the time bound into the seal, not the time the reference was written.
4. A seal reference is never edited. A correction or a new version is a new seal that names the earlier one as its `parent`.
5. A specification that uses seal references MAY also accept references to other sealing standards. It distinguishes them by `standard`.

### 7.6.4 Naming

Specifications may describe a seal reference with `standard: "metistry/nexus-seal"` as "a Nexus Seal reference". Under the [Trademark and Conformance Policy](../TRADEMARK.md), this is a descriptive use.
