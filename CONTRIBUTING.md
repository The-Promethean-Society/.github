# Contributing to The Promethean Society

Welcome! Whether you are building Rust consensus crates, `Promethea Engine` modules, `DepthOS` agent workflows, or architecture specifications in our Knowledge Hub, every verified contribution strengthens the ecosystem.

## The Promethean Philosophy: Your Contribution Is Ownership

At The Promethean Society, every meaningful contribution—code, bug fixes, test suites, security audits, documentation, or architectural RFCs—adds measurable value to the network. In alignment with **The Promethean Network State (`TPNS`)** and our **Anchor Community Operating Model (`ACOM`)**, verified contributions are tracked transparently toward sweat-equity attribution and community stewardship as governance transitions progressively to active contributors.

*(Note: Domain-specific contributions to The Promethean Network State portal follow the dedicated guidelines in [`lvllc904/promethea-network-state/CONTRIBUTING.md`](https://github.com/lvllc904/promethea-network-state/blob/main/CONTRIBUTING.md).)*

## How Contribution & Sweat-Equity Evaluation Works

1. **Pull Request & Artifact Review:** Every submitted PR or RFC is evaluated across:
   * **Code & Architecture:** Correctness, host-blindness boundaries, determinism, and security.
   * **Verification & Tests:** Unit, property, and simulation test coverage.
   * **Knowledge Hub & Docs:** Clarity and alignment with our public documentation (`lvhllc.gitbook.io/lvhllc-docs`).
   * **Non-Code Stewardship:** Reproducible bug reports, threat modeling, and community onboarding.
2. **Attribution & Ledger Recording:** Merged contributions are logged with commit hashes and contributor identifiers for `TPNS` / `ACOM` attribution and settlement accounting.

## Engineering Invariants (All Repositories)

* **Strict Host-Blindness:** Core protocol and engine crates must never import OS-specific libraries (`IOKit`, `Cocoa`, `UIKit`, `web-sys`). Isolate platform bindings inside host adapters.
* **Deterministic Serialization & Math:** Use fixed-point integer arithmetic for financial accounting and version-prefixed binary wire schemas (`postcard`) for consensus packets.
* **Zero Secrets in Git:** Never commit API keys, enclave keys, `.env` files, or local SQLite `.db` state files.

## Workflow

1. Fork the target repository under `The-Promethean-Society` and create a feature branch (`feat/...`, `fix/...`, or `docs/...`).
2. Run full test suites and linters locally before opening a Pull Request.
3. Open a Pull Request referencing the relevant Organization Discussion or Issue.
4. Maintainers review, verify invariants, and merge into `main`.
