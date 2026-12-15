<p align="center">
  <code>STAKON / SOFTWARE / DESKTOP & CLI</code>
</p>

# STAKON CLI

**STAKON's Tauri desktop software and command-line tooling.**

`stakon-cli` is intended to own the desktop and command-line software layer of STAKON: the Tauri application shell, CLI surface, and the software-side integration required to launch, configure, and operate the wider ecosystem.

It is the software/runtime boundary—not the owner of the Board's user-facing interface.

## Responsibilities

This repository owns the desktop and command-line software:

- **Tauri application** — desktop shell, native host integration, application lifecycle, and packaging.
- **CLI** — command structure, arguments, configuration, output contracts, and process exit behavior.
- **Software lifecycle** — installation, startup, shutdown, updates, and local integration where these belong to the desktop/CLI product.
- **Runtime integration** — the software-side coordination needed to connect or launch STAKON components.
- **Dashboard support** — desktop/CLI-side hosting, launching, or integration responsibilities when required by the software.

The word *dashboard* here refers to software-side support and integration. The Board/dashboard interface itself is owned by `stakon-board`.

## Ownership boundaries

| Responsibility | Canonical repository |
| :--- | :--- |
| Tauri desktop application, CLI, and software-side dashboard integration | `stakon-cli` |
| Board/dashboard user interface and Board-specific workflows | [`stakon-board`](https://github.com/St0lym/stakon-board) |
| General website and non-Board web interfaces | [`stakon-website`](https://github.com/St0lym/stakon-website) |
| Shared database code and schemas, excluding Board | [`stakon-database`](https://github.com/St0lym/stakon-database) |
| Ecosystem organization and repository boundaries | [`stakon-official`](https://github.com/St0lym/stakon-official) |

The desktop application may integrate with the website, Board, and shared services, but integration does not transfer ownership of their source code or data contracts.

## Contracts and implementation truth

The current repository contents do not establish a Tauri version, supported operating systems, CLI command grammar, IPC protocol, local service topology, package manager, installer format, or release process.

These contracts must be documented and verified against the actual implementation before being presented as supported behavior.

## Current repository state

This repository currently contains its initial README only. No Tauri application, CLI implementation, runtime supervisor, build configuration, tests, or release workflow has been published here yet.

This README defines the intended software boundary; it is not evidence that the desktop application or CLI is already implemented.

## Related STAKON repositories

- [STAKON Official — ecosystem organization](https://github.com/St0lym/stakon-official)
- [STAKON Website — general web interfaces](https://github.com/St0lym/stakon-website)
- [STAKON Database — shared database and schemas](https://github.com/St0lym/stakon-database)
- [STAKON Board — dashboard interface](https://github.com/St0lym/stakon-board)
- [STK Architecture Knowledge — cross-project standards](https://github.com/St0lym/stk-architecture-knowledge)

---

**Built with ❤️ by STAKON**
