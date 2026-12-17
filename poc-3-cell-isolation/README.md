# AccIDion POC 3 — Zero-Trust Service & Cell Isolation

**POC:** 3 — Zero-Trust Service & Cell Isolation  
**Architecture references:** AccIDion Whitepaper, Document 11 (Multi-Tenant Architecture) and Document 14 (Security Architecture — DEP-3)  
**Environment:** Local Kubernetes with `kind`  
**Cloud spend:** None  
**Docker Desktop:** Not required  
**Status:** README and implementation runbook

---

## 1. What this POC proves

AccIDion separates customer workloads and sensitive services into isolated **Cells**. This POC creates two Kubernetes namespaces that represent those cells:

| Kubernetes namespace | AccIDion concept | Purpose |
|---|---|---|
| `cell-01` | Regular tenant cell | Hosts the authorized gateway and an unauthorized test workload |
| `vault-cell` | Restricted vault cell | Hosts the sensitive vault service |

Three workloads are used:

| Workload | Namespace | Kubernetes ServiceAccount | Expected access |
|---|---|---|---|
| `vault-service` | `vault-cell` | `vault-service` | Receives HTTP requests |
| `gateway-service` | `cell-01` | `gateway-service` | Allowed |
| `rogue-service` | `cell-01` | `rogue-service` | Denied |

The POC applies two independent security layers:

1. **Kubernetes NetworkPolicy (network boundary):** default-deny ingress in `vault-cell`, with an explicit ingress exception for traffic originating in `cell-01`. This layer permits both test clients because they share the same namespace; it does not distinguish gateway from rogue.
2. **Istio (workload identity and service authorization):** STRICT mutual TLS and an ALLOW AuthorizationPolicy that matches only `cluster.local/ns/cell-01/sa/gateway-service`. Requests that do not match an ALLOW rule are denied.

**Required final evidence:**

- `rogue-service` → `vault-service`: HTTP `403` with Istio RBAC access denied.
- `gateway-service` → `vault-service`: HTTP `200`.
- NetworkPolicy enforcement is independently demonstrated using a test client outside `cell-01`.

> A Kubernetes NetworkPolicy object existing in the API is not proof that it is enforced. The cluster CNI must implement NetworkPolicy, and the deny test must actually fail.

---

## 2. Repository contents and deliverables

This README is the POC 3 runbook. The Kubernetes and Istio manifests must be committed alongside it before the repository can be considered a complete deployable POC.

The target folder structure is:

```text
poc-3-cell-isolation/
├── README.md
├── kubernetes/
│   ├── namespaces.yaml
│   ├── service-accounts.yaml
│   ├── vault-deployment.yaml
│   ├── vault-service.yaml
│   ├── gateway-deployment.yaml
│   ├── rogue-deployment.yaml
│   └── network-policy.yaml
├── istio/
│   ├── peer-authentication.yaml
│   └── authorization-policy.yaml
└── scripts/
    ├── preflight.sh
    ├── deploy.sh
    ├── test-isolation.sh
    └── cleanup.sh
```

Do not mark the POC complete until these manifests exist, are applied successfully, and the acceptance tests below have been run.

---

## 3. Deployment approach by operating system

Docker Desktop is **not** required. Use the Docker Engine CLI and daemon with the following local runtime setup:

| Operating system | Recommended setup | Where commands run |
|---|---|---|
| Windows 10/11 | WSL2 Ubuntu + Docker Engine inside Ubuntu | Ubuntu/WSL terminal |
| Ubuntu Linux | Docker Engine from Docker's official APT repository | Linux terminal |
| Debian Linux | Docker Engine from Docker's official Debian APT repository | Linux terminal |
| macOS (Intel or Apple Silicon) | Homebrew + Docker CLI + Colima | macOS Terminal |

The Kubernetes tools (`kubectl`, `kind`, `istioctl`) are installed in the same environment where the Docker CLI is configured. On Windows, that means inside WSL2 Ubuntu, not in a separate PowerShell session.

### 3.1 Windows 10/11 — WSL2 and Docker Engine (no Docker Desktop)

Open **PowerShell as Administrator**.

Check Windows and WSL:

```powershell
winver
wsl --version
wsl --status
```

If WSL2 is not installed, install Ubuntu:

```powershell
wsl --install -d Ubuntu-24.04
```

Restart Windows if requested. Open **Ubuntu 24.04** from the Start menu, create the Linux username/password, then run all remaining Windows POC commands inside that Ubuntu terminal.

Check the Linux environment:

```bash
cat /etc/os-release
uname -m
```

Install Docker Engine inside WSL2 Ubuntu:

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl

sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

echo "Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc" |
  sudo tee /etc/apt/sources.list.d/docker.sources > /dev/null

sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin
```

Start Docker:

```bash
sudo service docker start
```

If the WSL distribution uses systemd, this also works:

```bash
sudo systemctl enable --now docker
```

Verify:

```bash
docker --version
docker compose version
docker buildx version
sudo docker info
sudo docker run --rm hello-world
```

For the first POC run, use `sudo docker` for Docker commands if the Linux user is not configured for Docker access. Adding a user to the `docker` group grants root-equivalent privileges; do that only if the machine owner accepts the security implications.

Official references:
- https://learn.microsoft.com/windows/wsl/install
- https://docs.docker.com/engine/install/ubuntu/

### 3.2 Ubuntu Linux — Docker Engine

Confirm the distribution and architecture:

```bash
cat /etc/os-release
uname -m
```

Install Docker Engine using Docker's official Ubuntu repository:

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl

sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

echo "Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc" |
  sudo tee /etc/apt/sources.list.d/docker.sources > /dev/null

sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
```

Verify:

```bash
docker --version
docker compose version
docker buildx version
sudo systemctl status docker --no-pager
sudo docker info
sudo docker run --rm hello-world
```

Official reference: https://docs.docker.com/engine/install/ubuntu/

### 3.3 Debian Linux — Docker Engine

Do not use the Ubuntu APT repository on Debian. Follow Docker's Debian-specific installation instructions:

https://docs.docker.com/engine/install/debian/

After installation, verify:

```bash
docker --version
docker compose version
docker buildx version
sudo systemctl status docker --no-pager
sudo docker info
sudo docker run --rm hello-world
```

### 3.4 macOS — Homebrew, Docker CLI and Colima

Open Terminal. Check hardware and macOS:

```bash
sw_vers
uname -m
```

Check Homebrew:

```bash
brew --version
```

If Homebrew is not installed, install it using its official installer:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Follow any PATH setup instructions printed by the installer. Then install the Docker CLI and Colima:

```bash
brew update
brew install docker colima
```

Start a local Linux VM/container runtime:

```bash
colima start --runtime docker
```

Verify:

```bash
brew --version
docker --version
colima version
colima status
docker info
docker run --rm hello-world
```

Colima supplies the local container runtime; Docker Desktop is not needed.

Official references:
- https://brew.sh/
- https://github.com/abiosoft/colima

---

## 4. Step 1 verification gate — container runtime

Do not proceed until all checks pass in the terminal where the Kubernetes tools will be installed.

```bash
docker --version
docker info
docker run --rm hello-world
```

Expected evidence:

- Docker client version is printed.
- `docker info` displays a running server/engine.
- `hello-world` prints its successful test message and exits with status 0.

If using Linux or WSL with `sudo docker`, use `sudo` consistently for the Docker commands in the subsequent setup, or configure access deliberately. Do not mix rootful and rootless Docker contexts without checking which daemon kind is using.

---

## 5. Step 2 — Install and verify Kubernetes tools

Run these commands in the same terminal/environment where Docker works.

### 5.1 Install kubectl

Use the official Kubernetes installation instructions for your OS and CPU architecture:

https://kubernetes.io/docs/tasks/tools/

Verify:

```bash
kubectl version --client
```

### 5.2 Install kind

Use the official kind quick-start installation instructions:

https://kind.sigs.k8s.io/docs/user/quick-start/

Verify:

```bash
kind version
```

### 5.3 Install Istio CLI

Choose and record an Istio release compatible with the Kubernetes version selected for the POC. Install from the official instructions:

https://istio.io/latest/docs/setup/install/istioctl/

If using the official download script, inspect the script and selected release before executing it. Add the extracted Istio `bin` directory to PATH.

Verify:

```bash
istioctl version --remote=false
```

### 5.4 Record all versions

```bash
docker --version
kubectl version --client
kind version
istioctl version --remote=false
```

Record the output in the POC execution notes. Do not claim a version was tested unless the command was actually run on that machine.

---

## 6. Step 3 — Create the local kind cluster

The default kind network plugin does **not** enforce Kubernetes NetworkPolicy. This POC must use a NetworkPolicy-capable CNI. The cluster must therefore be created with its default CNI disabled, and a compatible CNI such as Calico must be installed before testing NetworkPolicy.

Follow the current Calico kind installation guide and use versions compatible with the chosen Kubernetes release:

https://docs.tigera.io/calico/latest/getting-started/kubernetes/kind

Before creating the cluster, confirm Docker is running:

```bash
docker info
```

Create the kind cluster using the Calico guide's required kind configuration and Kubernetes node image. Do not use a generic default kind cluster and assume NetworkPolicy is active.

After creation, verify:

