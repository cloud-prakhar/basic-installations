# Helm — Installation Guide

Install `helm`, the package manager for Kubernetes, on **Windows**, **WSL2**, **macOS**, and **Linux**.

Versions current as of **2026-11-29**: Helm **v4.3.2**. The Ubuntu/WSL2 steps (§5) were run end to end on Ubuntu 24.04 and 22.04 on that date. Time: 5 minutes. Cost: free.

Jump to your platform:

| Platform | Section |
|----------|---------|
| Windows 10/11 (PowerShell) | [§4 Windows](#4-windows) |
| WSL2 **or** Ubuntu (22.04 / 24.04, desktop, server, EC2) | [§5 WSL2 and Ubuntu](#5-wsl2-and-ubuntu) |
| macOS (Intel and Apple Silicon) | [§6 macOS](#6-macos) |
| Other Linux (Fedora, RHEL, Amazon Linux, Arch, …) | [§7 Linux](#7-linux-other-distributions) |

---

## Contents

1. [What Helm is](#1-what-helm-is)
2. [Helm 4 vs Helm 3](#2-helm-4-vs-helm-3)
3. [Before you start](#3-before-you-start)
4. [Windows](#4-windows)
5. [WSL2 and Ubuntu](#5-wsl2-and-ubuntu)
6. [macOS](#6-macos)
7. [Linux (other distributions)](#7-linux-other-distributions)
8. [Verify the installation](#8-verify-the-installation)
9. [First use: add a repository and install a chart](#9-first-use-add-a-repository-and-install-a-chart)
10. [Optional: shell completion](#10-optional-shell-completion)
11. [Upgrade and uninstall](#11-upgrade-and-uninstall)
12. [Troubleshooting](#12-troubleshooting)

---

## 1. What Helm is

Deploying a real application to Kubernetes usually means a pile of YAML files — Deployments, Services, ConfigMaps, Secrets, Ingresses — with values that change between environments.

Helm bundles that pile into a **chart**: a versioned package of templated YAML plus a `values.yaml` of settings you can override. You install a chart the way you install an app with `apt` or `brew`:

```bash
helm install my-web podinfo/podinfo --set replicaCount=2
```

Key words:

| Term | Meaning |
|------|---------|
| **Chart** | A package: templates + default values |
| **Repository** | A place charts are published (an HTTP index or an OCI registry) |
| **Release** | One installed copy of a chart in a cluster, with a name you choose (`my-web` above) |
| **Values** | The settings you override per release (`--set` or `-f my-values.yaml`) |

Helm is **client-only**. It uses the same kubeconfig and current context as `kubectl`, so whatever cluster `kubectl config current-context` shows is where Helm installs things. There is nothing to install inside the cluster.

---

## 2. Helm 4 vs Helm 3

Helm **4** was released in November 2025 and is the current major version. Everything in this guide installs Helm 4.

- **For learners: use Helm 4.** Day-to-day commands (`install`, `upgrade`, `list`, `uninstall`, `repo add`) are the same as Helm 3. Existing Helm 3 charts and releases keep working.
- Helm 3 still receives security fixes for a while. Stay on it only if a course, team, or CI pipeline explicitly requires it — each section shows how to pin a version.
- If a tutorial uses the old install script `get-helm-3`, that script installs Helm **3**. This guide uses `get-helm-4`.
- Anything mentioning **Tiller** or `helm init` is from Helm **2** (retired in 2020). Ignore that material.

---

## 3. Before you start

1. **Install kubectl first** — [kubectl.md](./kubectl.md). Helm does not strictly need the `kubectl` binary, but you will need it to look at what Helm deployed, and you need a kubeconfig for Helm to reach a cluster.
2. **Know your architecture** for manual downloads: `uname -m` (Linux/macOS/WSL) → `x86_64` = `amd64`, `aarch64`/`arm64` = `arm64`. On Windows, `$env:PROCESSOR_ARCHITECTURE` → `AMD64` = `amd64`, `ARM64` = `arm64`.

---

## 4. Windows

Pick **one** method. **winget** is recommended.

### Option A — winget (recommended)

```powershell
# PowerShell
winget install -e --id Helm.Helm
```

Close and reopen PowerShell so the new `PATH` applies.

### Option B — Chocolatey

```powershell
# PowerShell (Administrator)
choco install kubernetes-helm -y
```

The Chocolatey package is called `kubernetes-helm`, not `helm`.

### Option C — Scoop

```powershell
# PowerShell
scoop install helm
```

### Option D — Manual download

```powershell
# PowerShell
$Version = (Invoke-RestMethod https://get.helm.sh/helm-latest-version).Trim()   # or e.g. "v3.19.2" to pin
$Arch    = if ($env:PROCESSOR_ARCHITECTURE -eq "ARM64") { "arm64" } else { "amd64" }
$Zip     = "helm-$Version-windows-$Arch.zip"
$Dest    = "$env:USERPROFILE\bin"

New-Item -ItemType Directory -Force -Path $Dest | Out-Null
Set-Location $env:TEMP
curl.exe -sLO "https://get.helm.sh/$Zip"
curl.exe -sLO "https://get.helm.sh/$Zip.sha256sum"
```

**Verify the checksum:**

```powershell
# PowerShell
$expected = ((Get-Content "$Zip.sha256sum") -split '\s+')[0]
$actual   = (Get-FileHash $Zip -Algorithm SHA256).Hash
if ($actual -eq $expected) { "Checksum OK" } else { "CHECKSUM MISMATCH - delete and download again" }
```

**Expected output:** `Checksum OK`.

**Extract, install, add to `PATH`:**

```powershell
# PowerShell
Expand-Archive -Force $Zip -DestinationPath helm-tmp
Move-Item -Force "helm-tmp\windows-$Arch\helm.exe" "$Dest\helm.exe"
Remove-Item -Recurse -Force helm-tmp, $Zip, "$Zip.sha256sum"

$userPath = [Environment]::GetEnvironmentVariable("Path", "User")
if ($userPath -notlike "*$Dest*") {
    [Environment]::SetEnvironmentVariable("Path", "$userPath;$Dest", "User")
}
```

Close and reopen PowerShell.

> [!NOTE]
> Use `curl.exe`, not `curl` — in Windows PowerShell 5.1, `curl` is an alias for `Invoke-WebRequest`.

➡️ Now go to [§8 Verify](#8-verify-the-installation).

---

## 5. WSL2 and Ubuntu

This section is complete on its own: **WSL2 users and Ubuntu users (desktop, server, or EC2) follow only this section.** Every command and output below was tested on Ubuntu **24.04** and **22.04** on 2026-11-29.

On WSL2, run everything in your **WSL terminal**, not PowerShell, and install Helm **inside** Ubuntu even if Windows already has it (§5.5).

Pick **one** of Option A or B.

| | Option A — install script | Option B — apt repository |
|---|---|---|
| Gets you | The **newest** release (v4.3.2 at time of testing) | The repository's current build — lagged slightly (v4.3.0 at time of testing) |
| Upgrades | Re-run the script | Automatic with `sudo apt upgrade` |
| Installs to | `/usr/local/bin/helm` | `/usr/bin/helm` |
| Best for | Learners who want the latest | Servers / machines you keep patched with apt |

### 5.1 Option A — official install script (recommended)

The Helm project's script finds the right build for your CPU, **verifies its checksum**, and installs it. Download it first so you can read it before running — a good habit with any install script:

```bash
# Ubuntu / WSL terminal
sudo apt-get install -y curl git
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-4
chmod 700 get_helm.sh
./get_helm.sh
rm get_helm.sh
```

`git` is not needed to install Helm, but without it the script prints `[WARNING] Could not find git. It is required for plugin installation.` — installing it first avoids the scare and lets you use Helm plugins later.

**Expected output:**

```text
Downloading https://get.helm.sh/helm-v4.3.2-linux-amd64.tar.gz
Verifying checksum... Done.
Preparing to install helm into /usr/local/bin
helm installed into /usr/local/bin/helm
```

It asks for your `sudo` password to write to `/usr/local/bin`.

**Variations:**

```bash
# Pin a version (e.g. a course that requires Helm 3)
./get_helm.sh --version v3.19.2

# No sudo: install into your home folder. The folder MUST exist first,
# otherwise the script fails with "Failed to install helm".
mkdir -p ~/.local/bin
HELM_INSTALL_DIR=$HOME/.local/bin USE_SUDO=false ./get_helm.sh
```

`~/.local/bin` is on your `PATH` automatically on Ubuntu once it exists — open a new terminal after creating it.

### 5.2 Option B — apt repository

```bash
# Ubuntu / WSL terminal
sudo apt-get update
sudo apt-get install -y curl gpg apt-transport-https

# 1. Add the repository's signing key
curl -fsSL https://packages.buildkite.com/helm-linux/helm-debian/gpgkey \
  | gpg --dearmor | sudo tee /usr/share/keyrings/helm.gpg > /dev/null

# 2. Add the repository
echo "deb [signed-by=/usr/share/keyrings/helm.gpg] https://packages.buildkite.com/helm-linux/helm-debian/any/ any main" \
  | sudo tee /etc/apt/sources.list.d/helm-stable-debian.list

# 3. Install
sudo apt-get update
sudo apt-get install -y helm
```

> [!WARNING]
> Older guides use `https://baltocdn.com/helm/stable/debian/`. That repository has been **retired**; `apt-get update` fails on it. If you have it in `/etc/apt/sources.list.d/`, delete that file first.

> [!TIP]
> **Do not mix A and B.** With both, `/usr/local/bin/helm` (script) wins over `/usr/bin/helm` (apt), and `apt upgrade` seems to do nothing. To switch from A to B: `sudo rm /usr/local/bin/helm && hash -r`.

### 5.3 Verify

```bash
# Ubuntu / WSL terminal
hash -r                 # forget old command locations (only matters if you switched methods)
type -a helm
helm version --short
```

**Expected output — Option A:**

```text
helm is /usr/local/bin/helm
v4.3.2+g8346aaa
```

**Expected output — Option B:**

```text
helm is /usr/sbin/helm
helm is /usr/bin/helm
helm is /sbin/helm
helm is /bin/helm
v4.3.0+gbec5b06
```

Four lines for one program is normal on Ubuntu: `/bin` and `/sbin` are links into `/usr`, and the apt package adds a `/usr/sbin/helm` link. They all point at the same file.

Then check that Helm can reach its chart repositories (works without a cluster):

```bash
helm repo add podinfo https://stefanprodan.github.io/podinfo
helm repo update
```

**Expected output:**

```text
"podinfo" has been added to your repositories
...
Update Complete. ⎈Happy Helming!⎈
```

And, before you have a cluster, this error is **expected**:

```bash
helm list --all-namespaces
```

```text
Error: kubernetes cluster unreachable: Get "http://localhost:8080/version": dial tcp 127.0.0.1:8080: connect: connection refused
```

Helm is fine — there is no cluster or kubeconfig yet. Once `kubectl get nodes` works, `helm list` will too.

### 5.4 Tab completion

```bash
# Ubuntu / WSL terminal
sudo apt-get install -y bash-completion
echo 'source <(helm completion bash)' >> ~/.bashrc
source ~/.bashrc
```

Test: `helm ins<Tab>` → `helm install`.

### 5.5 WSL2 only: Windows and WSL are separate

Skip this on native Ubuntu.

| Thing | In WSL | On Windows |
|-------|--------|------------|
| The program | `helm` (Linux) | `helm.exe` — visible from WSL only under that name |
| Which cluster it talks to | `~/.kube/config` | `%USERPROFILE%\.kube\config` |
| Repositories you added | `~/.config/helm/` | `%APPDATA%\helm\` |
| Chart cache | `~/.cache/helm/` | `%TEMP%\helm\` |

So a `helm repo add` done in PowerShell does not show up in WSL, and a cluster created from Windows is invisible to WSL Helm until you share the kubeconfig — see [kubectl.md §9.3](./kubectl.md#93-sharing-one-kubeconfig-between-windows-and-wsl2). Do not alias `helm=helm.exe`.

➡️ Done. Next: [§9 — install your first chart](#9-first-use-add-a-repository-and-install-a-chart) once you have a cluster.

---

## 6. macOS

### Option A — Homebrew (recommended)

```bash
# Terminal
brew install helm
```

To pin Helm 3 instead: `brew install helm@3` (then follow the `PATH` hint Homebrew prints).

### Option B — Official install script

Works the same as on Linux — see [§7 Option A](#option-a--official-install-script-any-distro-recommended). It detects macOS and Apple Silicon automatically.

### Option C — Manual download

```bash
# Terminal
VERSION=$(curl -sL https://get.helm.sh/helm-latest-version)    # or VERSION=v3.19.2 to pin
ARCH=$(uname -m | sed 's/x86_64/amd64/')
FILE="helm-${VERSION}-darwin-${ARCH}.tar.gz"

curl -sLO "https://get.helm.sh/${FILE}"
curl -sLO "https://get.helm.sh/${FILE}.sha256sum"
shasum -a 256 --check "${FILE}.sha256sum"
```

**Expected output:** `helm-v4.3.2-darwin-arm64.tar.gz: OK`.

```bash
# Terminal
tar -xzf "${FILE}"
sudo mv "darwin-${ARCH}/helm" /usr/local/bin/helm
rm -rf "darwin-${ARCH}" "${FILE}" "${FILE}.sha256sum"
```

➡️ Now go to [§8 Verify](#8-verify-the-installation).

---

## 7. Linux (other distributions)

**On Ubuntu or Debian? Use [§5 WSL2 and Ubuntu](#5-wsl2-and-ubuntu) instead.**

### Option A — Official install script (any distro, recommended)

The Helm project's script downloads the latest release for your OS and architecture, **verifies its checksum**, and installs it to `/usr/local/bin`.

Download it first so you can read it before running it — a good habit for any `curl | bash` style installer:

```bash
# Terminal
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-4
less get_helm.sh            # optional: read it; press q to quit
chmod 700 get_helm.sh
./get_helm.sh
rm get_helm.sh
```

**Expected output** (version will differ):

```text
Downloading https://get.helm.sh/helm-v4.3.2-linux-amd64.tar.gz
Verifying checksum... Done.
Preparing to install helm into /usr/local/bin
helm installed into /usr/local/bin/helm
```

It asks for your `sudo` password to write to `/usr/local/bin`.

Script options:

```bash
./get_helm.sh --version v3.19.2                          # pin a specific version (here, Helm 3)
mkdir -p ~/.local/bin && HELM_INSTALL_DIR=$HOME/.local/bin USE_SUDO=false ./get_helm.sh   # install without sudo (folder must exist)
```

### Option B — dnf (Fedora)

```bash
# Terminal
sudo dnf install -y helm
```

Fedora's own package can trail the latest release by a few weeks. On RHEL / Rocky / Amazon Linux, use Option A or C.

### Option C — Manual download

```bash
# Terminal
VERSION=$(curl -sL https://get.helm.sh/helm-latest-version)    # or VERSION=v3.19.2 to pin
ARCH=$(uname -m | sed 's/x86_64/amd64/; s/aarch64/arm64/')
FILE="helm-${VERSION}-linux-${ARCH}.tar.gz"

curl -sLO "https://get.helm.sh/${FILE}"
curl -sLO "https://get.helm.sh/${FILE}.sha256sum"
sha256sum --check "${FILE}.sha256sum"
```

**Expected output:** `helm-v4.3.2-linux-amd64.tar.gz: OK`.

```bash
# Terminal
tar -xzf "${FILE}"
sudo install -m 0755 "linux-${ARCH}/helm" /usr/local/bin/helm
rm -rf "linux-${ARCH}" "${FILE}" "${FILE}.sha256sum"
```

### Option D — Snap

```bash
sudo snap install helm --classic
```

➡️ Now go to [§8 Verify](#8-verify-the-installation).

---

## 8. Verify the installation

Same on every platform:

```bash
helm version --short
```

**Expected output:**

```text
v4.3.2+g8346aaa
```

A version starting with `v4.` (or `v3.` if you pinned Helm 3) and no error = installed.

Check that Helm can reach your cluster (needs a running cluster — skip this if you do not have one yet):

```bash
helm list --all-namespaces
```

**Expected output:** a header line `NAME  NAMESPACE  REVISION ...` and probably no rows. An error like `kubernetes cluster unreachable` means Helm is fine but there is no working kubeconfig — see §12.

---

## 9. First use: add a repository and install a chart

A two-minute smoke test against a running local cluster (Minikube or Kind from the [cluster guides](../kubernetes-cluster-setup/)). It uses **podinfo**, a tiny demo web app built for exactly this kind of test.

```bash
# 1. Make sure you're on the cluster you expect
kubectl config current-context

# 2. Add a chart repository and refresh its index
helm repo add podinfo https://stefanprodan.github.io/podinfo
helm repo update

# 3. Install a release called "hello" into its own namespace
helm install hello podinfo/podinfo --namespace helm-test --create-namespace

# 4. See it
helm list -n helm-test
kubectl get pods -n helm-test
```

**Expected output** of `helm list`: one row, `hello  helm-test  1  ...  deployed  podinfo-x.y.z  x.y.z`. The pod should reach `Running` within a minute.

Try it in a browser:

```bash
kubectl port-forward -n helm-test svc/hello-podinfo 9898:9898
# open http://localhost:9898 — press Ctrl+C to stop
```

Many charts are also published to **OCI registries**, which need no `repo add`:

```bash
helm install hello2 oci://ghcr.io/stefanprodan/charts/podinfo -n helm-test
```

**Clean up:**

```bash
helm uninstall hello hello2 -n helm-test
kubectl delete namespace helm-test
```

---

## 10. Optional: shell completion

**Bash (Linux / WSL2):**

```bash
echo 'source <(helm completion bash)' >> ~/.bashrc && source ~/.bashrc
```

**Zsh (macOS):**

```bash
echo 'source <(helm completion zsh)' >> ~/.zshrc && source ~/.zshrc
```

If you get `command not found: compdef`, add `autoload -Uz compinit && compinit` **above** that line in `~/.zshrc`.

**PowerShell (Windows):**

```powershell
if (!(Test-Path $PROFILE)) { New-Item -ItemType File -Force -Path $PROFILE | Out-Null }
Add-Content $PROFILE 'helm completion powershell | Out-String | Invoke-Expression'
. $PROFILE
```

---

## 11. Upgrade and uninstall

| Installed with | Upgrade | Uninstall |
|----------------|---------|-----------|
| winget | `winget upgrade -e --id Helm.Helm` | `winget uninstall -e --id Helm.Helm` |
| Chocolatey | `choco upgrade kubernetes-helm -y` | `choco uninstall kubernetes-helm -y` |
| Scoop | `scoop update helm` | `scoop uninstall helm` |
| Windows manual | Re-run §4 Option D | Delete `%USERPROFILE%\bin\helm.exe` |
| Homebrew | `brew upgrade helm` | `brew uninstall helm` |
| Install script / manual (Linux, macOS) | Re-run the script or download steps | `sudo rm /usr/local/bin/helm` |
| apt (Ubuntu / WSL2) | `sudo apt-get update && sudo apt-get install --only-upgrade helm` | `sudo apt-get remove -y helm` |
| dnf | `sudo dnf upgrade helm` | `sudo dnf remove -y helm` |
| Snap | `sudo snap refresh helm` | `sudo snap remove helm` |

**Uninstalling the `helm` binary does not remove anything from your clusters.** Releases you installed keep running. Remove them first with `helm uninstall <release> -n <namespace>` if you want them gone.

To also remove Helm's local settings and caches:

```bash
# Linux / WSL2
rm -rf ~/.config/helm ~/.cache/helm ~/.local/share/helm
# macOS
rm -rf ~/Library/Preferences/helm ~/Library/Caches/helm ~/Library/helm
```

```powershell
# Windows
Remove-Item -Recurse -Force "$env:APPDATA\helm", "$env:TEMP\helm" -ErrorAction SilentlyContinue
```

---

## 12. Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `helm: command not found` / `'helm' is not recognized` | Not on `PATH`, or terminal opened before installing | Open a new terminal; check the install folder is on `PATH` |
| `Error: kubernetes cluster unreachable: Get "http://localhost:8080/version"` | No kubeconfig, or the cluster is stopped | Run `kubectl get nodes` — fix that first; Helm uses the same config |
| `Error: kubernetes cluster unreachable: ... connection refused` (with a real server address) | Wrong context, or cluster stopped | `kubectl config current-context`; start the cluster |
| `WARNING: Kubernetes configuration file is group-readable. This is insecure.` | Loose permissions on `~/.kube/config` | `chmod 600 ~/.kube/config` |
| `Error: INSTALLATION FAILED: cannot re-use a name that is still in use` | A release with that name already exists in that namespace | Pick another name, or `helm upgrade --install` |
| `Error: repo podinfo not found` | Repository not added in *this* environment (common in WSL vs Windows) | `helm repo add ...` then `helm repo update` |
| apt: `Could not resolve 'baltocdn.com'` / `404` | Retired Helm apt repository | Delete the old `.list` file; §5.2 |
| `Failed to install helm` from the script with `USE_SUDO=false` | `HELM_INSTALL_DIR` folder does not exist | `mkdir -p ~/.local/bin` first (§5.1) |
| `[WARNING] Could not find git` from the script | `git` not installed | Harmless for installing; `sudo apt-get install -y git` to use plugins |
| `bash: /usr/local/bin/helm: No such file or directory` after switching method | bash remembers the old location | `hash -r` or open a new terminal |
| apt install shows an older version than helm.sh | The apt repository trails releases slightly | Expected; use §5.1 if you need the newest |
| `helm version` shows `v3.x` after following this guide | Used `get-helm-3`, or an old copy earlier on `PATH` | `type -a helm` (Linux/macOS) or `Get-Command helm -All` (Windows); remove the old one |
| Anything mentioning `Tiller` or `helm init` | Helm 2 tutorial | Ignore — not needed since Helm 3 |
| `cannot execute binary file: Exec format error` | Wrong architecture downloaded | Check `uname -m`, re-download |

---

**Official reference:** <https://helm.sh/docs/intro/install/>
