<p align="center">
  <img src="docs/assets/stakon-logo-transparent.png" alt="Stakon" width="128">
</p>

<p align="center">
  <code>STAKON / REPOSITORIES / CLI</code>
</p>

<h1 align="center">STAKON CLI</h1>

<p align="center">
  <b>The official STAKON repository for Tauri software, CLI, and dashboard software.</b>
</p>

---

## Purpose

`stakon-cli` is the designated repository for the STAKON Tauri software, command-line interface, and dashboard software.

This repository owns the software scope expressed by those three responsibilities. The exact internal project composition and the contracts between its parts must be established from the implementation; this README does not invent a module tree or runtime architecture.

## Boundary with STAKON Board

The dashboard / Board interface has a separate repository: [`stakon-board`](https://github.com/St0lym/stakon-board).

The distinction recorded here is the one designated for the ecosystem:

- `stakon-cli` — Tauri software, CLI, and dashboard software;
- `stakon-board` — dashboard / Board interface.

The exact boundary between dashboard software and the Board interface has not yet been specified in this repository. No IPC protocol, API contract, process model, hosting arrangement, or deployment relationship is implied.

## Technical decisions not established here

The current repository contents do not establish:

- Tauri version or application architecture;
- implementation languages or runtime versions;
- supported operating systems and target architectures;
- CLI command names, arguments, or output contracts;
- desktop packaging, installation, or update mechanisms;
- dashboard software boundaries or its integration contract with Board;
- build, test, release, or distribution commands.

These details must be taken from actual code and explicit decisions, not inferred from the repository name.

## Current repository contents

At this revision, the repository contains this README and the STAKON logo asset used by the README header.

No Tauri application source, CLI implementation, dashboard software, package manifest, build configuration, test suite, or release workflow is present in this repository yet. No install or run command is implied.

## Standards and ownership

- The [STAKON repository map](https://github.com/St0lym/stakon-official) records the declared boundary between this repository and the Board interface.
- The [STK Architecture Knowledge](https://github.com/St0lym/stk-architecture-knowledge) repository owns the shared Stakon repository, engineering, GitHub, convergence, and Markdown standards.

## Related repositories

- [STAKON Official](https://github.com/St0lym/stakon-official)
- [STAKON Board](https://github.com/St0lym/stakon-board)
- [STAKON Website](https://github.com/St0lym/stakon-website)
- [STAKON Database](https://github.com/St0lym/stakon-database)
- [STK Architecture Knowledge](https://github.com/St0lym/stk-architecture-knowledge)

---

<p align="center">
  <b>STAKON</b><br>
  <sub>Tauri software, CLI, and dashboard software.</sub>
</p>
