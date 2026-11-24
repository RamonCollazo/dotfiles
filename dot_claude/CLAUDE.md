# Global Instructions (Ramon)

@~/.config/agents/AGENTS.md

## Memory

- Built-in Claude memory is for **behavioral preferences and ephemeral state only**
  (how to act in a repo, what to skip). Never store lessons, gotchas, architecture,
  or project status in memory; that content goes to a vault handoff instead.

## Harness design rule (Bitter Lesson)

- When changing the harness itself (CLAUDE.md files, hooks, agents, skills, settings):
  prefer context over instruction, verification over prescription; never encode what
  the model can infer. Scaffolding must name the model weakness it compensates for.
- Every harness constraint is tracked in the scaffold ledger at
  `~/Projects/agents-vault/meta/scaffold-ledger.md`. New scaffolds get an entry
  (weakness + removal test). When the default model changes, review the ledger and
  delete what the new model no longer needs; deletion is the default trajectory.

## Learning resources

- DataCamp resources go to `~/Nextcloud/DataCamp/` by course, never left in `~/Downloads`.
  Layout and how to fetch each kind: vault `wiki/education/runbook-datacamp-resource-archive.md`.
