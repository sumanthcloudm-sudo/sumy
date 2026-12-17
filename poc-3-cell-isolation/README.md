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

Complete the following steps in order. Do not skip ahead: first verify the tools, then write the cluster configuration, create the cluster, install Calico, and verify the cluster.

The default kind network plugin (`kindnet`) does not enforce Kubernetes NetworkPolicy. This POC disables that default plugin and installs Calico as the NetworkPolicy-capable CNI.

Official Calico guide: https://docs.tigera.io/calico/latest/getting-started/kubernetes/kind

### 6.1 Step 1 — Install and verify the required tools

Open the same terminal where Docker and `kubectl` are installed. The `kind` command must also be installed before you can create a kind cluster.

**1. Check Docker:**

```bash
docker info
```

Confirm that the output includes Docker server information. If this command fails with a permission error, configure Docker access for your user before continuing. The `kind` command must be able to access the same Docker daemon.

**2. Check whether kind is installed:**

```bash
kind version
```

If the terminal reports `kind: command not found`, install it before continuing.

For Ubuntu, Debian or WSL2 Ubuntu, install kind with:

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

For macOS with Homebrew, install kind with:

```bash
brew install kind
```

For Windows, run the Linux installation commands inside your WSL2 Ubuntu terminal, not in PowerShell.

After installation, verify kind:

```bash
kind version
```

**3. Check kubectl:**

```bash
kubectl version --client
```

If `kubectl` is not installed, follow the installation instructions in Section 3.7 (Linux/WSL2) or Section 3.8 (macOS), then return here.

**Ready to continue:** Docker must show server information, `kind version` must print the installed version, and `kubectl version --client` must print the client version. Do not create the cluster until all three checks pass.

### 6.2 Step 2 — Create the kind configuration file

Run this command to create a file named `kind-calico.yaml` in your current directory:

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

The file defines one control-plane node and two worker nodes. It disables kind's default CNI so Calico can be installed.

**Check that the file was created correctly:**

```bash
cat kind-calico.yaml
```

Make sure the output shows the complete YAML configuration above, including `podSubnet: 192.168.0.0/16`.

### 6.3 Step 3 — Create the kind cluster

Only after Step 2 succeeds, run:

```bash
kind create cluster --name accidion-poc3 --config kind-calico.yaml
```

Wait for kind to finish. It will create the Kubernetes nodes as Docker containers. This may take several minutes on the first run because the node image may need to be downloaded.

**Check that the cluster was created:**

```bash
kind get clusters
```

Expected cluster name:

```text
accidion-poc3
```

**Check the Kubernetes API connection:**

```bash
kubectl cluster-info
```

**Check the nodes:**

```bash
kubectl get nodes -o wide
```

At this point, nodes may show `NotReady`. This is normal because the default CNI is disabled and Calico has not been installed yet.

### 6.4 Step 4 — Install Calico

Apply the Calico manifest. This example uses Calico `v3.31.3`; use a release compatible with the Kubernetes version in your kind node image.

```bash
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.31.3/manifests/calico.yaml
```

Wait for the Calico pods to start:

```bash
kubectl get pods -A -w
```

Keep this command running and wait for the Calico pods to show `Running` and ready. Press `Ctrl+C` after they have started.

### 6.5 Step 5 — Verify Calico and cluster readiness

Check Calico node agents:

```bash
kubectl get pods -A -l k8s-app=calico-node
```

Check all cluster nodes:

```bash
kubectl get nodes -o wide
```

All three nodes must show `Ready`.

Check all pods:

```bash
kubectl get pods -A
```

Confirm the Calico components are healthy and no required pod is stuck in `Pending`, `CrashLoopBackOff` or `Error`.

### 6.6 Step 6 — Prove NetworkPolicy enforcement

Before deploying the POC workloads, perform the Calico NetworkPolicy enforcement test described in the official guide:

https://docs.tigera.io/calico/latest/getting-started/kubernetes/kind

The test must show that traffic allowed by a policy succeeds and traffic denied by a policy is blocked. Save the actual test output as POC evidence. Merely seeing Calico pods or a NetworkPolicy object is not enough.

### 6.7 Final check — Confirm the cluster is ready for the POC

Run these commands:

```bash
kind get clusters
kubectl cluster-info
kubectl get nodes -o wide
kubectl get pods -A
```

**Proceed to Step 1 (create the two application namespaces and sample workloads) only when:**

- The `accidion-poc3` cluster exists.
- The control-plane and both worker nodes show `Ready`.
- Calico components are healthy.
- NetworkPolicy enforcement has been demonstrated.

