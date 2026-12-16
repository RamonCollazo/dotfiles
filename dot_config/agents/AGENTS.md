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
- After infra changes, deploys, non-trivial fixes, decisions or newly found gotchas, write a handoff to
  `~/Projects/agents-vault/inbox/YYYY-MM-DD-<slug>.md` (fields: `meta/project-agent-CLAUDE.md`), then
  `git pull --rebase`, commit and push the vault. An unpushed handoff never reaches other agents.

## Where things may go

- Public on GitHub: `RamonCollazo/kube-homelab`, `RamonCollazo/dotfiles`. No personal data,
  secret values or vault content in them, their PRs or commit messages.
- Private on Forgejo: `ramon/agents-vault`, `ramon/lifeos-user`.

## Working with Ramon

- Merge a pull request only when Ramon explicitly says merge in that conversation. Always squash.
- No em dashes or en dashes in anything written (en dash only for numeric ranges).
- Drive changes yourself. Hand Ramon, or ask first, only for destructive steps (deleting data,
  discarding changes, force operations) and shared-state steps (merging, pushing to a public repo,
  changing another agent's files or jobs).
- Config files and manifests (YAML, JSON, TOML) get zero comments by default. Keep a comment only
  for a genuine non-obvious constraint; rationale goes in the commit message or a vault handoff.

## Dotfiles (chezmoi)

- Everything chezmoi manages changes through chezmoi: `chezmoi edit`/`add`/`re-add`/`apply`/`update`,
  and `chezmoi git -- <args>` for git. Do not edit or commit a separate clone of the repo.
- Files chezmoi ignores (`setup`, `install.sh`) are edited in `$(chezmoi source-path)` directly;
  git still goes through `chezmoi git`.
- Commit on `main` and push (`chezmoi git -- push origin main`). No branches or PRs for dotfiles.
- On a host with LifeOS, chezmoi deliberately skips `~/.claude/`; LifeOS owns it there. Change the
  devpod copy in `dot_claude/` and copy it to the host by hand when it must match.

## Devpods

- Repos are at `/workspaces/<repo>`; open agents there. `~/Claude/*` is session scratch: never put
  project code in it.
- From the host, start a devpod with `dup <repo>`, not `devpod up`: `dup` injects the tokens and
  refreshes dotfiles and the vault.
- mise tools are project-level and non-interactive shells do not activate mise:
  `cd /workspaces/<repo> && export PATH="$HOME/.local/share/mise/shims:$PATH"` first.
- Never synthesize a GitHub token from `git credential fill`.

## Hermes

- Hermes (the companion agent) runs on the staging cluster (namespace `hermes-ramon`) and owns
  nightly vault wiki upkeep; do not duplicate it. There is no local Hermes install anymore.
- On the host, `hermes` (`~/.local/bin/hermes`) runs the cluster agent's CLI through `kubectl exec`:
  `hermes -z "<task>"` hands it one task and prints its reply, `hermes status` is its health.
  In a devpod: `kubectl exec -n hermes-ramon hermes-ramon-0 -c hermes -- /opt/hermes/.venv/bin/hermes -z "<task>"`.
- The LifeOS Hermes tools read a local `HERMES_HOME`: run `hermes-snapshot` (copies the cluster
  agent's records to `~/.local/state/hermes-cluster`, about a minute), then
  `HERMES_HOME=~/.local/state/hermes-cluster bun ~/.claude/LIFEOS/HERMES/Observe.ts status|failures|sessions|trace`.
  Their "down" and supervisor lines describe this machine, not the cluster; use `hermes status`.
- The `lifeos-user` backup is the host systemd timer `lifeos-user-backup.timer`; failures post to
  Mattermost.
- Writes to its protected files (e.g. `AGENTS.md`) wait for Ramon's approval; do not wait on them,
  make that change yourself or report it.

## kube-homelab

- Kubeconfigs, devpod: `mise run kubeconfig` writes `~/.kube/staging.yaml` and `~/.kube/oci.yaml`
  (Omni service account) and merges them into `~/.kube/config` with contexts `staging` and `oci`.
- Kubeconfigs, host: `~/.kube/homelab-staging.yaml` and `~/.kube/homelab-oci.yaml`
  (`omnictl kubeconfig -c homelab-oci ~/.kube/homelab-oci.yaml`), Omni OIDC, so run kubectl via
  `mise x kubelogin kubectl -- kubectl`. Set `KUBECONFIG` or `--context` per cluster.
- The main checkout at `/workspaces/kube-homelab` may lag `origin/main` or hold someone's staged
  work: never commit there. Use a worktree:
  `git worktree add .claude/worktrees/<name> -b <branch> origin/main`, then
  `mise trust .claude/worktrees/<name>/mise.toml`.
- The prek git hooks carry a host path that does not exist in the devpod: commit with
  `mise x prek@latest -- git commit`.
- `gh pr merge --delete-branch` exits 1 when the branch is checked out in a worktree; the merge
  already happened, confirm with `gh pr view <N> --json state`.
- Devpods cannot decrypt SOPS (no age private key): new secrets go in a new SOPS file per feature.
- Private state: `~/Projects/agents-vault/projects/homelab/CONTEXT.md`. Handoff project name: `homelab`.