```bash
kind get clusters
kubectl cluster-info
kubectl get nodes -o wide
kubectl get pods -A
```

Wait until the node is `Ready` and the CNI components are healthy. Then perform the Calico/NetworkPolicy enforcement test from the official guide before continuing.

**Gate:** Do not proceed to the application manifests until the cluster is healthy and NetworkPolicy enforcement has been demonstrated.

---

## 7. Step 4 — Create namespaces and service identities

Create the two namespaces:

```bash
kubectl create namespace cell-01
kubectl create namespace vault-cell
kubectl get namespaces
```

Create the three distinct ServiceAccounts:

```bash
kubectl create serviceaccount gateway-service -n cell-01
kubectl create serviceaccount rogue-service -n cell-01
kubectl create serviceaccount vault-service -n vault-cell
```

Verify:

```bash
kubectl get serviceaccounts -n cell-01
kubectl get serviceaccounts -n vault-cell
```

The service account is important: Istio uses the Kubernetes workload identity to establish the SPIFFE principal used by the authorization rule.

---

## 8. Step 5 — Deploy the three workloads

Deploy an HTTP responder in `vault-cell` and two curl clients in `cell-01`.

The vault workload must have label `app: vault-service` and ServiceAccount `vault-service`. Its Kubernetes Service must be named `vault-service`, expose TCP port 80, and select the vault pod.

The gateway Deployment must:
- Be named `gateway-service` in `cell-01`.
- Use ServiceAccount `gateway-service`.
- Have label `app: gateway-service`.
- Run a curl-capable container that stays alive for `kubectl exec`.

The rogue Deployment must:
- Be named `rogue-service` in `cell-01`.
- Use ServiceAccount `rogue-service`.
- Have label `app: rogue-service`.
- Run a curl-capable container that stays alive for `kubectl exec`.

Use pinned container image tags, not `latest`. Commit the resulting Deployment and Service manifests in the `kubernetes/` folder.

Verify:

```bash
kubectl get deployments,pods -n cell-01
kubectl get deployments,pods,services -n vault-cell
```

Wait for all three pods to become Ready.

---

## 9. Step 6 — Prove baseline connectivity

Before applying either security layer, both clients must reach the vault. This establishes the baseline.

Gateway baseline:

```bash
kubectl exec -n cell-01 deploy/gateway-service -- \
  curl -i --max-time 10 \
  http://vault-service.vault-cell.svc.cluster.local
```

Rogue baseline:

```bash
kubectl exec -n cell-01 deploy/rogue-service -- \
  curl -i --max-time 10 \
  http://vault-service.vault-cell.svc.cluster.local
```

Expected before security policies: both requests return HTTP `200`.

Save the actual command output in the execution notes.

---

## 10. Step 7 — Layer 1: default-deny NetworkPolicy

Create and commit `kubernetes/network-policy.yaml`.

It must contain:

1. A policy in `vault-cell` selecting all vault-cell pods and declaring ingress isolation with no ingress rules (default deny).
2. A separate allow policy selecting `app: vault-service`, permitting TCP port 80 only from pods in the namespace whose label is `kubernetes.io/metadata.name: cell-01`.

Apply:

```bash
kubectl apply -f kubernetes/network-policy.yaml
kubectl get networkpolicy -n vault-cell
kubectl describe networkpolicy -n vault-cell
```

Because both clients are in `cell-01`, both are expected to remain allowed by this network-layer rule. The service-level distinction is made by Istio in the next layer.

To prove the namespace boundary, create a temporary curl client in a separate test namespace and confirm that it cannot reach the vault. Remove the test namespace after recording the result.

**Gate:** A timeout/connection failure from the outside namespace is meaningful only after confirming the CNI is enforcing NetworkPolicy. Do not interpret a policy object alone as proof.

---

## 11. Step 8 — Install Istio and enable sidecars

Install Istio with the requested minimal profile:

```bash
istioctl install --set profile=minimal -y
kubectl get pods -n istio-system
```

Enable automatic sidecar injection:

```bash
kubectl label namespace cell-01 istio-injection=enabled --overwrite
kubectl label namespace vault-cell istio-injection=enabled --overwrite
```

Restart the three Deployments so the pods are recreated with sidecars:

```bash
kubectl rollout restart deployment/gateway-service -n cell-01
kubectl rollout restart deployment/rogue-service -n cell-01
kubectl rollout restart deployment/vault-service -n vault-cell
```

Wait for rollout:

```bash
kubectl rollout status deployment/gateway-service -n cell-01
kubectl rollout status deployment/rogue-service -n cell-01
kubectl rollout status deployment/vault-service -n vault-cell
```

Verify that all three pods show two containers ready (application + `istio-proxy`):