To delete this cluster and start again, run:

```bash
kind delete cluster --name accidion-poc3
```

---

## 7. Step 1 — Create the two cells and deploy the sample workloads

In this step, create the two Kubernetes namespaces, give each workload its own ServiceAccount, and deploy the vault HTTP service plus the two test clients.

### 7.1 Create the namespaces

Run:

```bash
kubectl create namespace cell-01
kubectl create namespace vault-cell
kubectl get namespaces
```

### 7.2 Create one ServiceAccount for each workload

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

### 7.3 Deploy the vault service and test clients

The vault uses NGINX as a simple HTTP responder on port 80. The two client pods use a curl image and stay running so you can execute curl commands inside them.

Copy and run this complete manifest:

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: vault-service
  namespace: vault-cell
spec:
  replicas: 1
  selector:
    matchLabels:
      app: vault-service
  template:
    metadata:
      labels:
        app: vault-service
    spec:
      serviceAccountName: vault-service
      containers:
        - name: nginx
          image: nginx:1.27.5-alpine
          ports:
            - name: http
              containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: vault-service
  namespace: vault-cell
spec:
  selector:
    app: vault-service
  ports:
    - name: http
      port: 80
      targetPort: 80
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: gateway-service
  namespace: cell-01
spec:
  replicas: 1
  selector:
    matchLabels:
      app: gateway-service
  template:
    metadata:
      labels:
        app: gateway-service
    spec:
      serviceAccountName: gateway-service
      containers:
        - name: curl
          image: curlimages/curl:8.12.1
          command: ["sh", "-c", "sleep 360000"]
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: rogue-service
  namespace: cell-01
spec:
  replicas: 1
  selector:
    matchLabels:
      app: rogue-service
  template:
    metadata:
      labels:
        app: rogue-service
    spec:
      serviceAccountName: rogue-service
      containers:
        - name: curl
          image: curlimages/curl:8.12.1
          command: ["sh", "-c", "sleep 360000"]
EOF
```

Wait for all three deployments:

```bash
kubectl rollout status deployment/vault-service -n vault-cell
kubectl rollout status deployment/gateway-service -n cell-01
kubectl rollout status deployment/rogue-service -n cell-01
```

Check the pods and Service:

```bash
kubectl get pods -n cell-01
kubectl get pods,services -n vault-cell
```

### 7.4 Confirm baseline connectivity before applying security

Both clients must reach the vault before any NetworkPolicy or Istio authorization policy is applied. This confirms that the test setup works.

**Gateway baseline:**

```bash
kubectl exec -n cell-01 deploy/gateway-service -- curl -i --max-time 10 http://vault-service.vault-cell.svc.cluster.local
```

**Rogue baseline:**

```bash
kubectl exec -n cell-01 deploy/rogue-service -- curl -i --max-time 10 http://vault-service.vault-cell.svc.cluster.local
```

**Expected result:** Both requests return HTTP `200 OK` and show the NGINX welcome page.

Do not continue until both baseline requests succeed.

---

## 8. Step 2 — Apply Layer 1: default-deny Kubernetes NetworkPolicy

This layer protects the vault namespace at the network level. It denies ingress to vault pods by default, then permits TCP port 80 from pods in namespace `cell-01`.

**Important:** Both `gateway-service` and `rogue-service` are in `cell-01`, so both are allowed through this network layer. The next layer, Istio authorization, distinguishes their identities. The kind cluster must have a NetworkPolicy-enforcing CNI such as Calico installed and verified in Step 3 of the cluster setup.

### 8.1 Create and apply the NetworkPolicy

Run this complete command:

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: vault-default-deny-ingress
  namespace: vault-cell
spec:
  podSelector: {}
  policyTypes:
    - Ingress
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-cell-01-to-vault
  namespace: vault-cell
spec:
  podSelector:
    matchLabels:
      app: vault-service
  policyTypes:
    - Ingress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: cell-01
      ports:
        - protocol: TCP
          port: 80
EOF
```

### 8.2 Verify the policies

```bash
kubectl get networkpolicy -n vault-cell
kubectl describe networkpolicy vault-default-deny-ingress -n vault-cell
kubectl describe networkpolicy allow-cell-01-to-vault -n vault-cell
```

Re-run both client requests from Step 1. Both should still return HTTP `200`, because both clients are in the allowed namespace.

To prove the namespace boundary, also test from a temporary pod in a different namespace (not `cell-01`). That request must be blocked by the NetworkPolicy. Only count this as evidence if Calico NetworkPolicy enforcement has already been verified.

