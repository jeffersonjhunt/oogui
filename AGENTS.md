# Working here

OOGUI is part of the One Off Computer System. The rules for every OOCS repository are in the `oocs` repository's
`AGENTS.md`; this file adds only what is OOGUI's own, and wins for its code.

## How work is run

- This repository follows the rules across the OOCS repositories in the oocs repository's `AGENTS.md`, and the
  **sdlc skill** (code-monkeys, 1.6.0 or later) with these settings:

  <!-- sdlc:begin -->
  tracker: gitea
  release.model: train
  roles.coordinator: claude-coord
  roles.builder: claude-builder
  skill.min_version: 1.6.0
  setup.roles: coordinated
  setup.hub: oocs
  setup.model: none
  setup.accepted: 2026-12-25
  <!-- sdlc:end -->

  `setup.hub: oocs`: what OOCS is, how its work reaches the owner and what it uses of the machine are in the
  oocs repository's `AGENTS.md`, and are not repeated here.

- **Work is tracked on the OOCS project board in Gitea:** each piece of work is an issue in the repository whose
  code it changes, a long design is a page in the oocs wiki (this one's: "OOGUI design", from issue 1), and the
  owner's decisions are quoted on the issue. `main` is protected: the owner merges pull requests.
- **This repository keeps what belongs with the code:** the code and its tests, the README and CHANGELOG, the
  guides and references, the specs and frozen interfaces, and this file. No plan files.
- New issues use the OOCS templates (the oocs repository's `.gitea/ISSUE_TEMPLATE/`).
- Licences, trademarks and third-party material follow oocs's `docs/licensing.md`: [LICENSE](LICENSE) (MIT),
  [TRADEMARKS.md](TRADEMARKS.md), and [THIRD-PARTY.md](THIRD-PARTY.md) for anything taken in.

## Build, tests and gate

- **Build:** OOCC (its `cl65`) and the OO-2 SDK, linking OOGS.
- **Tests:** on the emulator (ooe-6502), against OODOS 2.
- **Gate:** to be defined with its first code, and written here then, run through oocs's `tools/gate.sh`. Until
  there is code, a change is content: read your own diff.
- **Frozen:** nothing yet. Once apps link against it, OOGUI's published calls and records only grow, as oocs's
  `AGENTS.md` says of every frozen interface.
