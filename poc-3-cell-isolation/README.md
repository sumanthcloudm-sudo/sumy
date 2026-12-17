# AccIDion POC 3 — Zero-Trust Service & Cell Isolation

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

## 3. Prerequisites and installation

This section lists the software needed, explains where to open the terminal, and provides installation and verification commands. Complete the steps in order. Do not install Kubernetes tools until the container runtime works.

### 3.1 Software required

| Software | Why this POC needs it | How to verify |
|---|---|---|
| Linux environment | Runs the local Kubernetes tools | `cat /etc/os-release` |
| Docker Engine + Docker CLI, or Docker-compatible runtime | Runs the kind Kubernetes nodes | `docker version` |
| kubectl | Creates and inspects Kubernetes resources | `kubectl version --client` |
| kind | Creates the local Kubernetes cluster | `kind version` |
| istioctl | Installs and checks Istio | `istioctl version --remote=false` |
| Calico CNI | Enforces Kubernetes NetworkPolicy in kind | `kubectl get pods -n calico-system` (after installation) |
| Internet connection | Downloads packages, images and Kubernetes components | Required during setup |

You do not need a cloud account, a paid Kubernetes service, or Docker Desktop.

### 3.2 Choose the correct terminal

| Computer | Open this terminal | Run the installation commands there |
|---|---|---|
| Windows 10/11 | Ubuntu 24.04 terminal inside WSL2 | All Linux commands in this README |
| Ubuntu Linux | Terminal | All Linux commands in this README |
| Debian Linux | Terminal | Debian-specific Docker setup, then Linux Kubernetes-tool commands |
| macOS | Terminal | Homebrew and Colima commands; use the macOS tool-install commands below |

**Windows users:** Do not run the Linux commands in PowerShell or Command Prompt. Open the Ubuntu application after WSL2 is installed. The rest of this README assumes commands are run inside that Ubuntu terminal.

### 3.3 Windows 10/11 — install WSL2 Ubuntu

Open **PowerShell as Administrator** and run:

```powershell
wsl --install -d Ubuntu-24.04
```

Restart Windows if prompted. Open **Ubuntu 24.04** from the Start menu and create your Linux username and password.

In the Ubuntu terminal, confirm the environment:

```bash
cat /etc/os-release
uname -m
```

Continue with the Docker Engine instructions in Section 3.4. Do not install Docker Desktop for this setup.

### 3.4 Install Docker Engine on Ubuntu or WSL2 Ubuntu

Run each numbered step in the Ubuntu terminal. These commands configure Docker's official Ubuntu package repository and install the Docker Engine, CLI, container runtime and plugins.

**Step 1 — Update Ubuntu and install the tools needed to add the Docker repository:**

```bash
sudo apt update
sudo apt install -y ca-certificates curl
```

**Step 2 — Create the keyring directory and download Docker's signing key:**

```bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

**Step 3 — Add Docker's official Ubuntu package repository:**

Copy and run this entire block:

```bash
echo "Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc" | sudo tee /etc/apt/sources.list.d/docker.sources > /dev/null
```

**Step 4 — Refresh the package list to include Docker packages:**

```bash
sudo apt update
```

**Step 5 — Install Docker Engine and its command-line tools:**

```bash
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

**Step 6 — Start Docker:**

For a standard Ubuntu installation:

```bash
sudo systemctl enable --now docker
```

If WSL reports that systemd is not running, start the service for the current WSL session:

```bash
sudo service docker start
```

**Step 7 — Verify Docker is installed and running:**

```bash
docker --version
docker compose version
sudo docker version
sudo docker info
sudo docker run --rm hello-world
```

If Docker commands work only with `sudo`, keep using `sudo docker` in the remaining commands. Adding a user to the `docker` group grants root-equivalent privileges; do not do this unless you understand and accept that security risk.

Official instructions: https://docs.docker.com/engine/install/ubuntu/

### 3.5 Debian Linux — install Docker Engine

Use Docker's Debian instructions, not the Ubuntu repository:

https://docs.docker.com/engine/install/debian/

After installation, start and verify Docker:

```bash
sudo systemctl enable --now docker
docker --version
sudo docker version
sudo docker info
sudo docker run --rm hello-world
```

### 3.6 macOS — install a local container runtime

Open **Terminal**. Install Homebrew from https://brew.sh/ if it is not already installed. Then run:

```bash
brew update
brew install docker colima
colima start --runtime docker
```

Verify:

```bash
brew --version
docker --version
colima status
docker version
docker info
docker run --rm hello-world
```

Colima provides the local container runtime used by the Docker CLI. Official information: https://github.com/abiosoft/colima

### 3.7 Install kubectl, kind and istioctl on Linux or WSL2

Run these commands in the same Ubuntu/WSL terminal where Docker works.

**Install kubectl:**

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl
sudo mkdir -p -m 755 /etc/apt/keyrings
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.32/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
sudo chmod 644 /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.32/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo chmod 644 /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update
sudo apt-get install -y kubectl
```

**Install kind:**

```bash
ARCH="$(uname -m)"
case "$ARCH" in
  x86_64) KIND_ARCH=amd64 ;;
  aarch64|arm64) KIND_ARCH=arm64 ;;
  *) echo "Unsupported CPU architecture: $ARCH"; exit 1 ;;
