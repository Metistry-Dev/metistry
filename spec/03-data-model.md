# 3. The data model

**Status: informative draft.** This section describes the shape of an Atomic State Entry so that other specifications can map their records onto it. Field names here are illustrative. The source specification's normative text replaces this section when published.

## 3.1 The Atomic State Entry

An Atomic State Entry (ASE) records a complete state change with its proof. Current state is readable from the entry directly. A reader never replays history to learn what is true now.

## 3.2 PROVES

PROVES names the six elements an entry can carry.

| Element | Contents |
|---|---|
| **P**rior state | What existed before the change |
| **R**esult state | What exists after the change |
| **O**rigin | The causal graph (a directed acyclic graph) of the delta from prior state to result state: what changed, and what caused it |
| **V**erification | The method used to validate each factor |
| **E**vidence | A reference to the proof context, usually through a Meta Key |
| **S**eal | The Nexus Seal binding the state to its proof |

PROVES is a kit of parts. An entry uses the elements its use needs, and a specification that maps its records onto PROVES names the ones it uses. The Seal is the element that makes an entry sealed. An entry without one can be sealed later without changing its shape.

A seal also binds the entry's **subject**, which is a Locus, and its **Authority**, the Lattice element that says who or what may operate and at what tier. When accountable binding is enabled, the entry also identifies its Attesting Party.

How the elements are laid out in storage is an implementation choice.

## 3.3 Mapping other records onto PROVES

A specification that records state changes MAY declare its records to be in PROVES shape. It does so by naming, for each PROVES element, the field that carries it. For example, a story-world specification might record:

| PROVES element | Field |
|---|---|
| Prior state | `prior` |
| Result state | `result` |
| Origin | `origin` (the cause of the delta) |
| Verification | `verification` |
| Evidence | `evidence` (a citation) |
| Seal | `seal` (a seal reference, section 7.6) |

Such a record also names its subject, which stands in for the Locus. Where the specification says who may record a change, that rule stands in for Authority.

## 3.4 Corrections

Entries are permanent but correctable. A correction, revocation or new version is appended as a linked entry. The original entry is never altered or erased.
