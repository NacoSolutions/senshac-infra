# Senshac Infrastructure

This focused repository owns Cloudflare account resource policy and operations
for Senshac, including Cloudflare, Podman, Caddy, Tailscale, and Warren
operations. It does not own Astro application code, Tina schema/content, or
the normal GitHub-to-Pages website deployment path.

## Agent Guidance

For focused autonomous changes, use [Bounded Warren Task](.agents/skills/bounded-warren-task/SKILL.md).
Use positive, specific instructions and state the desired outcome. Apply defense
in depth, gentle coding, direct execution, and token economy: inspect the
smallest relevant surface, preserve adjacent behavior, make the narrow change,
and run the bounded validation that proves it.

## Curated Skills

Use the skill that matches the task before editing:

| Skill | When to use |
| --- | --- |
| [Senshac Agent Principles](.agents/skills/senshac-agent-principles/SKILL.md) | Every focused change; it defines the six portable working principles. |
| [Warren Operations](.agents/skills/warren-operations/SKILL.md) | Warren configuration, worktrees, Seeds, or agent-operation changes. |
| [Terrarium Triage](.agents/skills/terrarium-triage/SKILL.md) | Select one owned, unblocked Seed from the canonical Senshac graph. |
| [Cloudflare Operations](.agents/skills/cloudflare-operations/SKILL.md) | Cloudflare, R2, inventory, or infrastructure-operation work. |
| [Security Review](.agents/skills/security-review/SKILL.md) | Changes involving credentials, access, secrets, or security-sensitive operations. |

Run ./scripts/check before merging. ./scripts/inventory is read-only and
prints only resource names, status, and variable types. Never put Cloudflare,
R2, Tina, email, or SOPS private values in tracked files or command output.

Use one Worktrunk worktree per independently mergeable Seed. Canonical Seeds
and Terrarium tracking remains in NacoSolutions/senshac until a dedicated
cross-repository tracker migration changes ownership.

## Agent Workflow

- Run `sd prime` for Seeds context and `sd ready` to find unblocked work.
- Run `ml prime` before implementation; use `ml record <domain> --type <type>` for durable project learnings.
- Keep `.seeds/` and `.mulch/` changes focused and commit them with the work they describe.
- Before committing, run `bash scripts/check`, then stage named files with `git add <files>` and confirm with `git diff --cached`; run `bash scripts/check` again after the commit.
- Exception to push-by-default: Warren-run tasks commit only; Warren publishes the committed branch and opens the pull request (per `.agents/skills/bounded-warren-task/SKILL.md`). Do not push from those runs.

## Portable rules and CLI skills

Load `.agents/rules/` for Caveman ultra, direct execution, positive phrasing,
defense in depth, gentle coding, token economy, and llm-shorthand. Load
`instruction-specificity.md` when authoring agent guidance. Use the local
`seeds-cli`, `mulch-cli`, and `warren-operations` skills for tracker,
expertise, and Warren work. Load role-specific skills for the implementation surface.

## Agent skills

### Issue tracker

Issues, specs, and plans are tracked git-natively in Seeds (`sd`, `.seeds/`), analyzed and prioritized across dependency graphs with Terrarium (`tr` / `terrarium`), and paired with Mulch (`ml`, `.mulch/`) for structured expertise, decisions, and outcomes. See `docs/agents/issue-tracker.md`.

### Triage labels

Default five-role triage label vocabulary (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`) applied via `sd label` and ranked with `tr triage` / `tr priority`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context layout (`GLOSSARY.md` + `docs/adr/` at the repo root), paired with Mulch (`ml prime` / `ml query` / `ml record`) for structured conventions and decisions. See `docs/agents/domain.md`.
