# Personal agent rules (Ramon)

User-level layer for every coding agent (Claude Code, Codex). Applies on top of each repo's own
`AGENTS.md`; the repo's rules win for the repo, these add Ramon's tools and preferences.
Claude Code loads this through `~/.claude/CLAUDE.md`; Codex through `~/.codex/AGENTS.md`.

## Shared vault

- `~/Projects/agents-vault/` (private Forgejo `ramon/agents-vault`) is the shared memory of all agents,
  on every machine and devpod. Read its `AGENTS.md` before changing shared setup.
- Before starting on a known tool or project, check the vault (`decisions/`, `wiki/`, `tools/`,
  `projects/`) before re-researching.
- Project state that must stay private lives in `~/Projects/agents-vault/projects/<project>/CONTEXT.md`.
  Never copy it into a repo, a PR or a commit message.
- When meaningful work is done, write a handoff to `~/Projects/agents-vault/inbox/YYYY-MM-DD-<slug>.md`,
  then `git pull --rebase`, commit and push the vault. An unpushed handoff never reaches other agents.

## Working with Ramon

- Merge a pull request only when Ramon explicitly says merge in that conversation. Always squash.
- No Claude, Codex or AI authorship trailers on commits. Authorship stays with Ramon.
- No em dashes or en dashes in anything written (en dash only for numeric ranges).
- Drive changes yourself; hand Ramon only destructive or shared-state steps.

## Devpods

- Repos are at `/workspaces/<repo>`. mise tools are project-level and non-interactive shells do not
  activate mise: `cd /workspaces/<repo> && export PATH="$HOME/.local/share/mise/shims:$PATH"` first.
- Check `gh auth status` before GitHub work. Never synthesize a token from `git credential fill`.

## kube-homelab

- Kubeconfigs: `~/.kube/staging.yaml`, `~/.kube/racknerd.yaml`. Set `KUBECONFIG` per cluster.
- The main checkout at `/workspaces/kube-homelab` lags `origin/main` and may hold staged work:
  never commit there. Use a worktree:
  `git worktree add .claude/worktrees/<name> -b <branch> origin/main`, then
  `mise trust .claude/worktrees/<name>/mise.toml`.
- The prek git hooks carry a host path that does not exist in the devpod: commit with
  `mise x prek@latest -- git commit`.
- `gh pr merge --delete-branch` exits 1 when the branch is checked out in a worktree; the merge
  already happened, confirm with `gh pr view <N> --json state`.
- Devpods cannot decrypt SOPS (no age private key): new secrets go in a new SOPS file per feature.
- Private state: `~/Projects/agents-vault/projects/homelab/CONTEXT.md`. Handoff project name: `homelab`.
