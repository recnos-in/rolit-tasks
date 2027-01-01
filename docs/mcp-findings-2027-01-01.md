# MCP findings: live server vs. this fork

Captured 2027-01-01 while enabling Lific's MCP tools for Rolit sessions. Two different Lific
versions are in play, and they do not have the same tool surface.

## The two versions

| | This fork | The live instance |
| --- | --- | --- |
| Version | 4.0.0 (`Cargo.toml`) | 3.0.5 |
| Binary | built from this repo | `~/Library/Application Support/ai.Rolit.rolit-cli/toolchain/lific/versions/3.0.5/lific` |
| Tools in `tools/list` | 34 | **32** |
| Surface version | `6` | not the same surface |
| Transport here | stdio (`lific mcp`) | stdio bridge to the server on :3456 |

The live instance is not running this fork. It is a 3.0.5 install managed by the Rolit CLI app
(`apps/lific/`), with the server on `127.0.0.1:3456` and each agent session holding a
`lific mcp` stdio bridge to it.

## The difference that matters

3.0.5 still has **`edit_issue`** and **`edit_page`**. 4.0 removed both and replaced them with
`update_issue` / `update_page` taking `old_string` + `new_string`, with a whole-body write
requiring `overwrite=true` and the current `expected_seq`. 3.0.5's `update_issue` has no
`old_string` / `new_string` / `overwrite` parameters.

Anything written against one surface will not work unchanged against the other. In particular
the 4.0.0 tool descriptions in `skills/lific/SKILL.md` and the docs under `site/` describe calls
(`update_page`, exact-edit params) that the live 3.0.5 server does not expose.

The full 3.0.5 list, for reference:

```text
add_comment, bulk_update, create_issue, create_page, create_plan, delete, delete_comment,
edit_comment, edit_issue, edit_page, edit_plan_step, export, get_activity, get_attachment,
get_board, get_briefing, get_issue, get_page, get_plan, link_issues, list_attachments,
list_comments, list_issues, list_resources, manage_resource, move_issue, search,
unlink_issues, update_issue, update_page, update_plan_step, upload_attachment
```

Note that `edit_issue` and `edit_page` appear there as separate tools, and that `get_briefing`
takes `project` (a repo-bound session can leave it out).

## What this means for tooling work

1. **Decide which version we develop against.** The fork is 4.0.0; the instance is 3.0.5.
   Either upgrade the instance to 4.0.0, or develop against 3.0.5's surface. Adding tools to
   the fork's 4.0.0 surface does nothing for the live workspace until the instance matches.
2. **The surface fingerprint is 4.0.0's.** `src/mcp/tool_surface.rs` pins `TOOL_SURFACE_VERSION = 6`
   and a SHA-256 of the 4.0.0 `tools/list`. It does not describe, and does not test, the 3.0.5
   surface that is actually running.
3. **A tool added for Rolit must be added to the version we run.** If the instance stays at
   3.0.5, patching the fork is not enough — the binary the app installs is the one that serves
   the tools.

## Session identity

Two things were observed while probing the live instance, both worth handling before write
tools are enabled by default:

- **This session runs as the operator, not as a connected agent.** The stdio bridge logs
  `LIFIC_TOKEN not set or unbound — this session runs as the operator, not a connected agent.`
  An unbound session is not attributable to a named agent and is not limited by role or project
  membership. `lific connect` mints an agent key; `lific bind <PROJECT>` binds the checkout.
- **The checkout has no repository binding**, so `get_briefing` and `list_issues` refuse until
  `project=` is passed:

  ```text
  Error: project required (this session has no repository binding); pass project or run 'lific bind' in the repo
  ```

  The projects are `ROLIT` (rolit-cli) and `ROLI2` (rolit-agent-kit).

## Read vs. write

Enabling more tools is not symmetric. As operator:

- reads are free and broad — `get_briefing`, `list_issues`, `get_issue`, `get_board`, `get_plan`
  all work once a project is named;
- writes are the risk — `update_issue` carries `claim` / `claim_minutes` (take and renew work),
  status moves, and `evidence` on close; `delete`, `manage_resource`, `bulk_update`, `move_issue`
  and `export` are destructive or administrative.

The minimum loop for agents to *manage* tickets, rather than only read them:

| Tool | Why |
| --- | --- |
| `update_issue` | claim / renew / move status / close with evidence |
| `create_issue` | file what the work discovers |
| `add_comment` | the handoff channel; `kind="decision"` for agreed choices |
| `list_resources` | resolve `ROLIT` vs `ROLI2`, modules, labels without guessing |

Deferred until asked for: `delete`, `manage_resource`, `bulk_update`, `move_issue`, `export`.

## Open questions

- Should the live instance be upgraded to 4.0.0 (one-way DB migration; back up first, per
  `CHANGELOG.md`), or should the fork be built against 3.0.5's surface instead?
- Should the Rolit CLI app's `apps/lific` instance be pointed at this fork's binary, so tool
  work here reaches the sessions that use it?
