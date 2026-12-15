# Metistry Specification

This is the open specification for Metistry, the authoritative description that every conforming implementation follows. It is released under the repository LICENSE, with copyright held by the Legacy Impact Futures Trust. "Metistry" and "Nexus Seal" are trademarks of Exchange Reserve PBLLC. See the [Trademark and Conformance Policy](../TRADEMARK.md).

## Status

Draft. Each section is published here as its normative text is finalized. Sections not yet marked normative are informative and may change.

## How to read this specification

The key words MUST, MUST NOT, REQUIRED, SHOULD, SHOULD NOT, and MAY are interpreted as described in RFC 2119 and RFC 8174. A requirement stated with MUST is binding on every conforming implementation. An implementation conforms when it satisfies the requirements in the Conformance section and passes the suite in [/conformance](../conformance).

## Contents

1. **Scope and goals.** What the specification covers, and what it deliberately leaves to the implementation.
2. **[Terminology](02-terminology.md).** The defined terms used throughout. *Informative draft.*
3. **[The data model](03-data-model.md).** The Atomic State Entry and the PROVES structure. How a record captures what changed and the proof binding it. *Informative draft.*
4. **Lattice.** The relational context layer. Topology and Trace, and schema that emerges through use.
5. **Concordance.** Coordination across reasoning and proof, and the Tier model, 0 through 5.
6. **MQL.** The SQL-compatible query language, with its proof-aware and topology-aware extensions.
7. **[Proof of Change](07-proof-of-change.md).** What a seal holds, how a seal is referenced and checked, keys and verifiers. *Early access: the Nexus Seal is in production use in early implementations. Section 7.6 is published in full. The exact serialization of a sealed entry is available to implementers on request, from [contact@proofofchange.org](mailto:contact@proofofchange.org).*
8. **Conformance.** Conformance classes, the normative requirements, and the relationship to the suite in /conformance.
9. **Versioning.** How the specification is versioned, and how changes are proposed and adopted.

Normative text for each section lands here as it is finalized in the source specification. Sections 2 and 3 are published as informative drafts, and section 7.6 (referencing a seal from another specification) is published in full as a draft, so that other open specifications have stable terms to link to.
