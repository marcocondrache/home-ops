# home-ops

## Git

- Commits use conventional commits (`type(scope): subject`); a lefthook commit-msg hook rejects anything else.
- Small, low-risk changes (a single app's values, a version bump, a typo, a one-line fix) go straight to `main`.
- Anything bigger goes through a PR: a new app, changes across several apps, or anything touching talos, flux, networking, storage or secrets. When unsure, open a PR.
- PR descriptions are a few plain sentences, as if explaining the change to a colleague: what changed and why. No headings, no bullet lists, no "Summary"/"Test plan" sections, no emoji.

## Cluster access

Mise points `kubectl`, `talosctl` and `op` at the gitignored `kubeconfig`, `talosconfig` and `.env` in the main checkout, so every worktree shares them. Outside a shell with mise activated, prefix commands with `mise exec --`.

On a new machine, put `OP_SERVICE_ACCOUNT_TOKEN=<token>` in the main checkout's `.env`, then run `mise run //:credentials` to fetch both configs from the 1Password vault `kubernetes`. Run it again when either document changes.