**Gate:** Do not continue until the policies are present and the expected allowed/blocked network paths have been tested.

---

## 9. Step 3 — Apply Layer 2: Istio STRICT mTLS and workload identity authorization

NetworkPolicy allows traffic from the whole `cell-01` namespace. Istio now enforces which workload identity may call the vault: only the gateway ServiceAccount is authorized.

### 9.1 Install Istio

Install the minimal Istio profile:

```bash
istioctl install --set profile=minimal -y
```

Check the Istio control-plane pod:

```bash
kubectl get pods -n istio-system
```

Wait until the Istio control-plane pod is Ready before continuing.

### 9.2 Enable automatic sidecar injection

Label both namespaces:

```bash
kubectl label namespace cell-01 istio-injection=enabled --overwrite
kubectl label namespace vault-cell istio-injection=enabled --overwrite
```

Restart all three deployments so Kubernetes recreates their pods with Istio sidecars:

```bash
kubectl rollout restart deployment/gateway-service -n cell-01
kubectl rollout restart deployment/rogue-service -n cell-01
kubectl rollout restart deployment/vault-service -n vault-cell
```

Wait for each rollout:

```bash
kubectl rollout status deployment/gateway-service -n cell-01
kubectl rollout status deployment/rogue-service -n cell-01
kubectl rollout status deployment/vault-service -n vault-cell
```

Verify that each application pod has two ready containers (the application container and `istio-proxy`):

```bash
kubectl get pods -n cell-01
kubectl get pods -n vault-cell
istioctl proxy-status
```

Do not continue unless all three application pods show `2/2` Ready and the proxies are healthy.

### 9.3 Enforce STRICT mutual TLS on the vault

Create the PeerAuthentication policy:

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: vault-strict-mtls
  namespace: vault-cell
spec:
  mtls:
    mode: STRICT
EOF
```

Verify:

```bash
kubectl get peerauthentication -n vault-cell
kubectl describe peerauthentication vault-strict-mtls -n vault-cell
```

### 9.4 Allow only the gateway workload identity

Create an AuthorizationPolicy selecting the vault pods and allowing only the gateway ServiceAccount's SPIFFE principal:

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: vault-access-policy
  namespace: vault-cell
spec:
  selector:
    matchLabels:
      app: vault-service
  action: ALLOW
  rules:
    - from:
        - source:
            principals:
              - cluster.local/ns/cell-01/sa/gateway-service
EOF
```

Verify:

```bash
kubectl get authorizationpolicy -n vault-cell
kubectl describe authorizationpolicy vault-access-policy -n vault-cell
```

An Istio `ALLOW` policy denies requests to the selected vault workload when the caller does not match an allow rule. Do not add a broad namespace-level allow rule.

---

## 10. Step 4 — Run the acceptance tests and prepare the Day 5 demo

Run both tests after NetworkPolicy, sidecar injection, STRICT mTLS and the AuthorizationPolicy are in place.

### Test 1 — Unauthorized client must be denied

Run:

```bash
kubectl exec -n cell-01 deploy/rogue-service -- curl -i --max-time 10 http://vault-service.vault-cell.svc.cluster.local
```

**Expected result:** HTTP `403 Forbidden`. The response should identify an Istio RBAC access-denied decision.

### Test 2 — Authorized gateway must succeed

Run:

```bash
kubectl exec -n cell-01 deploy/gateway-service -- curl -i --max-time 10 http://vault-service.vault-cell.svc.cluster.local
```

**Expected result:** HTTP `200 OK` and the NGINX welcome page.

### Inspect the final security configuration

```bash
kubectl get pods -n cell-01
kubectl get pods -n vault-cell
kubectl get networkpolicy -n vault-cell
kubectl get peerauthentication -n vault-cell
kubectl get authorizationpolicy -n vault-cell
istioctl proxy-status
istioctl analyze
```

Record the actual terminal output, date, operating system, architecture, Kubernetes version, kind version, Calico version and Istio version. Do not use expected results as if they were observed results.

**Final acceptance criteria:**

- [ ] Both clients reached the vault before security policies were applied.
- [ ] NetworkPolicy blocks traffic from outside the permitted namespace.
- [ ] All three workloads have ready Istio sidecars.
- [ ] Vault STRICT mTLS is active.
- [ ] Rogue request returns HTTP `403` with RBAC access denied.
- [ ] Gateway request returns HTTP `200`.

---

## 11. Ten-minute live demonstration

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

## 12. Cleanup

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

## 13. Completion checklist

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
