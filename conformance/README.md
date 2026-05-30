# Metistry Conformance Suite

The conformance suite is how anyone confirms that an implementation behaves like Metistry. Run it against an implementation and it checks that the implementation produces valid proofs, that current state reads correctly without replay, and that results are consistent and independently verifiable. Passing the suite is what earns the right to describe an implementation as Metistry-conformant.

This is the heart of the open standard. Because the suite is public and anyone can run it, "Metistry-conformant" is a claim you can check rather than take on trust.

## What it verifies

- **Valid proofs.** Every sealed result carries a Nexus Seal that verifies against the evidence it claims.
- **State at rest.** Current state reads with a plain query and matches what the records establish, with no history replay required.
- **Query consistency.** The same MQL query returns consistent, well-formed results across the data, the context, and the proofs.
- **Tier behavior.** Operations execute under the tier they declare, and deterministic Tier 0 operations behave identically every time.

## Running it

```
# adjust to the suite's actual entry point
metistry conform ./path-to-implementation
```

A passing run prints a conformance report. A failing run names the specific check that did not hold.

## In continuous integration

The suite runs on every pull request through `.github/workflows/conformance.yml`, and the result shows in the conformance badge at the top of the main README. Changes to the specification or the tooling are expected to keep the suite green, and any change that alters expected behavior updates the suite in the same pull request.

## Conformance and the name

"Metistry" is a trademark of Exchange Reserve PBLLC. The open license covers the specification and the tooling, not the name. Conformance is self-certified. Run this suite against your implementation, and once it passes you may use the Metistry-conformant designation under the [Metistry Trademark and Conformance Policy](../TRADEMARK.md). No gatekeeper, no fee, no waiting. Because the suite is public, anyone can re-run it against an implementation to check the claim, so the designation stays trustworthy without a central authority policing it.
