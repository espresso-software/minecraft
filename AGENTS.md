# minecraft

Minecraft modpack deploys: playbooks `gtnh.yml`, `prominence-ii.yml`, `vault-hunters.yml`, `roles/`, `create-instance.sh`, `deploy.yml.template`, `ansible.cfg`. Workspace doc: `~/Projects/espresso-software/AGENTS.md`; skill `homelab-ops`.

## Triggers
`.github/workflows/prominence-ii.yml`: `workflow_dispatch` only (`modpack` choice runs `<modpack>.yml`; `tags` is declared but never passed to run-playbook, so it is ignored). No push/PR trigger, so a push or PR deploys nothing.

## Traps (verified against the repo)
- The `modpack` choice lists `skyfactory-5` and `atm-10`, which have no playbook here; dispatching them fails.
- Stray quote at `roles/deploy/tasks/main.yml:246` (`mountPath: /data/backups"`): confirmed.
- No `hosts` input, so the run uses `-l all`; the playbooks target `game-k3s-managers` (run_once).

## Validate
`ansible` not installed locally; no syntax-check possible. Inventory and vars are submodules (`inventory/`, `group_vars/`, `host_vars/`).
