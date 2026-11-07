# Repository Guidelines

## Project Structure

This repository manages a homelab with Ansible and Kubernetes manifests. Ansible playbooks are in `playbooks/kubernetes/`; shared host variables are in `group_vars/`, and the target inventory is `inventory.yaml`. Kubernetes resources live in `manifests/base/<app>/`, with the assembled deployment in `manifests/overlay/`. Operational guides are in `docs/`. Python dependencies are managed by `uv` and recorded in `pyproject.toml` and `uv.lock`.

## Development and Validation

- `uv sync` installs the locked Python and Ansible dependencies.
- `uv run ansible-playbook <playbook> -i inventory.yaml --syntax-check` checks a playbook without applying changes.
- `uv run ansible-playbook playbooks/kubernetes/set-up-primary-node.yaml -i inventory.yaml` configures the primary MicroK8s node; use `set-up-dex.yaml` for its Dex playbook.
- `kubectl kustomize manifests/overlay` renders the Kubernetes resources for review. Apply only when intended for the cluster.

There is no dedicated automated test suite or formatter configured. Run syntax checks and inspect rendered manifests before deployment; live playbooks change host or cluster state.

## Style and Naming

Use YAML with two-space indentation and descriptive Ansible task and play names. Prefer fully qualified Ansible module names (such as `ansible.builtin.copy`) in new or edited tasks. Keep Kubernetes resources grouped by application under `manifests/base/`, and update the relevant `kustomization.yaml` when adding resources. Use lowercase, hyphen-separated filenames consistent with existing playbooks and manifests.

## Secrets and Configuration

Do not commit credentials, private keys, generated certificates, or kubeconfigs. The `.gitignore` excludes common local secret files; use Ansible Vault for sensitive variables. Keep `secrets.env.example` as a placeholder template and never populate it with real credentials.

## Commits and Pull Requests

Recent commits use short Conventional Commit subjects, for example `feat: add whoami for testing`; follow the `type: concise description` pattern. Pull requests should explain the operational effect, list affected playbooks or manifests, describe validation performed, and call out required variables or manual deployment steps. Include screenshots only when a change affects a visual interface.
