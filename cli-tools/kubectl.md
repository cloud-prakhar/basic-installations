# kubectl — Installation Guide

Install `kubectl`, the Kubernetes command-line tool, on **Windows**, **WSL2**, **macOS**, and **Linux**.

Versions current as of **2026-11-29**: kubectl **v1.37.3**. Time: 5 minutes. Cost: free.

Jump to your platform:

| Platform | Section |
|----------|---------|
| Windows 10/11 (PowerShell) | [§3 Windows](#3-windows) |
| WSL2 (Ubuntu on Windows) | [§4 WSL2](#4-wsl2) |
| macOS (Intel and Apple Silicon) | [§5 macOS](#5-macos) |
| Linux (Ubuntu/Debian, Fedora/RHEL, any distro) | [§6 Linux](#6-linux) |

---

## Contents

1. [What kubectl is](#1-what-kubectl-is)
2. [Before you start: versions and architecture](#2-before-you-start-versions-and-architecture)
3. [Windows](#3-windows)
4. [WSL2](#4-wsl2)
5. [macOS](#5-macos)
6. [Linux](#6-linux)
7. [Verify the installation](#7-verify-the-installation)
8. [Optional: shell completion and an alias](#8-optional-shell-completion-and-an-alias)
9. [Where kubectl looks for clusters (kubeconfig)](#9-where-kubectl-looks-for-clusters-kubeconfig)
10. [Upgrade and uninstall](#10-upgrade-and-uninstall)
11. [Troubleshooting](#11-troubleshooting)

---

## 1. What kubectl is

`kubectl` (say "kube-control" or "kube-C-T-L" — both are fine) is the client you use to talk to **any** Kubernetes cluster: Minikube, Kind, kubeadm, Amazon EKS, or anything else.

It does not run a cluster. It sends requests to a cluster's API server, using the address and credentials stored in a file called a **kubeconfig** (§9). So installing kubectl on its own gives you a working tool with nothing to talk to yet — that is expected.

```text
 you ──▶ kubectl ──(reads ~/.kube/config)──▶ Kubernetes API server ──▶ cluster
```

You need kubectl for every guide in [`kubernetes-cluster-setup/`](../kubernetes-cluster-setup/), and Helm (see [helm.md](./helm.md)) uses the same kubeconfig.

---

## 2. Before you start: versions and architecture

### 2.1 Version skew

kubectl is supported within **one minor version** of the cluster it talks to. A v1.37 kubectl works with v1.36, v1.37, and v1.38 clusters.

- Installing the **latest stable** release (what every command below does) is the right default.
- If you will work with an older cluster — for example an EKS cluster pinned to 1.35 — install a matching version instead. Each method below shows how to pin.

Check the current stable version at any time:

```bash
curl -L -s https://dl.k8s.io/release/stable.txt
```

**Expected output:** a version string such as `v1.37.3`.

### 2.2 Know your CPU architecture

Manual downloads need the right binary.

| You have | Architecture name used in download URLs |
|----------|----------------------------------------|
| Most Windows PCs, Intel Macs, most Linux PCs and EC2 `t3`/`m5`/`c7i` | `amd64` |
| Apple Silicon Macs (M1–M5), Windows on ARM (Snapdragon), AWS Graviton (`t4g`, `m7g`) | `arm64` |

Check:

```bash
# macOS / Linux / WSL2
uname -m        # x86_64 → amd64,  aarch64 or arm64 → arm64
```

```powershell
# PowerShell
$env:PROCESSOR_ARCHITECTURE   # AMD64 → amd64,  ARM64 → arm64
```

Package managers (winget, Homebrew, apt, dnf) pick the architecture for you.

---

## 3. Windows

Pick **one** method. **winget** is recommended — it ships with Windows 10 (1809+) and Windows 11.

All commands run in **PowerShell**. A normal (non-administrator) window is fine for winget and Scoop; Chocolatey needs **Administrator**.

### Option A — winget (recommended)

```powershell
# PowerShell
winget install -e --id Kubernetes.kubectl
```

What the flags mean: `-e` = exact match on the ID, so winget does not pick a similarly named package.

**Close and reopen PowerShell** afterwards — the `PATH` change only applies to new windows.

### Option B — Chocolatey

```powershell
# PowerShell (Administrator)
choco install kubernetes-cli -y
```

### Option C — Scoop

```powershell
# PowerShell
scoop install kubectl
```

### Option D — Manual download (no package manager)

Use this on locked-down machines or when you need an exact version.

```powershell
# PowerShell
$Version = (Invoke-RestMethod https://dl.k8s.io/release/stable.txt).Trim()   # or e.g. "v1.36.4" to pin
$Arch    = if ($env:PROCESSOR_ARCHITECTURE -eq "ARM64") { "arm64" } else { "amd64" }
$Dest    = "$env:USERPROFILE\bin"

New-Item -ItemType Directory -Force -Path $Dest | Out-Null
curl.exe -Lo "$Dest\kubectl.exe" "https://dl.k8s.io/release/$Version/bin/windows/$Arch/kubectl.exe"
curl.exe -Lo "$Dest\kubectl.exe.sha256" "https://dl.k8s.io/release/$Version/bin/windows/$Arch/kubectl.exe.sha256"
```

**Verify the download is not corrupted or tampered with:**

```powershell
# PowerShell
$expected = (Get-Content "$Dest\kubectl.exe.sha256").Trim()
$actual   = (Get-FileHash "$Dest\kubectl.exe" -Algorithm SHA256).Hash
if ($actual -eq $expected) { "Checksum OK" } else { "CHECKSUM MISMATCH - delete the file and download again" }
Remove-Item "$Dest\kubectl.exe.sha256"
```

**Expected output:** `Checksum OK`. (The comparison is case-insensitive in PowerShell, so upper/lower case hex does not matter.)

**Add the folder to your user `PATH`** (one time only):

```powershell
# PowerShell
$userPath = [Environment]::GetEnvironmentVariable("Path", "User")
if ($userPath -notlike "*$Dest*") {
    [Environment]::SetEnvironmentVariable("Path", "$userPath;$Dest", "User")
}
```

Close and reopen PowerShell.

> [!NOTE]
> Use `curl.exe`, not `curl`. In Windows PowerShell 5.1, `curl` is an alias for `Invoke-WebRequest`, which takes different arguments and fails with confusing errors.

### Windows: Docker Desktop already ships a kubectl

If Docker Desktop is installed, it puts its own `kubectl.exe` in `C:\Program Files\Docker\Docker\resources\bin`. That copy may be older than the one you just installed. Check which one wins:

```powershell
# PowerShell
Get-Command kubectl -All | Select-Object Source
```

The **first** line is the one that runs. If it is the Docker one and you want yours, move your install folder above Docker's in *System Properties → Environment Variables → Path*, or uninstall one of them.

➡️ Now go to [§7 Verify](#7-verify-the-installation).

---

## 4. WSL2

WSL2 is a real Linux system. Install kubectl **inside** it using the Linux steps — a kubectl installed on the Windows side is a different program with a different config file.

### 4.1 Install

Open your WSL terminal (e.g. *Ubuntu* from the Start menu) and follow **[§6.1 Option A — direct binary](#option-a--direct-binary-any-distro-recommended)** or **[§6.2 Option B — apt](#option-b--apt-ubuntu--debian)**. Both work unchanged in WSL2.

### 4.2 Make sure the right kubectl runs

WSL2 adds your Windows `PATH` to Linux by default, and Docker Desktop's WSL integration can drop its own `kubectl` into `/usr/local/bin`. So you may end up with several. List them all:

```bash
# WSL terminal
type -a kubectl
```

**Expected output** (yours may have fewer lines):

```text
kubectl is /usr/local/bin/kubectl
kubectl is /mnt/c/Program Files/Docker/Docker/resources/bin/kubectl.exe
```

The **first** line is the one that runs. You want a Linux path (`/usr/local/bin/...` or `/usr/bin/...`), **not** a `/mnt/c/...` Windows `.exe`.

If `/usr/local/bin/kubectl` is a symlink into Docker Desktop and you would rather use your own:

```bash
# WSL terminal
ls -l /usr/local/bin/kubectl
# → ... /usr/local/bin/kubectl -> /mnt/wsl/docker-desktop/cli-tools/usr/local/bin/kubectl
```

Install with **§6.2 apt** instead (it goes to `/usr/bin/kubectl`), then make that one win by putting `/usr/bin` first or removing the symlink. Docker Desktop re-creates the symlink when it restarts, so the apt route is less fiddly.

### 4.3 Kubeconfig is separate from Windows

WSL kubectl reads `~/.kube/config` **inside Linux** (`/home/<you>/.kube/config`), not `C:\Users\<you>\.kube\config`. A cluster you set up from Windows will not appear in WSL until you point WSL at that file. See [§9.3](#93-sharing-one-kubeconfig-between-windows-and-wsl2).

➡️ Now go to [§7 Verify](#7-verify-the-installation).

---

## 5. macOS

### Option A — Homebrew (recommended)

Install Homebrew first if you do not have it: <https://brew.sh>.

```bash
# Terminal
brew install kubectl
```

Homebrew picks Intel or Apple Silicon automatically. `kubectl` and `kubernetes-cli` are the same formula.

### Option B — MacPorts

```bash
# Terminal
sudo port selfupdate && sudo port install kubectl
```

### Option C — Manual download

```bash
# Terminal
VERSION=$(curl -L -s https://dl.k8s.io/release/stable.txt)    # or VERSION=v1.36.4 to pin
ARCH=$(uname -m | sed 's/x86_64/amd64/')                       # arm64 on Apple Silicon

curl -LO "https://dl.k8s.io/release/${VERSION}/bin/darwin/${ARCH}/kubectl"
curl -LO "https://dl.k8s.io/release/${VERSION}/bin/darwin/${ARCH}/kubectl.sha256"

echo "$(cat kubectl.sha256)  kubectl" | shasum -a 256 --check
```

**Expected output:** `kubectl: OK`. Anything else → delete both files and download again.

```bash
# Terminal
chmod +x kubectl
sudo mv kubectl /usr/local/bin/kubectl
sudo chown root: /usr/local/bin/kubectl
rm kubectl.sha256
```

> [!NOTE]
> **"kubectl cannot be opened because the developer cannot be verified."** This only happens with files downloaded through a *browser*. Downloads made with `curl` (above) are not quarantined. If you did use a browser, run `xattr -d com.apple.quarantine /usr/local/bin/kubectl`.

➡️ Now go to [§7 Verify](#7-verify-the-installation).

---

## 6. Linux

Pick **one** option. Option A works on every distribution and every EC2 instance.

### Option A — Direct binary (any distro, recommended)

```bash
# Terminal
VERSION=$(curl -L -s https://dl.k8s.io/release/stable.txt)    # or VERSION=v1.36.4 to pin
ARCH=$(uname -m | sed 's/x86_64/amd64/; s/aarch64/arm64/')

curl -LO "https://dl.k8s.io/release/${VERSION}/bin/linux/${ARCH}/kubectl"
curl -LO "https://dl.k8s.io/release/${VERSION}/bin/linux/${ARCH}/kubectl.sha256"

echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check
```

**Expected output:** `kubectl: OK`.

```bash
# Terminal
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
rm kubectl kubectl.sha256
```

`install` copies the file, sets its owner, and makes it executable in one step.

**No sudo?** Install to your home directory instead:

```bash
mkdir -p ~/.local/bin
install -m 0755 kubectl ~/.local/bin/kubectl
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc && source ~/.bashrc
```

### Option B — apt (Ubuntu / Debian)

Kubernetes publishes its own package repository at `pkgs.k8s.io`. **Each minor version has its own repository** — the URL below contains `v1.37`. To move to 1.38 later, you edit that number (see §10).

```bash
# Terminal
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl gpg

# Add the repository signing key
sudo mkdir -p -m 755 /etc/apt/keyrings
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.37/deb/Release.key \
  | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
sudo chmod 644 /etc/apt/keyrings/kubernetes-apt-keyring.gpg

# Add the repository
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.37/deb/ /' \
  | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo chmod 644 /etc/apt/sources.list.d/kubernetes.list

sudo apt-get update
sudo apt-get install -y kubectl
```

> [!WARNING]
> Old tutorials use `apt.kubernetes.io` or `packages.cloud.google.com`. Those repositories were **shut down in 2024** and fail with `404` or `NO_PUBKEY`. Use `pkgs.k8s.io` only.

### Option C — dnf (Fedora / RHEL / Rocky / Amazon Linux 2023)

```bash
# Terminal
cat <<'EOF' | sudo tee /etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=https://pkgs.k8s.io/core:/stable:/v1.37/rpm/
enabled=1
gpgcheck=1
gpgkey=https://pkgs.k8s.io/core:/stable:/v1.37/rpm/repodata/repomd.xml.key
EOF

sudo dnf install -y kubectl
```

### Option D — Snap

```bash
# Terminal
sudo snap install kubectl --classic
```

`--classic` is required: kubectl needs to read files outside the snap sandbox (your kubeconfig).

➡️ Now go to [§7 Verify](#7-verify-the-installation).

---

## 7. Verify the installation

Same command on every platform:

```bash
kubectl version --client
```

**Expected output:**

```text
Client Version: v1.37.3
Kustomize Version: v5.x.x
```

The exact numbers will differ; what matters is that you get a `Client Version` line and no error.

> [!NOTE]
> Do not panic at this message if you run plain `kubectl version` or `kubectl get nodes` before you have a cluster:
>
> ```text
> The connection to the server localhost:8080 was refused - did you specify the right host or port?
> ```
>
> That means **kubectl is installed correctly** — there is just no kubeconfig yet, so it falls back to `localhost:8080`, where nothing is listening. Create a cluster with one of the [cluster guides](../kubernetes-cluster-setup/) and it goes away.

---

## 8. Optional: shell completion and an alias

Tab-completion for commands, resource names, and namespaces saves a lot of typing.

**Bash (Linux / WSL2):**

```bash
sudo apt-get install -y bash-completion          # Fedora: sudo dnf install -y bash-completion
echo 'source <(kubectl completion bash)' >> ~/.bashrc
echo 'alias k=kubectl' >> ~/.bashrc
echo 'complete -o default -F __start_kubectl k' >> ~/.bashrc
source ~/.bashrc
```

**Zsh (macOS default shell):**

```bash
echo 'autoload -Uz compinit && compinit' >> ~/.zshrc
echo 'source <(kubectl completion zsh)' >> ~/.zshrc
echo 'alias k=kubectl' >> ~/.zshrc
source ~/.zshrc
```

**PowerShell (Windows):**

```powershell
# PowerShell
if (!(Test-Path $PROFILE)) { New-Item -ItemType File -Force -Path $PROFILE | Out-Null }
Add-Content $PROFILE 'kubectl completion powershell | Out-String | Invoke-Expression'
Add-Content $PROFILE 'Set-Alias -Name k -Value kubectl'
. $PROFILE
```

Test it: type `kubectl get po` and press **Tab** — it should complete to `pods`.

---

## 9. Where kubectl looks for clusters (kubeconfig)

### 9.1 Default location

| Platform | Default kubeconfig |
|----------|-------------------|
| Linux / WSL2 / macOS | `~/.kube/config` |
| Windows | `%USERPROFILE%\.kube\config` (e.g. `C:\Users\alex\.kube\config`) |

Tools like `minikube`, `kind`, and `eksctl` **write** to this file for you when they create a cluster. You rarely edit it by hand.

The `KUBECONFIG` environment variable overrides the default. It can hold several files (`:`-separated on Linux/macOS, `;`-separated on Windows) and kubectl merges them.

### 9.2 Useful context commands

A **context** = a cluster + a user + a default namespace.

```bash
kubectl config get-contexts          # list all; * marks the current one
kubectl config current-context       # which cluster am I pointed at right now?
kubectl config use-context kind-lab  # switch
```

Get in the habit of running `kubectl config current-context` before any `delete`.

### 9.3 Sharing one kubeconfig between Windows and WSL2

If you create clusters from Windows (e.g. Docker Desktop, Kind on Windows) but want to use them from WSL2, point WSL at the Windows file:

```bash
# WSL terminal — replace <WindowsUser> with your Windows user name
mkdir -p ~/.kube
ln -sf /mnt/c/Users/<WindowsUser>/.kube/config ~/.kube/config
```

Clusters you then create from **inside WSL** also write to that shared file. If you prefer to keep them separate, skip this step.

> [!NOTE]
> A kubeconfig with `server: https://127.0.0.1:<port>` works from both sides on recent WSL2 (localhost is forwarded). If it does not on your machine, the cluster is only reachable from the side it was created on.

---

## 10. Upgrade and uninstall

| Installed with | Upgrade | Uninstall |
|----------------|---------|-----------|
| winget | `winget upgrade -e --id Kubernetes.kubectl` | `winget uninstall -e --id Kubernetes.kubectl` |
| Chocolatey | `choco upgrade kubernetes-cli -y` | `choco uninstall kubernetes-cli -y` |
| Scoop | `scoop update kubectl` | `scoop uninstall kubectl` |
| Windows manual | Re-run §3 Option D | Delete `%USERPROFILE%\bin\kubectl.exe` |
| Homebrew | `brew upgrade kubectl` | `brew uninstall kubectl` |
| Linux / macOS direct binary | Re-run the download steps (they overwrite) | `sudo rm /usr/local/bin/kubectl` |
| apt | See below | `sudo apt-get remove -y kubectl` |
| dnf | See below | `sudo dnf remove -y kubectl` |
| Snap | `sudo snap refresh kubectl` | `sudo snap remove kubectl` |

**apt/dnf — moving to a new minor version.** Patch updates (1.37.3 → 1.37.4) come with a normal `sudo apt-get upgrade`. A new minor version (1.37 → 1.38) needs the repository URL changed first:

```bash
# Ubuntu / Debian
sudo sed -i 's/v1\.37/v1.38/g' /etc/apt/sources.list.d/kubernetes.list
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.38/deb/Release.key \
  | sudo gpg --dearmor --yes -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
sudo apt-get update && sudo apt-get install -y kubectl

# Fedora / RHEL
sudo sed -i 's/v1\.37/v1.38/g' /etc/yum.repos.d/kubernetes.repo
sudo dnf install -y kubectl
```

Uninstalling kubectl does **not** remove `~/.kube/`. Delete that folder yourself if you want your cluster credentials gone too.

---

## 11. Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `kubectl: command not found` / `'kubectl' is not recognized ...` | Install folder not on `PATH`, or the terminal was open before installing | Open a **new** terminal. Still failing → check `echo $PATH` (or `$env:Path`) contains the install folder |
| `The connection to the server localhost:8080 was refused` | No kubeconfig / no cluster yet | Expected before you create a cluster — see §7 |
| `Unable to connect to the server: dial tcp ...: i/o timeout` | Cluster is stopped, or you are on the wrong context | `kubectl config current-context`; start the cluster |
| `WARNING: version difference between client (1.37) and server (1.34) exceeds the supported minor version skew of +/-1` | kubectl too new or too old for the cluster | Install a matching version (pin `VERSION` in the manual method) |
| `kubectl: OK` never printed; `sha256sum: WARNING: 1 computed checksum did NOT match` | Download interrupted or the architecture in the URL is wrong | Delete both files, check `uname -m`, download again |
| `cannot execute binary file: Exec format error` | Downloaded `amd64` on an `arm64` machine (or vice versa) | Re-download with the correct `ARCH` (§2.2) |
| apt: `NO_PUBKEY` or `404 Not Found` for `apt.kubernetes.io` | Old, shut-down repository in `/etc/apt/sources.list.d/` | Delete the old `.list` file, follow §6 Option B |
| WSL: kubectl shows no contexts, but Windows has them | Separate kubeconfig files | §9.3 |
| WSL: `kubectl` runs a `/mnt/c/...kubectl.exe` | Windows `PATH` is ahead of the Linux binary | §4.2 |
| Windows: older version reported than the one you installed | Docker Desktop's `kubectl.exe` is earlier on `PATH` | §3 — "Docker Desktop already ships a kubectl" |
| macOS: `"kubectl" cannot be opened because the developer cannot be verified` | Downloaded through a browser (quarantined) | `xattr -d com.apple.quarantine /usr/local/bin/kubectl` |

---

**Official reference:** <https://kubernetes.io/docs/tasks/tools/>
