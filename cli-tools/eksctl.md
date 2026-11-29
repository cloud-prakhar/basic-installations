# eksctl — Installation Guide

Install `eksctl`, the official command-line tool for creating and managing **Amazon EKS** clusters, on **Windows**, **WSL2**, **macOS**, and **Linux**.

Versions current as of **2026-11-29**: eksctl **v0.232.0**. Time: 10 minutes (including AWS CLI). Cost: the tool is free; **the EKS clusters it creates are not** — see the [EKS guide](../kubernetes-cluster-setup/eksctl/).

Jump to your platform:

| Platform | Section |
|----------|---------|
| Windows 10/11 (PowerShell) | [§4 Windows](#4-windows) |
| WSL2 (Ubuntu on Windows) | [§5 WSL2](#5-wsl2) |
| macOS (Intel and Apple Silicon) | [§6 macOS](#6-macos) |
| Linux (any distro, including EC2 and CloudShell) | [§7 Linux](#7-linux) |

---

## Contents

1. [What eksctl is](#1-what-eksctl-is)
2. [Prerequisites: AWS CLI and kubectl](#2-prerequisites-aws-cli-and-kubectl)
3. [Know your CPU architecture](#3-know-your-cpu-architecture)
4. [Windows](#4-windows)
5. [WSL2](#5-wsl2)
6. [macOS](#6-macos)
7. [Linux](#7-linux)
8. [Verify the installation](#8-verify-the-installation)
9. [Connect eksctl to your AWS account](#9-connect-eksctl-to-your-aws-account)
10. [Optional: shell completion](#10-optional-shell-completion)
11. [Upgrade and uninstall](#11-upgrade-and-uninstall)
12. [Troubleshooting](#12-troubleshooting)

---

## 1. What eksctl is

`eksctl` turns "create an EKS cluster" — which by hand means a VPC, subnets, IAM roles, security groups, the EKS control plane, and a node group — into **one command**. Under the hood it writes and runs AWS **CloudFormation** stacks.

```text
 you ──▶ eksctl ──(AWS credentials)──▶ CloudFormation ──▶ VPC, IAM, EKS, EC2 nodes
                         │
                         └── writes ~/.kube/config so kubectl can reach the new cluster
```

What it does **not** do:

- It does not talk to the cluster day-to-day — that is `kubectl`'s job.
- It does not manage your AWS credentials — that is the AWS CLI's job.

That is why you install all three. eksctl was created by Weaveworks and is now maintained by AWS under the `eksctl-io` GitHub organization; old links to `weaveworks/eksctl` redirect there.

---

## 2. Prerequisites: AWS CLI and kubectl

### 2.1 kubectl

Required — eksctl creates the cluster, kubectl uses it. Follow **[kubectl.md](./kubectl.md)** first, then come back.

### 2.2 AWS CLI v2

eksctl uses the same credentials as the AWS CLI. You need the CLI to set those credentials up (§9) and to check who you are logged in as.

**Windows:**

```powershell
# PowerShell
winget install -e --id Amazon.AWSCLI
```

Close and reopen PowerShell.

**WSL2 / Linux:**

```bash
# Terminal
sudo apt-get install -y unzip            # Fedora/RHEL: sudo dnf install -y unzip
ARCH=$(uname -m)                          # x86_64 or aarch64 — the AWS URL uses these names directly
curl -sSL "https://awscli.amazonaws.com/awscli-exe-linux-${ARCH}.zip" -o awscliv2.zip
unzip -q awscliv2.zip
sudo ./aws/install
rm -rf aws awscliv2.zip
```

> [!WARNING]
> Do **not** use `sudo apt install awscli` on Ubuntu. That package is AWS CLI **v1**, which is outdated and gives different output for several EKS commands.

**macOS:**

```bash
# Terminal
brew install awscli
```

✅ **Verify:**

```bash
aws --version
```

**Expected output** (version numbers will differ): `aws-cli/2.x.x Python/3.x.x ...`. If it starts with `aws-cli/1.`, you have v1 — uninstall it and use the steps above.

---

## 3. Know your CPU architecture

Manual downloads need the right file. eksctl release files are named like `eksctl_Linux_amd64.tar.gz` — note the **capitalised** OS name.

| You have | OS part | Arch part |
|----------|---------|-----------|
| Windows PC | `Windows` | `amd64` (or `arm64` on Snapdragon / Windows on ARM) |
| Intel Mac | `Darwin` | `amd64` |
| Apple Silicon Mac (M1–M5) | `Darwin` | `arm64` |
| Linux / WSL2 / EC2 `t3`, `m5`, `c7i` | `Linux` | `amd64` |
| AWS Graviton (`t4g`, `m7g`), Raspberry Pi 4/5 (64-bit) | `Linux` | `arm64` |

```bash
uname -m      # x86_64 → amd64,  aarch64 / arm64 → arm64
```

Package managers pick this for you.

---

## 4. Windows

Pick **one** method. **winget** is recommended.

### Option A — winget (recommended)

```powershell
# PowerShell
winget install -e --id eksctl.eksctl
```

> [!NOTE]
> The package ID is `eksctl.eksctl`. Older guides say `Weaveworks.eksctl` — that ID no longer exists and winget answers *"No package found matching input criteria"*.

Close and reopen PowerShell.

### Option B — Chocolatey

```powershell
# PowerShell (Administrator)
choco install eksctl -y
```

### Option C — Scoop

```powershell
# PowerShell
scoop install eksctl
```

### Option D — Manual download

```powershell
# PowerShell
$Arch = if ($env:PROCESSOR_ARCHITECTURE -eq "ARM64") { "arm64" } else { "amd64" }
$Zip  = "eksctl_Windows_$Arch.zip"
$Dest = "$env:USERPROFILE\bin"
$Base = "https://github.com/eksctl-io/eksctl/releases/latest/download"

New-Item -ItemType Directory -Force -Path $Dest | Out-Null
Set-Location $env:TEMP
curl.exe -sLO "$Base/$Zip"
curl.exe -sLO "$Base/eksctl_checksums.txt"
```

**Verify the checksum:**

```powershell
# PowerShell
$expected = ((Select-String -Path eksctl_checksums.txt -Pattern " $Zip$").Line -split '\s+')[0]
$actual   = (Get-FileHash $Zip -Algorithm SHA256).Hash
if ($actual -eq $expected) { "Checksum OK" } else { "CHECKSUM MISMATCH - delete and download again" }
```

**Expected output:** `Checksum OK`.

**Extract and add to `PATH`:**

```powershell
# PowerShell
Expand-Archive -Force $Zip -DestinationPath $Dest
Remove-Item $Zip, eksctl_checksums.txt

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

## 5. WSL2

Install eksctl **inside** WSL using the Linux steps. A Windows `eksctl.exe` is a separate install with separate AWS credentials.

### 5.1 Install

Open your WSL terminal and follow **[§7 Option A](#option-a--direct-binary-any-distro-recommended)**. It works unchanged.

### 5.2 Your AWS credentials are separate from Windows

The AWS CLI and eksctl read `~/.aws/` — inside WSL that is `/home/<you>/.aws/`, **not** `C:\Users\<you>\.aws\`. If you already configured the AWS CLI on Windows, either run `aws configure` again inside WSL (§9), or share the Windows folder:

```bash
# WSL terminal — replace <WindowsUser> with your Windows user name
ln -s /mnt/c/Users/<WindowsUser>/.aws ~/.aws
```

The same applies to the kubeconfig eksctl writes. See [kubectl.md §9.3](./kubectl.md#93-sharing-one-kubeconfig-between-windows-and-wsl2).

### 5.3 Check which eksctl runs

```bash
# WSL terminal
type -a eksctl
```

The first line should be a Linux path such as `/usr/local/bin/eksctl`, not `/mnt/c/.../eksctl.exe`.

### 5.4 Clock drift

WSL's clock can fall behind after the laptop sleeps. AWS rejects requests whose timestamp is more than 5 minutes off, with `SignatureDoesNotMatch` or `Signature expired`. Fix:

```bash
# WSL terminal
sudo hwclock -s     # or, from PowerShell:  wsl --shutdown   (then reopen WSL)
```

➡️ Now go to [§8 Verify](#8-verify-the-installation).

---

## 6. macOS

### Option A — Homebrew (recommended)

```bash
# Terminal
brew install eksctl
```

eksctl is in Homebrew's main repository.

> [!NOTE]
> Older guides say `brew tap weaveworks/tap` and `brew install weaveworks/tap/eksctl`. That tap is no longer maintained and installs an outdated version (or fails). If you used it before, switch over:
>
> ```bash
> brew uninstall weaveworks/tap/eksctl 2>/dev/null; brew untap weaveworks/tap 2>/dev/null
> brew install eksctl
> ```

### Option B — Manual download

```bash
# Terminal
ARCH=$(uname -m | sed 's/x86_64/amd64/')
PLATFORM="Darwin_${ARCH}"

curl -sLO "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_${PLATFORM}.tar.gz"
curl -sL "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_checksums.txt" \
  | grep " eksctl_${PLATFORM}.tar.gz$" | shasum -a 256 --check
```

**Expected output:** `eksctl_Darwin_arm64.tar.gz: OK` (or `amd64` on Intel).

```bash
# Terminal
tar -xzf "eksctl_${PLATFORM}.tar.gz" -C /tmp && rm "eksctl_${PLATFORM}.tar.gz"
sudo mv /tmp/eksctl /usr/local/bin/
```

➡️ Now go to [§8 Verify](#8-verify-the-installation).

---

## 7. Linux

### Option A — Direct binary (any distro, recommended)

This is the method AWS documents, and it works on Ubuntu, Debian, Fedora, Amazon Linux, EC2, and AWS CloudShell.

```bash
# Terminal
ARCH=$(uname -m | sed 's/x86_64/amd64/; s/aarch64/arm64/')
PLATFORM="Linux_${ARCH}"

curl -sLO "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_${PLATFORM}.tar.gz"
curl -sL "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_checksums.txt" \
  | grep " eksctl_${PLATFORM}.tar.gz$" | sha256sum --check
```

**Expected output:** `eksctl_Linux_amd64.tar.gz: OK`.

> [!NOTE]
> The `grep` pattern ends in `.tar.gz$` on purpose. The checksum file also lists `.sbom.json` files with similar names; a looser pattern matches those too and `sha256sum` then reports *"No such file or directory"* for a file you never downloaded.

```bash
# Terminal
tar -xzf "eksctl_${PLATFORM}.tar.gz" -C /tmp && rm "eksctl_${PLATFORM}.tar.gz"
sudo install -m 0755 /tmp/eksctl /usr/local/bin/eksctl && rm /tmp/eksctl
```

**No sudo (e.g. AWS CloudShell)?** Install into your home directory instead — in CloudShell, only `$HOME` survives between sessions:

```bash
mkdir -p ~/.local/bin
install -m 0755 /tmp/eksctl ~/.local/bin/eksctl && rm /tmp/eksctl
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc && source ~/.bashrc
```

### Option B — Homebrew on Linux

If you already use Homebrew on Linux:

```bash
brew install eksctl
```

> [!NOTE]
> There is no official `apt` or `dnf` package for eksctl. The `snap` package is community-maintained and often lags behind; prefer Option A.

➡️ Now go to [§8 Verify](#8-verify-the-installation).

---

## 8. Verify the installation

Same on every platform:

```bash
eksctl version
```

**Expected output:**

```text
0.232.0
```

A version number and no error = installed. Compare with the latest release at <https://github.com/eksctl-io/eksctl/releases>.

Check the helpers are there too:

```bash
aws --version
kubectl version --client
```

---

## 9. Connect eksctl to your AWS account

eksctl uses the standard AWS credential chain — the same one as the AWS CLI. Pick the method that matches your account.

### Option A — IAM Identity Center / SSO (recommended for organisations)

```bash
aws configure sso
# Follow the prompts: SSO start URL, region, choose account + role, profile name (e.g. "lab")
aws sso login --profile lab
export AWS_PROFILE=lab                 # PowerShell: $env:AWS_PROFILE = "lab"
```

### Option B — Access keys (personal learning accounts)

Create an access key for an IAM user in the AWS Console (*IAM → Users → your user → Security credentials → Create access key*), then:

```bash
aws configure
# AWS Access Key ID:     AKIA...
# AWS Secret Access Key: ****
# Default region name:   us-east-1     ← the region you will create clusters in
# Default output format: json
```

> [!WARNING]
> Never use the **root** user's access keys, and never paste keys into a file you commit to Git.

### Check it worked

```bash
aws sts get-caller-identity
```

**Expected output:**

```json
{
    "UserId": "AIDA...",
    "Account": "123456789012",
    "Arn": "arn:aws:iam::123456789012:user/your-name"
}
```

Then confirm eksctl can read your account (this lists clusters and **creates nothing**):

```bash
eksctl get cluster --region us-east-1
```

**Expected output:** `No clusters found` — or a table of clusters if you already have some. An error here is a credentials or permissions problem; see §12.

You are now ready for the [Amazon EKS guide](../kubernetes-cluster-setup/eksctl/), which covers the IAM permissions eksctl needs, quotas, and creating a cost-aware cluster.

---

## 10. Optional: shell completion

**Bash (Linux / WSL2):**

```bash
echo 'source <(eksctl completion bash)' >> ~/.bashrc && source ~/.bashrc
```

**Zsh (macOS):**

```bash
mkdir -p ~/.zfunc
eksctl completion zsh > ~/.zfunc/_eksctl
echo 'fpath=(~/.zfunc $fpath); autoload -Uz compinit && compinit' >> ~/.zshrc
source ~/.zshrc
```

**PowerShell (Windows):**

```powershell
if (!(Test-Path $PROFILE)) { New-Item -ItemType File -Force -Path $PROFILE | Out-Null }
Add-Content $PROFILE 'eksctl completion powershell | Out-String | Invoke-Expression'
. $PROFILE
```

---

## 11. Upgrade and uninstall

eksctl releases often — roughly every two weeks — and new EKS Kubernetes versions usually need a recent eksctl. **Upgrade before creating a cluster** if your copy is more than a couple of months old.

| Installed with | Upgrade | Uninstall |
|----------------|---------|-----------|
| winget | `winget upgrade -e --id eksctl.eksctl` | `winget uninstall -e --id eksctl.eksctl` |
| Chocolatey | `choco upgrade eksctl -y` | `choco uninstall eksctl -y` |
| Scoop | `scoop update eksctl` | `scoop uninstall eksctl` |
| Windows manual | Re-run §4 Option D | Delete `%USERPROFILE%\bin\eksctl.exe` |
| Homebrew | `brew upgrade eksctl` | `brew uninstall eksctl` |
| Linux / macOS manual | Re-run the download steps (they overwrite) | `sudo rm /usr/local/bin/eksctl` |

> [!IMPORTANT]
> **Uninstalling eksctl does not delete any clusters.** Clusters live in AWS and keep billing. Delete them first with `eksctl delete cluster --name <name> --region <region>` — see the [EKS cleanup guide](../kubernetes-cluster-setup/eksctl/cleanup.md).

---

## 12. Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `eksctl: command not found` / `'eksctl' is not recognized` | Not on `PATH`, or the terminal predates the install | Open a new terminal; check the install folder is on `PATH` |
| winget: `No package found matching input criteria` | Using the old `Weaveworks.eksctl` ID | `winget install -e --id eksctl.eksctl` |
| `sha256sum: eksctl_Linux_amd64.tar.gz.sbom.json: No such file or directory` | `grep` pattern too loose | Use the exact pattern in §7 |
| `cannot execute binary file: Exec format error` | Wrong architecture downloaded | Check `uname -m`, re-download (§3) |
| `NoCredentialProviders: no valid providers in chain` / `Unable to locate credentials` | No AWS credentials configured in *this* environment | §9 — remember WSL and Windows have separate `~/.aws` |
| `The SSO session associated with this profile has expired` | SSO login timed out | `aws sso login --profile <name>` |
| `SignatureDoesNotMatch` / `Signature expired` | Machine clock is wrong (common in WSL after sleep) | §5.4, or sync your system clock |
| `AccessDenied ... is not authorized to perform: cloudformation:...` | IAM user/role lacks permissions | See the [EKS prerequisites](../kubernetes-cluster-setup/eksctl/prerequisites.md) for the minimum policy |
| `eksctl version` is old after `brew upgrade` | Still installed from the old `weaveworks/tap` | §6 note — switch to `brew install eksctl` |
| `unsupported Kubernetes version` when creating a cluster | eksctl is older than the EKS version you asked for | Upgrade eksctl (§11) |
| `aws --version` shows `aws-cli/1.x` | Ubuntu's `awscli` apt package | `sudo apt remove awscli`, then §2.2 |

---

**Official references:**

- eksctl install: <https://eksctl.io/installation/>
- AWS CLI install: <https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html>
