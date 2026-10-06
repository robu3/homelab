# Dex OIDC Authentication with GitHub OAuth & Kubernetes RBAC

This guide explains how Dex is deployed on the MicroK8s cluster (`olympus`), federated with GitHub OAuth, and coupled with Kubernetes Role-Based Access Control (RBAC).

---

## 1. Architecture Overview

Kubernetes API Server natively supports multiple authenticators simultaneously:
- **Default Authentication**: Client certificates (`client.crt` / admin kubeconfig) remain active as a non-breaking primary/fallback method.
- **OIDC Authentication**: Authenticates users through Dex using standard OpenID Connect JSON Web Tokens (JWT).

```
                      +-------------------+
                      |   Client Machine  |
                      |  kubectl + plugin |
                      +---------+---------+
                                |
             1. Opens browser   |   4. Presents ID Token
             to authenticate    |      (Bearer JWT)
                                v
               +----------------------------------+
               |        MicroK8s Cluster          |
               |                                  |
               |  [ Ingress (dex.olympus.local) ] |
               |                |                 |
               |                v                 |
               |       [ Dex Pod (Namespace dex)] |
               |                ^                 |
               |   2. OAuth     |   3. Validates  |
               |      Flow      |      Token JWKS |
               |                v                 |
               |    [ kube-apiserver (kubelite) ] |
               |                |                 |
               |                v                 |
               |         [ Kubernetes RBAC ]      |
               +----------------+-----------------+
                                |
                                v
                      +-------------------+
                      |    GitHub OAuth   |
                      |    (App / Teams)  |
                      +-------------------+
```

---

## 2. Step-by-Step Setup

### Step 1: Create a GitHub OAuth App

1. Go to GitHub: **Settings &rarr; Developer settings &rarr; OAuth Apps &rarr; New OAuth App** (or your GitHub Organization settings if using an org).
2. Fill in the application details:
   - **Application name**: `Olympus Kubernetes`
   - **Homepage URL**: `https://dex.olympus.local`
   - **Authorization callback URL**: `https://dex.olympus.local/callback`
3. Click **Register application**.
4. Generate a new **Client Secret**. Keep the **Client ID** and **Client Secret** ready.

---

### Step 2: Configure Credentials

