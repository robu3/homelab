# Dex OIDC Authentication

Dex provides GitHub login for the `olympus` MicroK8s cluster at `https://dex.olympus.lan`. TLS terminates at the Traefik Gateway using a cert-manager CA. The Kubernetes API server and client kubeconfig trust that CA.

## GitHub OAuth and credentials

Create a GitHub OAuth App with homepage `https://dex.olympus.lan` and callback `https://dex.olympus.lan/callback`. Put its client ID and secret in the ignored local file `manifests/base/dex/secrets.env`, using the keys shown in `secrets.env.example`. This file also holds the Kubernetes OIDC client secret. Never commit it.

The committed `manifests/base/dex/sealed-secret.yaml` contains ciphertext encrypted for this cluster. If either credential changes, regenerate it using the cluster's Sealed Secrets public certificate:

```sh
kubeseal --fetch-cert --controller-name sealed-secrets-controller \
  --controller-namespace kube-system > /tmp/sealed-secrets-cert.pem
kubectl create secret generic dex-oauth-credentials -n dex \
  --from-env-file=manifests/base/dex/secrets.env --dry-run=client -o yaml \
  | kubeseal --cert /tmp/sealed-secrets-cert.pem --scope strict --format yaml \
  > manifests/base/dex/sealed-secret.yaml
```

Do not apply plaintext credentials to the cluster or commit the local env file.

## Access model

Dex includes GitHub organization and team claims in the token. The API server adds the `dex:` prefix. Members of the GitHub organization `robu3-homelab` receive the Kubernetes `view` role through group `dex:robu3-homelab`. `dex:robuuuuuuu@gmail.com` is bound to `cluster-admin`. GitHub's built-in organization `admin` and `member` roles are not distinguished; the named admin binding grants elevated access. Other GitHub accounts can complete login but receive no Kubernetes permissions.

## Deploy

Ensure `dex.olympus.lan` resolves to the Gateway address for client devices. The Blocky configuration maps it to `192.168.10.201`; the playbook adds the same mapping to the MicroK8s master because its system resolver does not use Blocky. Confirm the MicroK8s Traefik GatewayClass is available, then run:

```sh
uv run ansible-playbook playbooks/kubernetes/set-up-dex.yaml \
  -i inventory.yaml --syntax-check
uv run ansible-playbook playbooks/kubernetes/set-up-dex.yaml -i inventory.yaml
```

The playbook enables MicroK8s RBAC if needed, applies the manifests, retrieves the generated Dex CA, configures the API server's OIDC flags, restarts MicroK8s if needed, and writes `dex-ca.crt` plus `olympus-dex-kubeconfig.yaml` locally. Both generated files are ignored by Git; the kubeconfig is mode `0600` and contains the client secret.

## Client login and verification

Install `kubelogin` (the `kubectl oidc-login` plugin), then use the generated kubeconfig:

```sh
brew install int128/kubelogin/kubelogin
kubectl --kubeconfig=olympus-dex-kubeconfig.yaml get nodes
curl --cacert dex-ca.crt https://dex.olympus.lan/.well-known/openid-configuration
```

The first Kubernetes command opens a browser for GitHub authentication. Verify the administrator can perform cluster-wide actions and a regular organization member can read resources but cannot modify them. Keep the existing certificate-based MicroK8s admin kubeconfig for recovery.
