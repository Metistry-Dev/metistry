# Contributing to Metistry

Thank you for your interest in Metistry. This repository holds the open specification and the reference tooling: the SDK, CLI, MCP server, and conformance suite. The reasoning engine is offered as a hosted service and is not part of this repository, so contributions here focus on the spec, the tooling, the examples, and the docs.

## How to contribute

- **Open an issue first for anything substantial.** A short discussion before a large pull request saves everyone time and keeps the specification coherent.
- **Small fixes are welcome directly.** Typos, broken links, doc improvements, and clear bug fixes can come straight in as a pull request.
- **Keep the conformance suite green.** Any change to the spec or tooling must pass the suite in `/conformance`. If a change alters expected behavior, update the conformance tests in the same pull request and explain why.
- **Match the surrounding style.** Clear names, small functions, and tests for new behavior. When in doubt, mirror what is already there.

## Licensing and the sign-off

Contributions are accepted under the Apache License 2.0, the same license as the project. We use the Developer Certificate of Origin, a lightweight way for you to state that you wrote the contribution or otherwise have the right to submit it under the project license.

To sign off, add the `-s` flag when you commit:

```
git commit -s -m "your message"
```

That appends one line to your commit message:

```
Signed-off-by: Your Name <you@example.com>
```

Every commit in a pull request needs the sign-off. There is no separate form to sign.

## Reporting security issues

Please do not open a public issue for a security vulnerability. See SECURITY.md for how to report one privately.

## Conduct

This project follows the standards in CODE_OF_CONDUCT.md. By taking part, you agree to uphold them.
