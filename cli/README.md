# Metistry CLI

The `metistry` command-line tool runs the full loop without writing code: connect a database, register models by tier, ask proof-backed questions, and verify a seal.

## Install

```
npm install -g @metistry/cli
```

## Commands

The quickstart in the main README shows the core flow. The commands it uses:

- `metistry login` authenticates with your dev.metistry.org key.
- `metistry connect "<postgres-url>"` connects a database. Your schema stays as it is.
- `metistry models add --tier <0-5> <model>` assigns a model to a tier you enable. Tier 0 is deterministic and takes no model.
- `metistry ask "<question>"` returns an answer with proof attached.
- `metistry conform <path>` runs the conformance suite against an implementation.

The full command reference, flags, and output formats land here against the released CLI.
