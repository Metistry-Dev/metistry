# 2. Terminology

**Status: informative draft.** These definitions give other specifications stable terms to link to. The reasoning behind them is in the Metistry whitepapers. Where the source specification defines a term normatively, its definition replaces the one here.

Each term has a stable anchor. Other specifications SHOULD link to `spec/02-terminology.md#<anchor>`.

## Accountable Binding

<a id="accountable-binding"></a>
The explicit link between authority and a responsible party, captured in the state record. When accountable binding is enabled, the entry identifies the Attesting Party, and the attestation becomes a factor in the Nexus Seal.

## Atomic State Entry

<a id="atomic-state-entry"></a>
The atomic unit of a Metistry Ledger: a complete state record with embedded proof. An entry records the state before and after a change, the evidence for the change, and its seal, so that current state is readable without replaying history. Abbreviated ASE. Its structure is PROVES (section 3).

## Attesting Party

<a id="attesting-party"></a>
The party accountable for an action recorded in an entry: who certified it, or where to seek recourse. The attesting party signs the seal. The nature of attestation scales with what is at stake, from a consumer confirming a receipt to a professional staking their credential. In finance, an attesting party that acts as a fiduciary is called a steward.

## Authority

<a id="authority"></a>
The Lattice element that says who or what may operate on a context, at what tier, and with what constraints. Authority is bound into a seal with the entry it governs (section 3.2).

## Commitment Mode

<a id="commitment-mode"></a>
The default privacy-preserving configuration for seal generation. Factor values stay in the implementer's environment; only cryptographic commitments cross the Privacy Perimeter.

## Concordance

<a id="concordance"></a>
The coordination protocol between Lattice and Ledger. It governs data flow, sealing decisions and Envoy authority.

## Context Entailment

<a id="context-entailment"></a>
The principle that an operation declares exactly what context it requires, accepting zero as a valid answer.

## Crystallization

<a id="crystallization"></a>
The progression of schema from fluid (any structure accepted) through cohering (patterns stabilizing) to canonical (fixed and enforced). Crystallization can be partial: some fields canonical while others stay fluid.

## Governed Envoy

<a id="governed-envoy"></a>
An AI capability that acts as a delegate within explicit authority: a tier limiting its scope, escalation paths to human decision-makers, verification requirements, accountability bindings, and an audit trail.

## Lattice

<a id="lattice"></a>
Metistry's relational context layer: what exists, as opposed to the Ledger's record of what changed. A Lattice context has seven elements: Locus, Authority, Topology, Trace, Inference, Crystallization, Entailment.

## Locus

<a id="locus"></a>
The subject of a Lattice context. A Locus provides an identity that Lattice and Ledger share, so reasoning context and sealed proof refer to the same thing. A sealed entry can itself become a Locus.

## Meta Key

<a id="meta-key"></a>
A URI in an entry that resolves to deeper evidence (a signed document, a reasoning trace, sensor logs) without placing that evidence in the entry.

## Native Factor Binding

<a id="native-factor-binding"></a>
Proof built from factors that arise from the activity being verified: possession (an artifact whose involvement can be verified), inherence (a characteristic intrinsic to the subject, such as a content fingerprint), context (conditions at the moment, such as time and place) and attestation (an accountable party's confirmation). Knowledge factors, such as passwords, are excluded.

## Nexus Seal

<a id="nexus-seal"></a>
A cryptographic artifact that binds a state change to the evidence establishing its validity, and encodes the causal structure that connects the factors to the conclusion. A seal is recorded as a digest, the attesting party's signature, a key identifier, the seal before it and a time (section 7.1).

## Privacy Perimeter

<a id="privacy-perimeter"></a>
The boundary between an implementer's data and external verification. Identifying information stays inside it; only proof artifacts cross it.

## Proof of Change

<a id="proof-of-change"></a>
Metistry's core primitive, written PoΔ: a state record that carries not only the change but the evaluable proof that the change was valid. Its artifact is the Nexus Seal.

## PROVES

<a id="proves"></a>
The six-element structure of an Atomic State Entry: Prior state, Result state, Origin, Verification, Evidence, Seal (section 3). PROVES is a kit of parts: an entry uses the elements its use needs, and the Seal is the one that makes it sealed.

## Seal Reference

<a id="seal-reference"></a>
A compact pointer to a Nexus Seal, used by other specifications to cite a sealed entry. It names the seal by its digest and never carries the evidence the seal binds (section 7.6).

## Tier

<a id="tier"></a>
An operating level from 0 to 5 governing what an Envoy may do and what oversight applies. Tier 0 is deterministic and uses no AI.
