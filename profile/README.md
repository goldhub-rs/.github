# GoldHub (`goldhub-rs`)

> **Clean-room, memory-safe GoldSrc ecosystem in Rust** — modular parsers, deterministic BSP physics, hardware-accelerated rendering, and modern tooling.

---

## Ecosystem & Repositories

| Repository | Purpose | Stack |
| :--- | :--- | :--- |
| [**goldhub**](https://github.com/goldhub-rs/goldhub) | Clean-room Half-Life 1 / Counter-Strike 1.6 engine, client, and deterministic simulation | Rust, Bevy, wgpu |

---

## Core Engineering Principles

- **Memory Safety & Zero-Waste**: No raw C/C++ memory hazards; zero-copy / zero-allocation hot paths where it matters.
- **Strict Modularity**: Independent crates for binary formats (`bsp`, `wad`, `mdl`, `spr`, `dem`), deterministic physics (`goldhub-physics`), and runtime client (`goldhub-app`).
- **GoldSrc Parity**: Faithful binary compatibility with existing HL1 / CS 1.6 assets (`.bsp` v30, `.wad` WAD3, `.mdl` v10, `.spr`, `.wav`, `hud.txt`).
- **Clean-Room Implementation**: Written from scratch in safe Rust with automated unit tests and cross-platform CI (`Windows`, `Linux`, `macOS`).

---

## Contributing

We follow [Conventional Commits](https://www.conventionalcommits.org/) and target the `dev` branch for all feature and bugfix Pull Requests.
