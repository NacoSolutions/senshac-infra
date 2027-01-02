# Senshac Infrastructure

This focused repository owns Cloudflare account resource policy and operations
for Senshac, including Cloudflare, Podman, Caddy, Tailscale, and Warren
operations. It does not own Astro application code, Tina schema/content, or
the normal GitHub-to-Pages website deployment path.

## Agent Guidance

For focused autonomous changes, use positive, specific instructions and state the desired outcome. Apply defense
in depth, gentle coding, direct execution, and token economy: inspect the
smallest relevant surface, preserve adjacent behavior, make the narrow change,
and run the bounded validation that proves it.

## Curated Skills

Use the skill that matches the task before editing:

| Skill | When to use |
| --- | --- |
| [Senshac Agent Principles](.agents/skills/senshac-agent-principles/SKILL.md) | Every focused change; it defines the six portable working principles. |
| [Cloudflare Operations](.agents/skills/cloudflare-operations/SKILL.md) | Cloudflare, R2, inventory, or infrastructure-operation work. |
| [Security Review](.agents/skills/security-review/SKILL.md) | Changes involving credentials, access, secrets, or security-sensitive operations. |

Run ./scripts/check before merging. ./scripts/inventory is read-only and
prints only resource names, status, and variable types. Never put Cloudflare,
R2, Tina, email, or SOPS private values in tracked files or command output.

Use one Worktrunk worktree per independently mergeable Seed. Canonical Seeds
and Terrarium tracking remains in NacoSolutions/senshac until a dedicated
cross-repository tracker migration changes ownership.

## Agent Workflow

- Run `seeds prime` for Seeds context and `seeds ready` to find unblocked work.
- Run `mulch prime` before implementation; use `mulch record <domain> --type <type>` for durable project learnings.
- Keep `.seeds/` and `.mulch/` changes focused and commit them with the work they describe.
- Before committing, run `bash scripts/check`, then stage named files with `git add <files>` and confirm with `git diff --cached`; run `bash scripts/check` again after the commit.

## Portable rules and CLI skills

Load `.agents/rules/` for Caveman ultra, direct execution, positive phrasing,
defense in depth, gentle coding, token economy, and llm-shorthand. Load
`instruction-specificity.md` when authoring agent guidance. Use the `seeds` (Seeds) and `mulch` (Mulch) CLIs directly for tracker and
expertise work. Load role-specific skills for the implementation surface.

## Agent skills

### Issue tracker

Issues, specs, and plans are tracked git-natively in Seeds (`seeds`, `.seeds/`), analyzed and prioritized across dependency graphs with `seeds triage` and `seeds priority`, and paired with Mulch (`mulch`, `.mulch/`) for structured expertise, decisions, and outcomes. See `docs/agents/issue-tracker.md`.

### Triage labels

Default five-role triage label vocabulary (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`) applied via `seeds label` and ranked with `seeds triage` / `seeds priority`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context layout (`GLOSSARY.md` + `docs/adr/` at the repo root), paired with Mulch (`mulch prime` / `mulch query` / `mulch record`) for structured conventions and decisions. See `docs/agents/domain.md`.
