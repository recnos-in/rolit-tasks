# rolit-tasks

Rolit's fork of [Lific](https://github.com/VoidNullable/lific) — a local-first issue tracker that
coding agents use over [MCP](https://lific.dev/docs/mcp) and people use in the browser. This
fork exists so Rolit can manage tickets with agents: **agent tools for managing tickets**.

- **Upstream**: [VoidNullable/lific](https://github.com/VoidNullable/lific) (Apache-2.0)
- **This fork**: [recnos-in/rolit-tasks](https://github.com/recnos-in/rolit-tasks), branch `rolit-tasks`
- **Base**: Lific 4.0.0 (2,030 commits)

## What is in this fork right now

Nothing but documentation. The MCP tool surface is byte-for-byte upstream so the fork can pull
upstream changes without conflicts:

| | |
| --- | --- |
| Tool surface version | `6` |
| Fingerprint | `sha256:1138ad7f4672c0ac3d6d4dc6d53b846ae9c9bf63c8949d006f14b2a314e94d15` |
| Tools | Lific's 34 MCP tools, unchanged |

The tool surface is fingerprinted in `src/mcp/tool_surface.rs` and a test fails if it drifts, so
every added tool is a deliberate bump (read that file before you touch any `#[tool]`).

## Fork policy

Keep the delta small and keep it inside our own files, so `git rebase` on upstream stays cheap:

- Prefer new modules and new docs over edits to upstream files.
- Rebrand text only. Command names, crate name, `lific.toml`, `~/.config/lific/`, `LIFIC_*` env
  vars, the OAuth identifiers and the DB layout still read `lific`. The name is baked into ~550
  files and thousands of test assertions; a rename is a separate decision, not a side effect.
- Never renumber or reorder upstream's tools. Add, don't rearrange.
- If a change would make `tools/list` differ from upstream, there is no such thing as a
  "harmless" one: bump `TOOL_SURFACE_VERSION` and append the new fingerprint to the history.

## Working in the repo

Rust 2024 edition, MSRV 1.88. The development toolchain and project commands come from
[devenv](https://devenv.sh/) — see `CONTRIBUTING.md` for the `devenv allow`, `devenv shell`,
`devenv test`, `devenv tasks run lific:debug-build` and `devenv up` commands.

The Rust-only path that needs no Nix and no Bun is useful for a quick check:

```sh
cargo test --all-targets --locked
```

`cargo build` embeds `web/dist/`, which the release build supplies; the debug build works without it.

## Try it with two agents

Ask one agent to create a project and two ready issues, then claim the first:

> In rolit-tasks, create a project called Offline sync (SYNC) with two issues ready to start:
> "Retry failed uploads" and "Show sync status". Then claim SYNC-1 for 15 minutes.

Ask a second agent in another terminal:

> What can I start in SYNC?

It should offer only `SYNC-2`. Ready work leaves out anything claimed, blocked or waiting on a
person; a claim attempt on `SYNC-1` returns a conflict naming the holder and its expiry.

The rest of the workflow (`get_briefing` with `since='last'`, claiming and renewing with
`update_issue(claim=true, claim_minutes=…)`, recording evidence on close, parking a decision in
the human queue) is [upstream's agent guide](https://lific.dev/docs/mcp/agents) and the skill in
`skills/lific/SKILL.md`. Read `AGENTS.md` for what that means when you are the agent.

## Attribution

Forked from Lific, Copyright 2025-present Blake Werlinger, licensed under Apache-2.0. The
original `LICENSE`, `README.md`, `CHANGELOG.md` and the whole `site/` tree are kept verbatim;
this file and `AGENTS.md` are the fork's additions.
