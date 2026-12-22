# Baton

[Leer en español](README.md)

[![Tests](https://github.com/Zartaroth/baton/actions/workflows/pruebas.yml/badge.svg)](https://github.com/Zartaroth/baton/actions/workflows/pruebas.yml)
[![License: MIT](https://img.shields.io/badge/licencia-MIT-blue.svg)](LICENSE)
[![Status: experimental](https://img.shields.io/badge/estado-experimental-orange.svg)](#status)

Baton is an AI-assisted development methodology. It combines a living backlog,
vertical slices, test-driven development (TDD) against frozen acceptance tests,
and separate roles that hand off work through files in the repository. The
project documentation is primarily in Spanish.

The name comes from a relay race: whoever holds the baton has the turn. Passing
it hands the turn to the next role.

## Why

Baton builds on spec-driven development (SDD) and addresses four problems:

| In SDD | In Baton |
|---|---|
| The whole specification is written up front and spread across documents that must stay in sync | A **living backlog** of small items, detailed just in time. To change something, edit one item |
| Work proceeds in layers (database, backend, frontend) that cannot be tested together until the end | **Vertical slices** you can demonstrate, starting with a minimal working system |
| Verification happens at the end, and the AI can adjust tests to make the code pass | Acceptance tests are written **first**, approved by a person, and **frozen** with a hook and CODEOWNERS |
| Everything is delegated and the whole package is reviewed at the end | **Separate roles** decide, specify with tests, implement, and verify, with configurable levels of autonomy |

## How it works

```
refine → plan → verify that the tests fail → human approval and freeze
       → Driver applies TDD slice by slice → verification → review at the chosen autonomy level
```

- **Roles:**
  - **Navigator:** a human and a reasoning model. They design and decide.
  - **Test author.**
  - **Test approver:** always a person.
  - **Driver:** implements the changes and never edits the acceptance tests.
  - **Verifier:** a model other than the Driver.
- **Autonomy:**
  - **Pair:** the human reviews each slice.
  - **Checkpoint:** the human reviews each item.
  - **Delegado** (delegated): the human reviews the module when it closes.

  Set autonomy at the project, module, or item level. It can be raised or
  lowered with a reason.
- **The repository is the communication channel:** each turn leaves a handoff
  file. A role can run in another session, as a subagent, or in another tool
  such as Claude Code or Codex.

## Getting started

1. **Requirements:** git, Python 3.10+, and PyYAML (`pip install pyyaml`).
2. Copy the `skills/baton-*` directories into your agent's skills directory
   (`.claude/skills/` for Claude Code).
3. In your repository, ask the agent to run **`baton-setup`**.
4. From then on, **`baton-next`** tells each role what to do next.

## Contents

| File | What it contains |
|---|---|
| [METODOLOGIA.md](METODOLOGIA.md) | The methodology: principles, roles, invariants, configuration, and lifecycle |
| [FORMATOS.md](FORMATOS.md) | The exact format of each file |
| [skills/](skills/README.md) | The core skills and `baton.py`, the deterministic tool |
| [pruebas/](pruebas/) | The end-to-end test for `baton.py` and the pilot project guide |

## Status

The Spanish README describes the experimental 0.3 snapshot: the core is
implemented and covered by the automated test. It lists a real project trial
([pilot guide](pruebas/GUIA-PILOTO.md)), `baton-verify`, `baton-review`, and
adapters for Jira, Trello, and GitHub Issues as remaining work. See the
[changelog](CHANGELOG.md) for what has changed since that snapshot.

## Contributing

The most useful contribution is to try Baton and report how it went: open an
**Experiencia de uso** (usage experience) issue. To propose changes, read
[CONTRIBUTING.md](CONTRIBUTING.md). Share early ideas in
[Discussions](https://github.com/Zartaroth/baton/discussions).

## License

[MIT](LICENSE)