Update [group_vars/kubernetes.yaml](file:///Users/robu/code/homelab/group_vars/kubernetes.yaml) or pass the credentials via Ansible Vault or command line:

```yaml
# In group_vars/kubernetes.yaml:
github_client_id: "your_github_client_id"
github_client_secret: "your_github_client_secret"

# Optional: if you want Dex to fetch GitHub organization team memberships:
github_org: "your-github-org"
github_teams:
  - "admins"
  - "viewers"
  - "developers"

# Direct user bindings for immediate bootstrap (without org teams):
dex_admin_users:
  - "your_github_email@example.com"
```

> [!TIP]
> You can avoid storing secrets in plain text by using Ansible Vault:
> ```sh
> uv run ansible-vault encrypt_string 'your_secret' --name 'github_client_secret'
> ```
> Or pass them dynamically via extra vars:
> ```sh
> uv run ansible-playbook playbooks/kubernetes/set-up-dex.yaml -i inventory.yaml \
>   -e "github_client_id=xxx github_client_secret=yyy"
> ```

---

### Step 3: Run the Playbook

The Kubernetes manifests are organized as a native Kustomize package under `k8s/dex/`:
- **`k8s/dex/base/`**: 100% static Kubernetes manifests (Namespace, Cert-Manager, Dex Deployment, Service, Ingress, RBAC).
- **`k8s/dex/overlay/`**: Applies customizations and variable interpolation using Kustomize's native `configMapGenerator`, `secretGenerator`, and `replacements:`.

You can preview the interpolated manifests anytime using:
```sh
kubectl kustomize k8s/dex/overlay
```

Run the playbook to deploy Dex, configure cert-manager TLS, update `kube-apiserver` flags, and apply RBAC bindings via Kustomize:

```sh
uv run ansible-playbook playbooks/kubernetes/set-up-dex.yaml -i inventory.yaml
```

The playbook will:
1. Ensure `dex.olympus.local` resolves locally on the control plane node.
2. Retrieve the admin cluster credentials from the master node.
3. Render the overlay environment variables (`params.env`, `secrets.env`, and `dex-config.yaml`) locally on the control node.
4. Apply all manifests directly from the control node via `kubectl apply -k k8s/dex/overlay` over port `16443` (zero files copied to the master node).
5. Wait for cert-manager to generate the CA Secret and copy the CA certificate to `/var/snap/microk8s/current/certs/dex-ca.crt` on the master node.
6. Add `--oidc-*` arguments to `/var/snap/microk8s/current/args/kube-apiserver`.
7. Restart MicroK8s to load the new OIDC arguments.
8. Save `dex-ca.crt` and generate `olympus-dex-kubeconfig.yaml` locally on the control node.

---

### Step 4: Configure the Client Machine (e.g., macOS)

#### 1. Add Domain Resolution to `/etc/hosts`
Because `dex.olympus.local` is an internal domain, add it to your local `/etc/hosts` pointing to your node's IP (`artemis.local`):

```sh
sudo tee -a /etc/hosts <<< "192.168.10.x dex.olympus.local"
```
*(Replace `192.168.10.x` with the IP address of `artemis.local`)*

#### 2. Install `kubelogin`
Install the official Kubernetes OIDC login plugin:

```sh
brew install int128/kubelogin/kubelogin
```

#### 3. Test Authentication
Using the generated kubeconfig:

```sh
kubectl --kubeconfig=olympus-dex-kubeconfig.yaml get pods -A
```

A browser window will open automatically asking you to log into GitHub and authorize Olympus Kubernetes. Once authorized, `kubelogin` caches your ID token and `kubectl` executes the command!

---

## 3. RBAC Configuration & Group Mapping

### How Groups Work with GitHub & Dex

1. When a user authenticates with GitHub, Dex queries GitHub for their organization team memberships.
2. Dex formats team claims as `<org>:<team_slug>` (e.g. `myorg:admins`).
3. The API server adds the configured prefix `--oidc-groups-prefix=dex:`.
4. Kubernetes RBAC evaluates the user as:
   - **Username**: `dex:<email>`
   - **Groups**: `dex:<org>:<team_slug>`

### Default RBAC Roles Provided

| Role | Kubernetes Subject | Permission Level |
| :--- | :--- | :--- |
| **Cluster Admin** | Group: `dex:<org>:admins` (or `dex:admins`) / Users in `dex_admin_users` | Full access to all cluster resources (`cluster-admin`) |
| **Cluster Viewer** | Group: `dex:<org>:viewers` (or `dex:viewers`) / Users in `dex_viewer_users` | Read-only access across all namespaces (`view`) |
| **Developer** | Group: `dex:<org>:developers` (or `dex:developers`) / Users in `dex_developer_users` | Edit access within namespace `default` (`edit`) |

To grant access to additional users or teams, simply update `group_vars/kubernetes.yaml` or create custom `RoleBinding` / `ClusterRoleBinding` manifests.

---

## 4. Coexistence with Default Authentication

Your existing administrative access is completely untouched:
- Default `admin` kubeconfig (`~/.kube/config` using client certificates) continues to have unrestricted `cluster-admin` access without invoking Dex or GitHub.
- You can switch contexts anytime:
  ```sh
  # Use default admin credentials:
  kubectl config use-context microk8s

  # Use Dex GitHub OIDC credentials:
  kubectl config use-context olympus-dex
  ```

---

## 5. Verification & Troubleshooting

### Check Dex Service Status
```sh
microk8s kubectl get pods -n dex
microk8s kubectl logs -n dex -l app.kubernetes.io/name=dex
```

### Verify Dex OIDC Discovery Endpoint
```sh
curl --cacert dex-ca.crt https://dex.olympus.local/.well-known/openid-configuration
```

### Check MicroK8s API Server Logs
If the API server rejects tokens or fails to start:
```sh
journalctl -u snap.microk8s.daemon-kubelite.service -n 100 --no-pager
```

### Run kubelogin in Standalone Diagnostic Mode
```sh
kubectl oidc-login setup \
  --oidc-issuer-url=https://dex.olympus.local \
  --oidc-client-id=kubernetes \
  --oidc-client-secret=olympus-dex-client-secret \
  --oidc-ca-cert-file=dex-ca.crt
```
This prints the exact claims, scopes, and tokens returned by Dex.