```bash
kubectl get pods -n cell-01
kubectl get pods -n vault-cell
istioctl proxy-status
```

Do not continue until sidecar injection and proxy readiness are confirmed.

---

## 12. Step 9 — Layer 2: STRICT mTLS and authorization

Create and commit `istio/peer-authentication.yaml` with a `PeerAuthentication` resource in namespace `vault-cell`, setting:

```yaml
spec:
  mtls:
    mode: STRICT
```

Apply and verify:

```bash
kubectl apply -f istio/peer-authentication.yaml
kubectl get peerauthentication -n vault-cell
kubectl describe peerauthentication vault-strict-mtls -n vault-cell
```

Create and commit `istio/authorization-policy.yaml` with an `AuthorizationPolicy` selecting only pods labelled `app: vault-service`. Use action `ALLOW` and allow only this principal:

```text
cluster.local/ns/cell-01/sa/gateway-service
```

Apply and verify:

```bash
kubectl apply -f istio/authorization-policy.yaml
kubectl get authorizationpolicy -n vault-cell
kubectl describe authorizationpolicy vault-access-policy -n vault-cell
```

An Istio ALLOW policy is deny-by-default for requests that do not match an ALLOW rule. Do not add a broad allow rule for the namespace or for all authenticated workloads.

---

## 13. Step 10 — Acceptance tests

### Test 1: unauthorized rogue request must be denied

```bash
kubectl exec -n cell-01 deploy/rogue-service -- \
  curl -i --max-time 10 \
  http://vault-service.vault-cell.svc.cluster.local
```

Expected:

- HTTP `403 Forbidden`.
- Istio response body/details identify RBAC access denied.

### Test 2: authorized gateway request must succeed

```bash
kubectl exec -n cell-01 deploy/gateway-service -- \
  curl -i --max-time 10 \
  http://vault-service.vault-cell.svc.cluster.local
```

Expected:

- HTTP `200 OK`.
- Nginx welcome response.

### Inspect final state

```bash
kubectl get pods -n cell-01
kubectl get pods -n vault-cell
kubectl get networkpolicy -n vault-cell
kubectl get peerauthentication -n vault-cell
kubectl get authorizationpolicy -n vault-cell
istioctl proxy-status
istioctl analyze
```

Record terminal output and the date, OS, architecture, Kubernetes version, kind version, CNI version, and Istio version used for the demo.

---

## 14. Ten-minute live demonstration

| Time | Demonstration |
|---|---|
| 0:00–1:00 | Explain tenant cell and restricted vault cell |
| 1:00–2:00 | Show namespaces, workloads and ServiceAccounts |
| 2:00–3:00 | Show NetworkPolicy and explain CNI enforcement |
| 3:00–4:00 | Show Istio sidecars and STRICT mTLS |
| 4:00–5:00 | Show the vault AuthorizationPolicy and allowed SPIFFE identity |
| 5:00–7:00 | Run rogue test and show HTTP 403 |
| 7:00–9:00 | Run gateway test and show HTTP 200 |
| 9:00–10:00 | Show final policy state and summarize results |

Keep the terminal output visible during both tests. The demo must be run live against the deployed cluster, not presented as fabricated or pre-recorded test output.

---

## 15. Cleanup

When the demo and evidence collection are complete, remove the local kind cluster:

```bash
kind delete cluster
```

If a custom kind cluster name was used, specify it:

```bash
kind delete cluster --name <cluster-name>
```

This removes the local POC cluster and its workloads. It does not delete the GitHub repository.

---

## 16. Completion checklist

- [ ] Docker Engine/container runtime installed without Docker Desktop.
- [ ] Runtime version and daemon verified.
- [ ] kubectl, kind and istioctl installed and versions recorded.
- [ ] kind cluster created and node is Ready.
- [ ] NetworkPolicy-capable CNI installed and enforcement tested.
- [ ] `cell-01` and `vault-cell` namespaces created.
- [ ] Three workloads and separate ServiceAccounts deployed.
- [ ] Both clients reach the vault before security policies.
- [ ] Default-deny and cell-01 ingress NetworkPolicies applied.
- [ ] Istio sidecars injected and all three pods are 2/2 Ready.
- [ ] STRICT mTLS policy applied.
- [ ] AuthorizationPolicy allows only gateway-service identity.
- [ ] Rogue request returns HTTP 403.
- [ ] Gateway request returns HTTP 200.
- [ ] YAML files and this README committed to GitHub.
- [ ] Ten-minute live demo completed.

**Final acceptance condition:** Both service-level tests must pass with the expected HTTP status, and NetworkPolicy enforcement must be independently verified. A successful deployment alone is not sufficient evidence of zero-trust isolation.