esac
curl -Lo ./kind "https://kind.sigs.k8s.io/dl/v0.30.0/kind-linux-$KIND_ARCH"
chmod +x ./kind
sudo install -o root -g root -m 0755 ./kind /usr/local/bin/kind
rm ./kind
```

**Install istioctl:**

Download the current Istio release using the official installer, then add its `bin` directory to PATH:

```bash
curl -L https://istio.io/downloadIstio | sh -
```

After the download finishes, enter the extracted Istio directory (the directory name begins with `istio-`) and run:

```bash
cd istio-*/
export PATH="$PWD/bin:$PATH"
istioctl version --remote=false
```

Keep this terminal open so the PATH setting remains active. For a permanent PATH setting, add the extracted Istio `bin` directory to your shell profile. Use the current official installation guide if the download script prints different instructions: https://istio.io/latest/docs/setup/install/istioctl/

**Verify all three tools:**

```bash
kubectl version --client
kind version
istioctl version --remote=false
```

Kubernetes package repository details: https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/

### 3.8 Install tools on macOS

If using macOS with Homebrew and Colima, install the Kubernetes tools with:

```bash
brew install kubectl kind istioctl
```

Verify:

```bash
kubectl version --client
kind version
istioctl version --remote=false
```

If Homebrew does not provide an `istioctl` formula for your setup, use the official Istio installation instructions: https://istio.io/latest/docs/setup/install/istioctl/

### 3.9 Final prerequisite check

Run this before creating the kind cluster:

```bash
docker version
docker info
kubectl version --client
kind version
istioctl version --remote=false
```

For Linux/WSL where Docker requires elevated access, use `sudo docker version` and `sudo docker info`.

**Do not continue until the Docker client and server are available and all three Kubernetes tools print their versions.** Record the actual output and versions in your execution notes. Do not report software as installed or tested until you have run the verification commands successfully.

---

---

## 6. Step 3 — Create the local kind cluster and install Calico

This POC needs a Kubernetes CNI that enforces NetworkPolicy. The default kind network plugin (`kindnet`) does not enforce Kubernetes NetworkPolicy. Therefore, create the kind cluster with the default CNI disabled, then install Calico before deploying the application.

Official guide: https://docs.tigera.io/calico/latest/getting-started/kubernetes/kind

### 6.1 Confirm Docker and kind are ready

Run these commands in the same terminal where you installed Docker, kubectl and kind:

```bash
docker info
kind version
kubectl version --client
```

If Docker requires elevated privileges on your Linux/WSL setup, use `sudo docker info` and continue using `sudo docker` consistently.

### 6.2 Create the kind cluster configuration file

The following configuration creates one control-plane node and two worker nodes. It disables kind's default CNI and reserves the pod network range for Calico.

Run this complete command block:

```bash
cat > kind-calico.yaml <<'EOF'
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
networking:
  disableDefaultCNI: true
  podSubnet: 192.168.0.0/16
EOF
```

Check that the file was created:

```bash
cat kind-calico.yaml
```

### 6.3 Create the Kubernetes cluster

This is the actual cluster-creation command. Run it after creating the configuration file:

```bash
kind create cluster --name accidion-poc3 --config kind-calico.yaml
```

Kind downloads the Kubernetes node image if it is not already available and starts the local cluster using Docker. This can take a few minutes.

Verify that the cluster exists and kubectl is connected to it:

```bash
kind get clusters
kubectl cluster-info
kubectl get nodes -o wide
```

The nodes may initially show `NotReady`. That is expected because the default CNI was disabled and Calico has not yet been installed.

### 6.4 Install Calico CNI

Install the Calico manifest. This example pins Calico to release `v3.31.3`; use a Calico release supported by the Kubernetes node version selected for your environment and keep the version consistent in your execution notes.

```bash
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.31.3/manifests/calico.yaml
```

Wait for Calico components to start:

```bash
kubectl get pods -A -w
```

When the Calico pods are running, press `Ctrl+C` to stop watching.

Check Calico node agents:

```bash
kubectl get pods -A -l k8s-app=calico-node
kubectl get daemonset -A
```

Check the Kubernetes nodes again:

```bash
kubectl get nodes -o wide
```

All three nodes must report `Ready`. Calico node pods must be `Running` and ready on each node.

### 6.5 Verify NetworkPolicy enforcement

Do not treat the presence of Calico pods or a NetworkPolicy resource as proof that policy enforcement works. Before continuing, run a NetworkPolicy connectivity test using the official Calico guide:

https://docs.tigera.io/calico/latest/getting-started/kubernetes/kind

The test must demonstrate that traffic prohibited by a Kubernetes NetworkPolicy is blocked, while permitted traffic succeeds. Save the actual test output in the POC execution notes.

### 6.6 Cluster verification gate

Run the final checks:

```bash
kind get clusters
kubectl cluster-info
kubectl get nodes -o wide
kubectl get pods -A
kubectl get pods -A -l k8s-app=calico-node
```

**Gate:** Continue to the namespace and application deployment steps only after the `accidion-poc3` cluster exists, all nodes are `Ready`, Calico is healthy, and NetworkPolicy enforcement has been demonstrated.

If you need to recreate the cluster, delete the existing one first:

```bash
kind delete cluster --name accidion-poc3
```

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
