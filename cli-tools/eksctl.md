# eksctl — Installation Guide

Install `eksctl`, the official command-line tool for creating and managing **Amazon EKS** clusters, on **Windows**, **WSL2**, **macOS**, and **Linux**.

Versions current as of **2026-11-29**: eksctl **v0.232.0**, AWS CLI **v2.42**. The Ubuntu/WSL2 steps (§5) were run end to end on Ubuntu 24.04 and 22.04 on that date. Time: 10 minutes (including AWS CLI). Cost: the tool is free; **the EKS clusters it creates are not** — see the [EKS guide](../kubernetes-cluster-setup/eksctl/).

Jump to your platform:

| Platform | Section |
|----------|---------|
| Windows 10/11 (PowerShell) | [§4 Windows](#4-windows) |
| WSL2 **or** Ubuntu (22.04 / 24.04, desktop, server, EC2) | [§5 WSL2 and Ubuntu](#5-wsl2-and-ubuntu) |
| macOS (Intel and Apple Silicon) | [§6 macOS](#6-macos) |
| Other Linux (Fedora, RHEL, Amazon Linux, CloudShell, …) | [§7 Linux](#7-linux-other-distributions) |

---

## Contents

1. [What eksctl is](#1-what-eksctl-is)
2. [Prerequisites: AWS CLI and kubectl](#2-prerequisites-aws-cli-and-kubectl)
3. [Know your CPU architecture](#3-know-your-cpu-architecture)
4. [Windows](#4-windows)
5. [WSL2 and Ubuntu](#5-wsl2-and-ubuntu)
6. [macOS](#6-macos)
7. [Linux (other distributions)](#7-linux-other-distributions)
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

**WSL2 / Ubuntu:** follow [§5.2](#52-install-aws-cli-v2) — tested steps with expected output.

**Other Linux:**

```bash
# Terminal
sudo dnf install -y unzip                 # or your distro's package manager
ARCH=$(uname -m)                          # x86_64 or aarch64 — the AWS URL uses these names directly
curl -sSL "https://awscli.amazonaws.com/awscli-exe-linux-${ARCH}.zip" -o awscliv2.zip
unzip -q awscliv2.zip
sudo ./aws/install
rm -rf aws awscliv2.zip
```

> [!WARNING]
> Do **not** install AWS CLI from your distro's `awscli` package or with `pip install awscli`. Those are AWS CLI **v1**, which is outdated and gives different output for several EKS commands.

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

## 5. WSL2 and Ubuntu

This section is complete on its own — it installs **AWS CLI v2** and **eksctl**. **WSL2 users and Ubuntu users (desktop, server, or EC2) follow only this section.** Every command and output below was tested on Ubuntu **24.04** and **22.04** on 2026-11-29.

Install kubectl first: [kubectl.md §4](./kubectl.md#4-wsl2-and-ubuntu).

On WSL2, run everything in your **WSL terminal**, not PowerShell. Install the tools **inside** Ubuntu even if Windows already has them — they are separate programs with separate AWS credentials (§5.6).

> [!NOTE]
> There is no official apt package for eksctl. The direct download below **is** the official Ubuntu method.

### 5.1 Check where you are

```bash
# Ubuntu / WSL terminal
. /etc/os-release && echo "$PRETTY_NAME"
uname -m
```

**Expected output** (example): `Ubuntu 24.04.4 LTS` and `x86_64`. The commands below detect `x86_64` vs `aarch64` themselves.

### 5.2 Install AWS CLI v2

```bash
# Ubuntu / WSL terminal
sudo apt-get update
sudo apt-get install -y curl unzip
ARCH=$(uname -m)            # x86_64 or aarch64 — AWS's download names use these directly
curl -sSL "https://awscli.amazonaws.com/awscli-exe-linux-${ARCH}.zip" -o awscliv2.zip
unzip -q awscliv2.zip
sudo ./aws/install
rm -rf aws awscliv2.zip
aws --version
```

**Expected output:**

```text
You can now run: /usr/local/bin/aws --version
aws-cli/2.42.5 Python/3.14.10 Linux/6.6.87.2-microsoft-standard-WSL2 exe/x86_64.ubuntu.24
```

The version numbers will differ. What matters is that it says `aws-cli/2.`. (`microsoft-standard-WSL2` only appears inside WSL.)

Already have AWS CLI v2 and `sudo ./aws/install` says *"Found preexisting AWS CLI installation"*? Use `sudo ./aws/install --update` instead.

> [!WARNING]
> Do **not** use `sudo apt install awscli` or `pip install awscli`. Those give AWS CLI **v1**, which is outdated. If `aws --version` starts with `aws-cli/1.`, remove it (`sudo apt remove awscli` or `pip uninstall awscli`) and repeat this step.

### 5.3 Install eksctl

```bash
# Ubuntu / WSL terminal
ARCH=$(uname -m | sed 's/x86_64/amd64/; s/aarch64/arm64/')
PLATFORM="Linux_${ARCH}"

curl -sLO "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_${PLATFORM}.tar.gz"
curl -sL "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_checksums.txt" \
  | grep " eksctl_${PLATFORM}.tar.gz$" | sha256sum --check
```

**Expected output:** `eksctl_Linux_amd64.tar.gz: OK`. Anything else → delete the `.tar.gz` and re-run.

```bash
# Ubuntu / WSL terminal
tar -xzf "eksctl_${PLATFORM}.tar.gz" -C /tmp && rm "eksctl_${PLATFORM}.tar.gz"
sudo install -m 0755 /tmp/eksctl /usr/local/bin/eksctl && rm /tmp/eksctl
```

What happened: you downloaded the release archive and the official list of checksums, checked the archive against that list, unpacked the single `eksctl` program, and installed it to `/usr/local/bin`.

### 5.4 Verify

```bash
# Ubuntu / WSL terminal
type -a eksctl
eksctl version
```

**Expected output:**

```text
eksctl is /usr/local/bin/eksctl
0.232.0
```

Now check that eksctl can reach AWS — **this is expected to fail until you do §9**:

```bash
eksctl get cluster --region us-east-1
```

**Expected output before credentials are set up** (after a pause of a few seconds):

```text
Error: checking AWS STS access – cannot get role ARN for current session: operation error STS: GetCallerIdentity, get identity: get credentials: failed to refresh cached credentials, no EC2 IMDS role found, operation error ec2imds: GetMetadata, canceled, context deadline exceeded
```

That long error just means *"no AWS credentials found"*: eksctl looked in `~/.aws/`, found nothing, then tried the EC2 instance role (IMDS) as a last resort. eksctl itself is installed correctly. Continue to [§9 Connect eksctl to your AWS account](#9-connect-eksctl-to-your-aws-account); afterwards the same command prints `No clusters found`.

### 5.5 Tab completion

```bash
# Ubuntu / WSL terminal
sudo apt-get install -y bash-completion
echo 'source <(eksctl completion bash)' >> ~/.bashrc
source ~/.bashrc
```

Test: `eksctl get clu<Tab>` → `eksctl get cluster`.

### 5.6 WSL2 only: things that differ from Windows

Skip this on native Ubuntu.

**Separate programs.** A Windows `eksctl.exe` / `aws.exe` is visible from WSL only under its `.exe` name. Typing `eksctl` or `aws` in WSL runs the Linux ones you just installed. Do not alias them to the `.exe` versions.

**Separate AWS credentials.** WSL reads `/home/<you>/.aws/`, Windows reads `C:\Users\<you>\.aws\`. If you already set up the AWS CLI on Windows, either run `aws configure` / `aws configure sso` again inside WSL (§9), **or** share the Windows folder:

```bash
# WSL terminal
WIN_HOME=$(wslpath "$(cmd.exe /c 'echo %USERPROFILE%' 2>/dev/null | tr -d '\r')")
ls "$WIN_HOME/.aws"               # should list: config  credentials  (or just config for SSO)
[ -d ~/.aws ] && [ ! -L ~/.aws ] && mv ~/.aws ~/.aws.wsl-backup
ln -s "$WIN_HOME/.aws" ~/.aws
aws sts get-caller-identity
```

Your Windows user name is often different from your WSL user name — the `WIN_HOME` line finds the right folder for you. Any existing WSL `~/.aws` is kept as `~/.aws.wsl-backup`.

The kubeconfig that eksctl writes is separate too — see [kubectl.md §9.3](./kubectl.md#93-sharing-one-kubeconfig-between-windows-and-wsl2).

**Clock drift.** WSL's clock can fall behind after the laptop sleeps, and AWS rejects requests more than 5 minutes off with `SignatureDoesNotMatch` or `Signature expired`. Compare your clock with AWS's:

```bash
# WSL terminal
date -u
curl -sI https://sts.amazonaws.com | grep -i '^date:'
```

If they differ by more than a minute, the simplest fix is to restart WSL — from **PowerShell**:

```powershell
# PowerShell
wsl --shutdown
```

Then reopen your WSL terminal. (Alternatively, inside WSL: `sudo apt-get install -y util-linux-extra && sudo hwclock -s` on 24.04, or just `sudo hwclock -s` on 22.04.)

➡️ Done. Continue at [§9 Connect eksctl to your AWS account](#9-connect-eksctl-to-your-aws-account).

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

## 7. Linux (other distributions)

**On Ubuntu or Debian? Use [§5 WSL2 and Ubuntu](#5-wsl2-and-ubuntu) instead.**

### Option A — Direct binary (any distro, recommended)

This is the method AWS documents, and it works on Fedora, RHEL, Amazon Linux, EC2, and AWS CloudShell.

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
| `sha256sum: eksctl_Linux_amd64.tar.gz.sbom.json: No such file or directory` | `grep` pattern too loose | Use the exact pattern in §5.3 / §7 |
| `cannot execute binary file: Exec format error` | Wrong architecture downloaded | Check `uname -m`, re-download (§3) |
| `NoCredentialProviders: no valid providers in chain` / `Unable to locate credentials` | No AWS credentials configured in *this* environment | §9 — remember WSL and Windows have separate `~/.aws` |
| `... get credentials: failed to refresh cached credentials, no EC2 IMDS role found ... context deadline exceeded` | Same thing: no credentials found, so eksctl tried the EC2 instance role as a last resort | §9 (WSL: §5.6) |
| `Found preexisting AWS CLI installation` | AWS CLI v2 already installed | `sudo ./aws/install --update` |
| `The SSO session associated with this profile has expired` | SSO login timed out | `aws sso login --profile <name>` |
| `SignatureDoesNotMatch` / `Signature expired` | Machine clock is wrong (common in WSL after sleep) | §5.6 — `wsl --shutdown` from PowerShell |
| `AccessDenied ... is not authorized to perform: cloudformation:...` | IAM user/role lacks permissions | See the [EKS prerequisites](../kubernetes-cluster-setup/eksctl/prerequisites.md) for the minimum policy |
| `eksctl version` is old after `brew upgrade` | Still installed from the old `weaveworks/tap` | §6 note — switch to `brew install eksctl` |
| `unsupported Kubernetes version` when creating a cluster | eksctl is older than the EKS version you asked for | Upgrade eksctl (§11) |
| `aws --version` shows `aws-cli/1.x` | Distro `awscli` package or `pip install awscli` | Remove it, then §5.2 (Ubuntu) or §2.2 |
| `sudo: hwclock: command not found` | Not installed by default on Ubuntu 24.04 | `wsl --shutdown` from PowerShell, or `sudo apt-get install -y util-linux-extra` |

---

**Official references:**

- eksctl install: <https://eksctl.io/installation/>
- AWS CLI install: <https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html>
