# Global Instructions (Ramon)

@~/.config/agents/AGENTS.md

The file above is the personal layer shared with every agent (vault, handoffs, merge and commit
rules, writing style, devpod and per-repo notes). What follows is specific to Claude Code.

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

## Workspaces

- Project work happens in devpods (repo mounted at `/workspaces/<repo>`); on the host,
  repos live flat under `~/Projects/`. Never write project code into `~/Claude/*`
  session directories; those are session scratch only.

## Learning resources

- DataCamp resources are saved to `~/Nextcloud/DataCamp/`, never left in `~/Downloads`.
  Layout: `Courses/<Course title>/` holds `Slides/Chapter N - <chapter title>.pdf`,
  `Datasets/` (original filenames), `<Course> Glossary.pdf`, `<Course> Certificate.pdf`,
  and `Notes/`; `Projects/<Project name>/` holds the unzipped DataLab workspace with the
  notebook renamed `<Project>.ipynb`. When a course or project is finished, file its
  resources there. How to fetch each kind: the vault's `tools/` note on DataCamp.

## Code and config style

- Default to zero comments in YAML/JSON manifests and config files. Only keep a
  comment that encodes a genuine non-obvious constraint; put rationale in the
  commit message or vault handoff, not the file.
