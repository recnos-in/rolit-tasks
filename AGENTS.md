# AGENTS.md — working in rolit-tasks

Rolit's fork of Lific: a local-first issue tracker whose primary users are coding agents reaching
it over MCP. This file is for an agent working **on this repository**, not an agent working
tickets inside a running Lific server — for that, read `skills/lific/SKILL.md` and the tool
descriptions the server hands you.

## Ground rules

- **Upstream is the source of truth for behaviour.** [VoidNullable/lific](https://github.com/VoidNullable/lific),
  Apache-2.0, base 4.0.0. Keep the delta small and in our own files wherever you can, so
  rebasing on upstream stays cheap. New modules and new docs beat edits to upstream files.
- **The name is not renamed.** Command names, the crate name, `lific.toml`, `~/.config/lific/`,
  `LIFIC_*` env vars, OAuth identifiers and the DB layout still read `lific`. The string is
  baked into ~550 files and thousands of test assertions; a rename is a separate decision, not
  a side effect. Do not do a find-and-replace.

## The tool surface is fingerprint-gated

`src/mcp/tool_surface.rs` publishes a version and a SHA-256 of the canonical `tools/list` as the
`dev.lific/toolSurface` capability, and a test fails if either constant drifts from the live
surface.

- Any change to a tool name, description, schema, annotation or output — including one you
  think is cosmetic — is a surface change.
- Bump `TOOL_SURFACE_VERSION` by one and append the new fingerprint to `TOOL_SURFACE_HISTORY`.
  Never edit a historical entry in place.
- Add tools; don't reorder or renumber upstream's. A reordering is a surface change with no
  benefit.
- Read that file before touching any `#[tool]`, and expect `git rebase` to conflict there. That
  conflict is the fork doing its job, not noise to be resolved by taking one side wholesale.

## Checks

Project commands come from [devenv](https://devenv.sh/) — see `CONTRIBUTING.md` for the
`devenv allow`, `devenv shell`, `devenv test`, `devenv tasks run lific:debug-build` and
`devenv up` commands. The Rust-only path that needs no Nix and no Bun:

```sh
cargo test --all-targets --locked
```

Run the narrowest check that covers your change first, then widen. `cargo build` embeds
`web/dist/`, which the release build supplies; the debug build works without it.

## Layout worth knowing before you edit

| Path | What it holds |
| --- | --- |
| `src/mcp/tools.rs` | The tool definitions and their handlers (`#[tool_router]`), ~7k lines |
| `src/mcp/schemas.rs` | Input structs; every one is `deny_unknown_fields`, so a misspelled field fails loudly |
| `src/mcp/tools/briefing.rs` | `get_briefing`, the one-call resume; budgeted to keep the response small |
| `src/mcp/tools/planning.rs` | Features and milestones (optional records) |
| `src/mcp/tool_surface.rs` | The fingerprint constants described above |
| `src/mcp/outputs.rs` | Structured result types |
| `src/db/queries/` | Every rule lives here, shared with REST — the tools resolve identifiers and render, they don't decide |
| `skills/lific/SKILL.md` | The agent-facing skill: how to claim, hand off, and resume |
| `site/`, `promo/` | Upstream's docs and marketing site, kept verbatim |

## Writing a tool (when we get there)

Rules live in `src/db/queries/`, not in the tool. A tool resolves identifiers, applies the
project's role gates, and renders compact text plus a structured result. Look at `get_feature` /
`get_milestone` in `planning.rs` for the smallest complete examples — inputs, handler, output.

Two conventions the codebase enforces and a reviewer will expect:

- Claims are atomic and expire on their own; never add a path that takes or releases another
  worker's claim.
- Anything that can change state should be a deliberate `confirm`-style call or a clearly
  annotated write, because agents call these unattended.

## Attribution

Forked from Lific, Copyright 2025-present Blake Werlinger, Apache-2.0. Keep the original
`LICENSE`, `README.md`, `CHANGELOG.md` and `site/` intact; this file and `README.rolit.md` are
the fork's additions.
