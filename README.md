# homelab

This repository contains Ansible playbooks for configuring my homelab, along with related documentation.

`uv` is used to manage Python dependencies.

## Playbooks

- `playbooks/kubernetes/set-up-primary-node.yaml`: Sets up the primary MicroK8s node, core addons (DNS, cert-manager, ingress, storage), and firewall rules.
- `playbooks/kubernetes/set-up-dex.yaml`: Configures Dex OIDC authentication federated with GitHub OAuth, local cert-manager CA/TLS, and Kubernetes RBAC via Kustomize.

## Running Ansible Playbooks

Use `uv run ansible-playbook ${MY_PLAYBOOK} -i inventory.yaml` to run playbooks.

For example:
```sh
# Set up primary MicroK8s node
uv run ansible-playbook playbooks/kubernetes/set-up-primary-node.yaml -i inventory.yaml

# Set up Dex OIDC authentication
uv run ansible-playbook playbooks/kubernetes/set-up-dex.yaml -i inventory.yaml
```

## Documentation

- [docs/set-up-managed-node.md](docs/set-up-managed-node.md): How to prepare a Linux machine as an Ansible managed node.
- [docs/dex-oidc-authentication.md](docs/dex-oidc-authentication.md): Complete setup and usage guide for Dex OIDC authentication, GitHub OAuth, and Kubernetes RBAC.

