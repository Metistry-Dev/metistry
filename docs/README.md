# Metistry Documentation

Start with the [main README](../README.md) for the quickstart and the shape of the system. This section goes deeper.

## Getting started

- Connect a database, assign models to the tiers you enable, and ask a question that comes back with proof. The quickstart is in the [main README](../README.md).
- See [examples](../examples) for runnable starting points.

## Concepts

- **How it holds together.** Ledger, Lattice, and Concordance, working as one architecture. Covered in "Under the hood" in the [main README](../README.md).
- **Proof of Change.** What a proof asserts, and how the Nexus Seal binds a state change to the evidence behind it.
- **State at rest.** Why current state reads with a plain query and no history replay.
- **Tiers.** What each tier permits and the model class that fits, with autonomy configured separately and earned. The tier table is in the [main README](../README.md).

## Reference

- [Specification](../spec): the authoritative description every conforming implementation follows.
- [SDK](../sdk): Python and TypeScript client libraries.
- [CLI](../cli): the metistry command-line tool.
- [MCP server](../mcp): connect any MCP-compatible client or assistant.

## Verifying and conforming

- Verify a Nexus Seal yourself with the verifier in the [SDK](../sdk).
- Run the [conformance suite](../conformance), and see the self-certified Metistry-conformant designation.
- [Trademark and Conformance Policy](../TRADEMARK.md) for how to refer to Metistry.

Deeper guides land here as the specification and tooling are published. Until then, the [main README](../README.md) is the most complete single page.
