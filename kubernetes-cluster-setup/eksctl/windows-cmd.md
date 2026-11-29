# EKS on Windows — Command Prompt (cmd.exe) Walkthrough

The complete EKS lab — prerequisites, cluster creation, verification, sample app, scaling, and cleanup — with **every command written for the Windows Command Prompt** (`cmd.exe`).

This page is the *how*. The *why* — architecture, costs, what each flag means — is in [README.md](./README.md), and each section below links to the matching explanation. You build exactly the same cluster: one managed node group, desired **1**, max **2**, no NAT Gateway.

> [!CAUTION]
> 💰 **This lab costs money from the moment the cluster exists.** Read [README.md §2 Cost warning](./README.md#2-cost-warning) first, and finish with [§16 Cleanup](#16-cleanup--stop-the-bill).

**Prefer PowerShell?** → [windows-powershell.md](./windows-powershell.md) — PowerShell is easier for the few steps here that edit files or do date arithmetic. **WSL2 Ubuntu?** → follow the main pages ([prerequisites.md](./prerequisites.md), [README.md](./README.md)) — they are bash.

> [!NOTE]
> **How this page was checked (2026-11-29):** every command's quoting was run through `cmd.exe` on Windows 11 exactly as if typed at the prompt, and the arguments each program received were inspected; the `for /f`, `findstr`, and file-editing commands were run for real. The AWS calls themselves were not run against a live account from Windows — their behaviour is the same as in the bash pages.

---

## Contents

1. [Command Prompt rules for this guide](#1-command-prompt-rules-for-this-guide)
2. [Install the tools](#2-install-the-tools)
3. [One-time Windows setup](#3-one-time-windows-setup)
4. [Sign in to AWS](#4-sign-in-to-aws)
5. [Billing alert](#5-billing-alert)
6. [Pre-flight check](#6-pre-flight-check)
7. [Set your variables](#7-set-your-variables)
8. [Create the cluster — with a command](#8-create-the-cluster--with-a-command)
9. [Create the cluster — with a YAML file](#9-create-the-cluster--with-a-yaml-file)
10. [Verify the cluster](#10-verify-the-cluster)
11. [Deploy the sample application](#11-deploy-the-sample-application)
12. [Optional: LoadBalancer Service](#12-optional-loadbalancer-service)
13. [Add-ons and IAM commands](#13-add-ons-and-iam-commands)
14. [Optional: scale to two nodes and back](#14-optional-scale-to-two-nodes-and-back)
15. [Before deleting: Kubernetes-created resources](#15-before-deleting-kubernetes-created-resources)
16. [Cleanup — stop the bill](#16-cleanup--stop-the-bill)
17. [Troubleshooting on Windows](#17-troubleshooting-on-windows)

---

## 1. Command Prompt rules for this guide

Open **Command Prompt** from the Start menu (or a *Command Prompt* tab in Windows Terminal). The prompt looks like `C:\Users\you>`. An Administrator window is not needed except for Chocolatey installs.

### 1.1 bash → Command Prompt cheat sheet

| bash | Command Prompt | Notes |
|---|---|---|
| `export CLUSTER_NAME=eks-lab` | `set CLUSTER_NAME=eks-lab` | **No spaces** around `=`, no quotes. Lasts until you close the window |
| `"${CLUSTER_NAME}"` | `%CLUSTER_NAME%` | |
| `\` at end of line | `^` at end of line | **Nothing** may follow the `^` — not even a space |
| `# comment` | `REM comment` on its own line | cmd has no end-of-line comments (see rule 4) |
| `X=$(command)` | `for /f %i in ('command') do set X=%i` | See §1.3 |
| `\| grep text` | `\| findstr text` | `findstr "a b"` matches *a* **or** *b* |
| `\| wc -l` | `\| find /c /v ""` | |
| `2>/dev/null` | `2>nul` | |
| `sleep 30` | `timeout /t 30 /nobreak` | |
| `watch -n 30 cmd` | `for /l %i in (0,0,1) do @(cls & cmd & timeout /t 30 /nobreak >nul)` | `Ctrl+C` to stop |
| `curl -s URL` | `curl -s URL` | `curl.exe` is built into Windows 10 1803+ and 11 |
| `cmd1 && cmd2 \|\| cmd3` | `cmd1 && cmd2 \|\| cmd3` | Works the same |
| `ls`, `cat`, `rm` | `dir`, `type`, `del` | |

### 1.2 Five rules that prevent nearly every error

1. **Always use double quotes `"..."`. Never single quotes.** cmd does not treat `'` as a quote — it passes it through as a character. This fails **silently**: `aws eks describe-cluster ... --query 'cluster.status' --output text` does not error, it prints the literal text `cluster.status`. Every `--query` on this page uses double quotes; inside them, JMESPath strings use single quotes (`'eksctl-'`) and literals use backticks (`` `available` ``), both of which are fine in cmd.
2. **Never type `<` or `>` outside double quotes.** They are redirection. In particular `set CLUSTER_NAME=<CLUSTER_NAME>` does not set the variable — it silently leaves it undefined. This page uses real example values instead of `<PLACEHOLDERS>`; change them to yours.
3. **No spaces around `=` in `set`, and nothing after the value.** `set AWS_REGION = us-east-1` creates a variable named `AWS_REGION ` (with a space).
4. **No comments at the end of a line.** `set AWS_REGION=us-east-1 & rem my region` stores `us-east-1 ` **with a trailing space**, which breaks AWS calls in confusing ways. Put `REM` on its own line.
5. **`%i` at the prompt, `%%i` in a `.bat` file.** Everything here is meant to be pasted at the prompt. If you save commands in a `.bat` file, double every `%` in `for` loops (`%%i`, `%%a`), but not in `%CLUSTER_NAME%`.

A variable that was never set is printed literally: `echo %CLUSTER_NAME%` shows `%CLUSTER_NAME%`. If you see a `%NAME%` in an error message, that variable is not set in this window.

### 1.3 Capturing a command's output

bash's `X=$(command)` becomes a `for /f` loop. This page uses it in a few places, always in this shape:

```bat
REM Command Prompt
for /f %i in ('aws sts get-caller-identity --query Account --output text') do set ACCOUNT_ID=%i
echo %ACCOUNT_ID%
```

Inside the `'...'` of a `for /f`, the characters `=`, `,` and `|` must be written `^=`, `^,` and `^|`. The commands on this page already do this.

---

## 2. Install the tools

You need **AWS CLI v2**, **kubectl**, **eksctl**, and **Git** (to download this guide's files). Helm is optional. `winget` works from Command Prompt:

```bat
REM Command Prompt
winget install -e --id Amazon.AWSCLI
winget install -e --id Kubernetes.kubectl
winget install -e --id eksctl.eksctl
winget install -e --id Git.Git
winget install -e --id Helm.Helm
```

(The last line is optional.) **Close Command Prompt and open a new one** — new programs are only on `PATH` in new windows.

✅ **Verify:**

```bat
REM Command Prompt
aws --version
kubectl version --client
eksctl version
git --version
where kubectl
```

**Expected output** (versions will differ):

```text
aws-cli/2.x.x Python/3.x.x Windows/11 exe/AMD64
Client Version: v1.37.x
Kustomize Version: v5.x.x
0.232.0
git version 2.x.x.windows.1
C:\Users\you\AppData\Local\Microsoft\WinGet\Links\kubectl.exe
```

`aws-cli/1.x` → you have the old v1; uninstall it from *Settings → Apps* and reinstall as above.

**`where kubectl` lists more than one?** The **first** one runs. Docker Desktop ships its own, often older, `kubectl.exe`; kubectl must be within one minor version of your cluster. Move the folder you want first in *System Properties → Environment Variables → Path*.

Full per-tool guides: [cli-tools/kubectl.md](../../cli-tools/kubectl.md#3-windows) · [cli-tools/eksctl.md](../../cli-tools/eksctl.md#4-windows) · [cli-tools/helm.md](../../cli-tools/helm.md#4-windows). Their commands are PowerShell, but winget / Chocolatey / Scoop lines work unchanged in Command Prompt.

---

## 3. One-time Windows setup

### 3.1 Turn off the AWS CLI pager

On Windows, AWS CLI v2 sends long output through `more`, so commands stop at `-- More --` and wait for a key press. Turn that off once:

```bat
REM Command Prompt
aws configure set cli_pager ""
```

If you use a named profile, also run: `aws configure set cli_pager "" --profile eks-lab`.

### 3.2 Get this guide's files

```bat
REM Command Prompt
mkdir "%USERPROFILE%\labs" 2>nul
cd /d "%USERPROFILE%\labs"
git clone https://github.com/cloud-prakhar/basic-installations.git
cd basic-installations\kubernetes-cluster-setup\eksctl
dir /b
```

**Expected output:** `cluster-config.yaml`, `manifests`, and the `.md` files.

> [!IMPORTANT]
> **Every command from here on runs from this folder.** In a new window run `cd /d "%USERPROFILE%\labs\basic-installations\kubernetes-cluster-setup\eksctl"` first. Command Prompt **cannot** use a folder under `\\wsl.localhost\...` as its current directory (*"CMD does not support UNC paths as current directories"*) — keep Windows work in a Windows folder.

---

## 4. Sign in to AWS

Background: [prerequisites.md §5](./prerequisites.md#5-configure-aws-authentication).

**Option A — IAM Identity Center / SSO (recommended):**

```bat
REM Command Prompt
aws configure sso
aws sso login --profile eks-lab
set AWS_PROFILE=eks-lab
```

**Option B — IAM user access keys (personal learning account):**

```bat
REM Command Prompt
aws configure --profile eks-lab
set AWS_PROFILE=eks-lab
```

Use the profile name you chose in place of `eks-lab`. Credentials are saved in `%USERPROFILE%\.aws\`. WSL2 has its **own**, separate `~/.aws`.

✅ **Verify:**

```bat
REM Command Prompt
aws sts get-caller-identity
aws configure list
```

**Expected output:**

```text
{
    "UserId": "AIDACKCEVSQ6C2EXAMPLE",
    "Account": "123456789012",
    "Arn": "arn:aws:iam::123456789012:user/your-user"
}
```

✅ Check the **account** and **ARN** are the ones you intend, and that the ARN does not end in `:root`.

---

## 5. Billing alert

Background: [prerequisites.md §1.4](./prerequisites.md#14-set-a-billing-alert-before-you-create-anything). Do this **before** creating anything.

```bat
REM Command Prompt
for /f %i in ('aws sts get-caller-identity --query Account --output text') do set ACCOUNT_ID=%i
aws budgets create-budget --account-id %ACCOUNT_ID% --budget "BudgetName=eks-lab-budget,BudgetLimit={Amount=20,Unit=USD},TimeUnit=MONTHLY,BudgetType=COST"
```

This uses the AWS CLI's shorthand syntax, so no JSON file is needed.

Add an e-mail alert at 80 % in the console: **Billing and Cost Management → Budgets → eks-lab-budget → Edit alerts**. Also enable **Cost Explorer** (Billing → Cost Explorer) now — it takes up to 24 hours to start.

---

## 6. Pre-flight check

Background and the full checklist: [prerequisites.md §6](./prerequisites.md#6-pre-flight-validation). Change the two `set` lines, then paste the whole block:

```bat
REM Command Prompt
set AWS_REGION=us-east-1
set INSTANCE_TYPE=t3.medium

echo ==================== 1. AWS IDENTITY ====================
aws sts get-caller-identity --output table

echo ==================== 2. REGION AND PROFILE ====================
aws configure list
echo AWS_REGION=%AWS_REGION%
if defined AWS_PROFILE (echo AWS_PROFILE=%AWS_PROFILE%) else (echo AWS_PROFILE not set, using default)

echo ==================== 3. TOOL VERSIONS ====================
aws --version
eksctl version
kubectl version --client
where helm >nul 2>nul && helm version --short || echo helm: not installed - optional

echo ==================== 4. EKS PERMISSIONS ====================
aws eks list-clusters --region %AWS_REGION% --output table && echo OK: can call the EKS API || echo FAIL: no EKS permissions, or wrong region

echo ==================== 5. EC2 QUOTAS ====================
aws service-quotas get-service-quota --service-code ec2 --quota-code L-1216C47A --region %AWS_REGION% --query "Quota.{Quota:QuotaName,Value:Value}" --output table

echo ==================== 6. VPC QUOTAS ====================
aws service-quotas get-service-quota --service-code vpc --quota-code L-F678F1CE --region %AWS_REGION% --query "Quota.{Quota:QuotaName,Value:Value}" --output table
<nul set /p="VPCs currently in use: "
aws ec2 describe-vpcs --region %AWS_REGION% --query "length(Vpcs)"

echo ==================== 7. AVAILABILITY ZONES ====================
aws ec2 describe-availability-zones --region %AWS_REGION% --query "AvailabilityZones[?State==`available`].[ZoneName,ZoneId]" --output table

echo ==================== 8. INSTANCE TYPE AVAILABILITY ====================
aws ec2 describe-instance-type-offerings --location-type availability-zone --filters "Name=instance-type,Values=%INSTANCE_TYPE%" --region %AWS_REGION% --query "InstanceTypeOfferings[].Location" --output table

echo ==================== 9. SUPPORTED EKS VERSIONS ====================
aws eks describe-cluster-versions --region %AWS_REGION% --query "clusterVersions[].{Version:clusterVersion,Status:clusterVersionStatus}" --output table

echo ==================== 10. EXISTING RESOURCES ====================
echo Existing EKS clusters:
aws eks list-clusters --region %AWS_REGION% --query "clusters" --output text
echo Existing CloudFormation stacks named eksctl-*:
aws cloudformation list-stacks --region %AWS_REGION% --stack-status-filter CREATE_COMPLETE UPDATE_COMPLETE ROLLBACK_COMPLETE CREATE_FAILED --query "StackSummaries[?starts_with(StackName, 'eksctl-')].{Name:StackName,Status:StackStatus}" --output table

echo ==================== 11. YOUR PUBLIC IP ====================
for /f %i in ('curl -s https://checkip.amazonaws.com') do @echo Your public IP CIDR for publicAccessCIDRs: %i/32

echo ==================== 12. BILLING ALERT ====================
for /f %i in ('aws sts get-caller-identity --query Account --output text') do @set ACCOUNT_ID=%i
aws budgets describe-budgets --account-id %ACCOUNT_ID% --query "Budgets[].{Name:BudgetName,Limit:BudgetLimit.Amount}" --output table

echo ==================== PRE-FLIGHT COMPLETE ====================
```

Every section should print data, not an error. Sections 7 and 8 must each list **at least two** Availability Zones.

Commands are kept on one line each here to make pasting reliable; long lines wrap on screen, which is fine.

---

## 7. Set your variables

Background: [README.md §4.1](./README.md#41-set-your-variables). **Edit the values** (no spaces, no quotes, no comments on the same line), then paste:

```bat
REM Command Prompt - change these values
set CLUSTER_NAME=eks-lab
set AWS_REGION=us-east-1
set KUBERNETES_VERSION=1.36
set NODE_GROUP_NAME=ng-lab
set INSTANCE_TYPE=t3.medium
set OWNER=your-name

echo [%CLUSTER_NAME%] [%AWS_REGION%] [%KUBERNETES_VERSION%] [%NODE_GROUP_NAME%] [%INSTANCE_TYPE%] [%OWNER%]
aws sts get-caller-identity
```

**Expected output** of the `echo`: `[eks-lab] [us-east-1] [1.36] [ng-lab] [t3.medium] [your-name]`. The square brackets make stray spaces visible — there must be none inside them.

Rules: `CLUSTER_NAME` uses lowercase letters, digits and hyphens; `KUBERNETES_VERSION` must be one listed in pre-flight section 9.

> [!IMPORTANT]
> `set` variables exist **only in this window**. Open a new window (for example for `port-forward`) and they are gone — re-paste this block there.

---

## 8. Create the cluster — with a command

Background and every argument explained: [README.md §4](./README.md#4-create-the-cluster-with-a-command).

```bat
REM Command Prompt - starts billing
eksctl create cluster ^
  --name %CLUSTER_NAME% ^
  --region %AWS_REGION% ^
  --version %KUBERNETES_VERSION% ^
  --nodegroup-name %NODE_GROUP_NAME% ^
  --node-type %INSTANCE_TYPE% ^
  --nodes 1 ^
  --nodes-min 1 ^
  --nodes-max 2 ^
  --node-volume-size 20 ^
  --node-volume-type gp3 ^
  --managed ^
  --node-labels "role=worker,environment=learning" ^
  --tags "Environment=learning,Purpose=kubernetes-training,Owner=%OWNER%" ^
  --with-oidc ^
  --vpc-nat-mode Disable ^
  --node-private-networking=false ^
  --alb-ingress-access=false ^
  --asg-access=false
```

When you paste this, cmd shows `More?` for each continued line — that is normal.

> [!WARNING]
> **Every line except the last ends in `^` with nothing after it.** A space after `^` ends the command early: eksctl starts with only some of the options, and the next line fails with `'--region' is not recognized as an internal or external command`. If eksctl did start, let it finish and delete properly ([§16](#16-cleanup--stop-the-bill)); otherwise fix the line and paste again.

Takes **15–20 minutes**. **Do not press `Ctrl+C`** — it leaves half-built, billable CloudFormation stacks. Expected output: [README.md §4.4](./README.md#44-what-happens-and-how-long). eksctl's `[ℹ]` / `[✔]` symbols may show as other characters in the classic console — that is cosmetic (see §17).

**Watch progress** from a second Command Prompt (re-run §7 there first):

```bat
REM Command Prompt (second window) - Ctrl+C to stop watching; this does not affect creation
for /l %i in (0,0,1) do @(cls & aws cloudformation list-stacks --region %AWS_REGION% --query "StackSummaries[?starts_with(StackName, 'eksctl-')].{Name:StackName,Status:StackStatus}" --output table & timeout /t 30 /nobreak >nul)
```

➡️ Skip to [§10 Verify](#10-verify-the-cluster).

---

## 9. Create the cluster — with a YAML file

Use this **instead of** §8, not as well. Background: [README.md §5](./README.md#5-create-the-cluster-with-a-yaml-file).

### 9.1 Fill in the placeholders

cmd has no reliable text-replace command, so pick one of these:

**Option A — let PowerShell do it (recommended).** Your `set` variables carry over into PowerShell started from this window:

```bat
REM Command Prompt
powershell
```

The prompt changes to `PS C:\...>`. Paste the block from [windows-powershell.md §9.1](./windows-powershell.md#91-fill-in-the-placeholders), then type `exit` to come back to Command Prompt.

**Option B — Notepad, by hand:**

```bat
REM Command Prompt
copy cluster-config.yaml my-cluster.yaml
for /f %i in ('curl -s https://checkip.amazonaws.com') do @echo Your API access CIDR: %i/32
notepad my-cluster.yaml
```

In Notepad use **Edit → Replace (Ctrl+H) → Replace All** for each:

| Find | Replace with |
|---|---|
| `<INSTANCE_TYPE_ALTERNATE>` | `t3a.medium` — **do this one before** `<INSTANCE_TYPE>` |
| `<CLUSTER_NAME>` | your `CLUSTER_NAME` |
| `<AWS_REGION>` | your `AWS_REGION` |
| `<KUBERNETES_VERSION>` | e.g. `1.36` (keep the surrounding quotes in the file) |
| `<NODE_GROUP_NAME>` | your `NODE_GROUP_NAME` |
| `<INSTANCE_TYPE>` | your `INSTANCE_TYPE` |
| `<YOUR_PUBLIC_IP_CIDR>` | the CIDR printed above, e.g. `203.0.113.45/32` |
| `<YOUR_NAME_OR_TEAM>` | your `OWNER` |
| `<YYYY-MM-DD>` | today's date |

Save (**Ctrl+S**) and close Notepad.

### 9.2 Check nothing was missed

```bat
REM Command Prompt
if exist my-cluster.yaml (findstr /r /n /c:"^[^#]*<[A-Z]" my-cluster.yaml && echo PLACEHOLDERS REMAIN - fix the lines above || echo No placeholders left) else (echo my-cluster.yaml not found - are you in the eksctl folder?)
```

**Expected output:** `No placeholders left`. The pattern ignores comment lines, which mention placeholders on purpose. The `if exist` matters: without it, a missing file would also print *"No placeholders left"*.

### 9.3 Dry run, then create

```bat
REM Command Prompt
eksctl create cluster -f my-cluster.yaml --dry-run
```

Prints the fully resolved config without creating anything. Then:

```bat
REM Command Prompt - starts billing
eksctl create cluster -f my-cluster.yaml
```

Same 15–20 minutes; watch progress with the loop in §8.

---

## 10. Verify the cluster

Background and expected output for each step: [README.md §6](./README.md#6-verify-the-cluster).

**Cluster status:**

```bat
REM Command Prompt
eksctl get cluster --name %CLUSTER_NAME% --region %AWS_REGION%
aws eks describe-cluster --name %CLUSTER_NAME% --region %AWS_REGION% --query "cluster.{Name:name,Status:status,Version:version,Endpoint:endpoint,PlatformVersion:platformVersion}" --output table
```

✅ `Status` is `ACTIVE`.

**kubeconfig and context:**

```bat
REM Command Prompt
aws eks update-kubeconfig --name %CLUSTER_NAME% --region %AWS_REGION%
kubectl config current-context
```

**Expected output:** `Updated context arn:aws:eks:...:cluster/eks-lab in C:\Users\you\.kube\config`, then the ARN.

**Node group and nodes:**

```bat
REM Command Prompt
aws eks describe-nodegroup --cluster-name %CLUSTER_NAME% --nodegroup-name %NODE_GROUP_NAME% --region %AWS_REGION% --query "nodegroup.{Name:nodegroupName,Status:status,Desired:scalingConfig.desiredSize,Min:scalingConfig.minSize,Max:scalingConfig.maxSize,AMI:amiType}" --output table
kubectl get nodes -o wide
```

✅ `Desired 1`, `Min 1`, `Max 2`, and exactly **one** node `Ready`.

**Taints, system Pods, add-ons:**

```bat
REM Command Prompt
kubectl describe nodes | findstr /c:"Taints"
kubectl get pods -n kube-system -o wide
for %a in (vpc-cni coredns kube-proxy aws-ebs-csi-driver) do @aws eks describe-addon --cluster-name %CLUSTER_NAME% --addon-name %a --region %AWS_REGION% --query "addon.{Addon:addonName,Version:addonVersion,Status:status}" --output text 2>nul
```

✅ `Taints: <none>`; `aws-node`, `coredns` ×2 and `kube-proxy` all `Running`.

**CloudFormation stacks:**

```bat
REM Command Prompt
aws cloudformation list-stacks --region %AWS_REGION% --stack-status-filter CREATE_COMPLETE UPDATE_COMPLETE --query "StackSummaries[?starts_with(StackName, 'eksctl-%CLUSTER_NAME%')].{Name:StackName,Status:StackStatus}" --output table
```

✅ Exactly two stacks, both `CREATE_COMPLETE`.

**Full checklist in one go:**

```bat
REM Command Prompt
echo === Cluster ===
aws eks describe-cluster --name %CLUSTER_NAME% --region %AWS_REGION% --query "cluster.status" --output text
echo === Context ===
kubectl config current-context
echo === Nodes ===
kubectl get nodes
echo === Node count ===
kubectl get nodes --no-headers | find /c /v ""
echo === System pods ===
kubectl get pods -n kube-system
echo === Addons ===
aws eks list-addons --cluster-name %CLUSTER_NAME% --region %AWS_REGION% --query "addons" --output text
echo === API health ===
kubectl get --raw="/readyz?verbose" | findstr /c:"readyz check"
echo === DNS test ===
kubectl run dnstest --image=busybox:1.37 --rm -it --restart=Never -- nslookup kubernetes.default
```

✅ `ACTIVE`, node count **1**, `readyz check passed`, and the DNS test prints an `Address:` for `kubernetes.default`.

---

## 11. Deploy the sample application

Background: [README.md §7](./README.md#7-deploy-the-sample-application). Run from the `eksctl` folder (§3.2).

```bat
REM Command Prompt
kubectl apply -f manifests\00-namespace.yaml
kubectl apply -f manifests\10-deployment.yaml
kubectl apply -f manifests\20-service-clusterip.yaml
kubectl -n demo rollout status deployment/web --timeout=180s
kubectl -n demo get all -o wide
```

✅ Two `web` Pods `Running`, with `192.168.x.x` VPC IP addresses.

**Open it — `kubectl port-forward` (free):**

```bat
REM Command Prompt - leave this running
kubectl -n demo port-forward svc/web 8080:80
```

In a **second** Command Prompt:

```bat
REM Command Prompt (second window)
curl -s http://localhost:8080
start http://localhost:8080
```

**Expected output:** the nginx welcome page HTML, and your browser opens it. Press `Ctrl+C` in the first window to stop forwarding.

> [!NOTE]
> The first time, **Windows Defender Firewall** may ask whether `kubectl.exe` may communicate on networks. Port-forward only listens on `localhost`, so denying it is fine.

---

## 12. Optional: LoadBalancer Service

> [!CAUTION]
> 💰 This creates a real, hourly-billed **Network Load Balancer**. Background: [README.md §7.3](./README.md#73-optional-exercise--a-loadbalancer-service). Delete it as soon as you have seen it work.

Put your IP into the manifest and apply it:

```bat
REM Command Prompt - creates a billable load balancer
for /f %i in ('curl -s https://checkip.amazonaws.com') do set MY_IP=%i/32
echo [%MY_IP%]
powershell -NoProfile -Command "(Get-Content manifests\30-service-loadbalancer.yaml -Raw -Encoding UTF8).Replace('<YOUR_PUBLIC_IP_CIDR>', $env:MY_IP) | Set-Content lb.yaml -Encoding ascii"
findstr /n /c:"/32" lb.yaml
kubectl apply -f lb.yaml
kubectl -n demo get svc web-lb -w
```

The `findstr` line should show your IP. Press `Ctrl+C` when `EXTERNAL-IP` appears (2–4 minutes). The PowerShell one-liner is used because cmd has no text-replace command; the `-Encoding ascii` only affects emoji in comments.

Test it:

```bat
REM Command Prompt
for /f "delims=" %h in ('kubectl -n demo get svc web-lb -o jsonpath^="{.status.loadBalancer.ingress[0].hostname}"') do set LB=%h
echo http://%LB%
curl -s http://%LB%
```

DNS can take a couple of minutes; retry if it fails at first.

**Delete it now:**

```bat
REM Command Prompt - do this as soon as you have tested
kubectl -n demo delete svc web-lb
timeout /t 30 /nobreak
aws elbv2 describe-load-balancers --region %AWS_REGION% --query "LoadBalancers[].{Name:LoadBalancerName,DNS:DNSName,Created:CreatedTime}" --output table
aws elb describe-load-balancers --region %AWS_REGION% --query "LoadBalancerDescriptions[].LoadBalancerName" --output table
del lb.yaml
```

✅ Both tables empty (or only load balancers you own for other reasons).

---

## 13. Add-ons and IAM commands

Background: [README.md §8](./README.md#8-eks-add-ons) and [§9](./README.md#9-iam-and-access).

**List add-ons and the versions available:**

```bat
REM Command Prompt
aws eks list-addons --cluster-name %CLUSTER_NAME% --region %AWS_REGION% --output table
aws eks describe-addon-versions --kubernetes-version %KUBERNETES_VERSION% --query "addons[].addonName" --output table
```

**Install the EBS CSI driver if you skipped it** (re-uses an existing `ebs-csi` IAM role):

```bat
REM Command Prompt
set EBS_ROLE=
for /f %r in ('aws iam list-roles --query "Roles[?contains(RoleName, 'ebs-csi')].Arn" --output text') do set EBS_ROLE=%r
echo Using role: [%EBS_ROLE%]
eksctl create addon --name aws-ebs-csi-driver --cluster %CLUSTER_NAME% --region %AWS_REGION% --service-account-role-arn %EBS_ROLE% --force
```

If `Using role:` shows `[]` or `[%EBS_ROLE%]`, there is no such role yet — create the cluster from the YAML file (§9), which builds the role for you.

**Your access entry:**

```bat
REM Command Prompt
aws eks list-access-entries --cluster-name %CLUSTER_NAME% --region %AWS_REGION% --output table
for /f %i in ('aws sts get-caller-identity --query Arn --output text') do set ME=%i
aws eks describe-access-entry --cluster-name %CLUSTER_NAME% --region %AWS_REGION% --principal-arn %ME% --output table 2>nul || echo No explicit access entry - you are the cluster creator
kubectl auth whoami
kubectl auth can-i create deployments -n demo
```

**Grant a colleague read-only access** — replace `123456789012` and `ROLE_NAME` with real values:

```bat
REM Command Prompt
eksctl create accessentry --cluster %CLUSTER_NAME% --region %AWS_REGION% --principal-ARN "arn:aws:iam::123456789012:role/ROLE_NAME" --access-policy-arn "arn:aws:eks::aws:cluster-access-policy/AmazonEKSViewPolicy" --access-scope-type cluster
```

**The node group's IAM role and its policies:**

```bat
REM Command Prompt
for /f %i in ('aws eks describe-nodegroup --cluster-name %CLUSTER_NAME% --nodegroup-name %NODE_GROUP_NAME% --region %AWS_REGION% --query "nodegroup.nodeRole" --output text') do set NODE_ROLE=%i
for /f "tokens=2 delims=/" %r in ("%NODE_ROLE%") do set NODE_ROLE_NAME=%r
echo %NODE_ROLE%
aws iam list-attached-role-policies --role-name %NODE_ROLE_NAME% --output table
```

The second `for /f` takes the part after the `/` in the role ARN — the role name.

**IRSA example:**

```bat
REM Command Prompt
eksctl create iamserviceaccount --cluster %CLUSTER_NAME% --region %AWS_REGION% --namespace demo --name s3-reader --attach-policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess --approve
```

---

## 14. Optional: scale to two nodes and back

> [!CAUTION]
> 💰 A second node doubles your EC2 cost. Background and what to observe: [scaling.md](./scaling.md). **Never** go above two.

**Scale up:**

```bat
REM Command Prompt - starts billing a second instance
eksctl scale nodegroup --cluster %CLUSTER_NAME% --region %AWS_REGION% --name %NODE_GROUP_NAME% --nodes 2 --nodes-min 1 --nodes-max 2
kubectl get nodes -w
```

Press `Ctrl+C` once the second node is `Ready` (2–4 minutes).

**Observe** ([scaling.md §4](./scaling.md#4-observe-what-changed)):

```bat
REM Command Prompt
kubectl get nodes --no-headers | find /c /v ""
kubectl -n kube-system get daemonset
kubectl -n kube-system get pods -o wide | findstr "aws-node kube-proxy"
kubectl -n demo get pods -o wide
kubectl -n demo rollout restart deployment/web
kubectl -n demo rollout status deployment/web
kubectl -n demo get pods -o wide
kubectl describe nodes | findstr /c:"Allocated resources" /c:"  cpu " /c:"  memory "
```

Node count is `2`; the DaemonSets show `DESIRED 2`; the `web` Pods only spread across both nodes **after** the restart.

**Scale back down — as soon as you have finished:**

```bat
REM Command Prompt
eksctl scale nodegroup --cluster %CLUSTER_NAME% --region %AWS_REGION% --name %NODE_GROUP_NAME% --nodes 1 --nodes-min 1 --nodes-max 2
kubectl get nodes -w
```

Press `Ctrl+C` when only one node remains (2–5 minutes).

✅ **Verify the second instance is really gone:**

```bat
REM Command Prompt
kubectl get nodes --no-headers | find /c /v ""
aws ec2 describe-instances --region %AWS_REGION% --filters "Name=tag:eks:cluster-name,Values=%CLUSTER_NAME%" "Name=instance-state-name,Values=running" --query "Reservations[].Instances[].{ID:InstanceId,Type:InstanceType,IP:PublicIpAddress}" --output table
aws ec2 describe-volumes --region %AWS_REGION% --filters "Name=status,Values=available" --query "Volumes[].{ID:VolumeId,Size:Size,Created:CreateTime}" --output table
```

✅ Node count `1`; exactly one instance; no `available` volumes.

**Scaling diagnostics** (when something is stuck — see [scaling.md §7](./scaling.md#7-troubleshooting)):

```bat
REM Command Prompt
aws eks describe-nodegroup --cluster-name %CLUSTER_NAME% --nodegroup-name %NODE_GROUP_NAME% --region %AWS_REGION% --query "nodegroup.{status:status,health:health,scalingConfig:scalingConfig}" --output json
for /f %i in ('aws eks describe-nodegroup --cluster-name %CLUSTER_NAME% --nodegroup-name %NODE_GROUP_NAME% --region %AWS_REGION% --query "nodegroup.resources.autoScalingGroups[0].name" --output text') do set ASG=%i
aws autoscaling describe-scaling-activities --auto-scaling-group-name %ASG% --region %AWS_REGION% --max-items 5 --query "Activities[].{Status:StatusCode,Cause:Cause,Time:StartTime}" --output table
kubectl get events -A --sort-by=.lastTimestamp
```

The newest events are at the **bottom**.

---

## 15. Before deleting: Kubernetes-created resources

> [!IMPORTANT]
> **Do these steps BEFORE deleting the cluster.** Load balancers and volumes created *by Kubernetes* are cleaned up by controllers inside the cluster. Delete the cluster first and they are orphaned — and keep billing. Background: [cleanup.md — The strict order](./cleanup.md#the-strict-order).

First, make sure you are pointed at the right cluster:

```bat
REM Command Prompt
aws sts get-caller-identity --query Arn --output text
kubectl config current-context
```

**1 — LoadBalancer Services:**

```bat
REM Command Prompt
kubectl get svc -A --field-selector spec.type=LoadBalancer
```

If any are listed, delete them all, then wait and re-check:

```bat
REM Command Prompt - DESTRUCTIVE
for /f "tokens=1,2" %a in ('kubectl get svc -A --field-selector spec.type^=LoadBalancer -o custom-columns^=NS:.metadata.namespace^,NAME:.metadata.name --no-headers') do kubectl delete svc %b -n %a
timeout /t 60 /nobreak
aws elbv2 describe-load-balancers --region %AWS_REGION% --query "LoadBalancers[].{Name:LoadBalancerName,Type:Type,DNS:DNSName}" --output table
```

Do not continue until no load balancer from this cluster remains.

**2 — Ingresses** (each can be a billable ALB):

```bat
REM Command Prompt
kubectl get ingress -A
```

Only if any were listed:

```bat
REM Command Prompt - DESTRUCTIVE
kubectl delete ingress --all -A
timeout /t 60 /nobreak
```

**3 — PersistentVolumeClaims** (each can be a billable EBS volume):

```bat
REM Command Prompt
kubectl get pvc -A
kubectl get pv
kubectl get storageclass -o "custom-columns=NAME:.metadata.name,RECLAIM:.reclaimPolicy"
```

Only if any were listed — this deletes the data on those volumes:

```bat
REM Command Prompt - DESTRUCTIVE
kubectl delete pvc --all -A
timeout /t 30 /nobreak
kubectl get pv
```

**4 to 7 — Orphan checks** (volumes, load balancers, target groups, Elastic IPs):

```bat
REM Command Prompt
echo === 4. Unattached EBS volumes ===
aws ec2 describe-volumes --region %AWS_REGION% --filters "Name=status,Values=available" --query "Volumes[].{ID:VolumeId,Size:Size,Type:VolumeType,Created:CreateTime,Cluster:Tags[?Key=='kubernetes.io/cluster/%CLUSTER_NAME%'].Value|[0]}" --output table
echo === 5. Load balancers ===
aws elbv2 describe-load-balancers --region %AWS_REGION% --query "LoadBalancers[].{Name:LoadBalancerName,Type:Type,VPC:VpcId,Created:CreatedTime}" --output table
aws elb describe-load-balancers --region %AWS_REGION% --query "LoadBalancerDescriptions[].{Name:LoadBalancerName,VPC:VPCId}" --output table
echo === 6. Target groups ===
aws elbv2 describe-target-groups --region %AWS_REGION% --query "TargetGroups[].{Name:TargetGroupName,VPC:VpcId,Type:TargetType}" --output table
echo === 7. Elastic IPs ===
aws ec2 describe-addresses --region %AWS_REGION% --query "Addresses[].{IP:PublicIp,AllocationId:AllocationId,Instance:InstanceId,Assoc:AssociationId}" --output table
```

To delete something these list, use the delete commands in [cleanup.md §4–7](./cleanup.md#4-check-ebs-volumes) with `%AWS_REGION%` in place of `"${AWS_REGION}"` and the real ID in place of `<VOLUME_ID>` etc. For example:

```bat
REM Command Prompt - DESTRUCTIVE
aws ec2 delete-volume --volume-id vol-0123456789abcdef0 --region %AWS_REGION%
```

---

## 16. Cleanup — stop the bill

> [!CAUTION]
> 🔴 **DESTRUCTIVE AND IRREVERSIBLE.** Deletes the control plane, the node group, every worker, the VPC eksctl created, and its IAM roles. Complete §15 first.

### 16.1 Delete the cluster

```bat
REM Command Prompt - DESTRUCTIVE
eksctl delete cluster --name %CLUSTER_NAME% --region %AWS_REGION% --wait
```

Takes **10–15 minutes**. Do not interrupt it. Expected output: [cleanup.md §8](./cleanup.md#8-delete-the-eks-cluster). If it gets stuck: [troubleshooting.md F1](./troubleshooting.md#f1-cluster-deletion-stuck).

### 16.2 Verify everything is gone

```bat
REM Command Prompt
echo === CloudFormation stacks for this cluster - expect none ===
aws cloudformation list-stacks --region %AWS_REGION% --stack-status-filter CREATE_COMPLETE UPDATE_COMPLETE ROLLBACK_COMPLETE CREATE_FAILED DELETE_FAILED UPDATE_ROLLBACK_COMPLETE --query "StackSummaries[?starts_with(StackName, 'eksctl-%CLUSTER_NAME%')].{Name:StackName,Status:StackStatus}" --output table
echo === EC2 instances from this cluster - terminated rows are fine ===
aws ec2 describe-instances --region %AWS_REGION% --filters "Name=tag:eks:cluster-name,Values=%CLUSTER_NAME%" --query "Reservations[].Instances[].{ID:InstanceId,State:State.Name,Type:InstanceType}" --output table
echo === Unattached EBS volumes - expect none ===
aws ec2 describe-volumes --region %AWS_REGION% --filters "Name=status,Values=available" --query "Volumes[].{ID:VolumeId,Size:Size,Type:VolumeType,Created:CreateTime}" --output table
echo === Load balancers and target groups - expect none ===
aws elbv2 describe-load-balancers --region %AWS_REGION% --query "LoadBalancers[].{Name:LoadBalancerName,Type:Type}" --output table
aws elb describe-load-balancers --region %AWS_REGION% --query "LoadBalancerDescriptions[].LoadBalancerName" --output table
aws elbv2 describe-target-groups --region %AWS_REGION% --query "TargetGroups[].{Name:TargetGroupName,VPC:VpcId}" --output table
echo === eksctl VPC - expect none ===
aws ec2 describe-vpcs --region %AWS_REGION% --filters "Name=tag:alpha.eksctl.io/cluster-name,Values=%CLUSTER_NAME%" --query "Vpcs[].{ID:VpcId,CIDR:CidrBlock,State:State}" --output table
echo === Security groups - expect none ===
aws ec2 describe-security-groups --region %AWS_REGION% --filters "Name=tag:alpha.eksctl.io/cluster-name,Values=%CLUSTER_NAME%" --query "SecurityGroups[].{ID:GroupId,Name:GroupName}" --output table
echo === NAT Gateways - expect none ===
aws ec2 describe-nat-gateways --region %AWS_REGION% --filter "Name=state,Values=available,pending" --query "NatGateways[].{ID:NatGatewayId,VPC:VpcId,State:State}" --output table
echo === Snapshots - expect none you do not want ===
aws ec2 describe-snapshots --owner-ids self --region %AWS_REGION% --query "Snapshots[].{ID:SnapshotId,Size:VolumeSize,Started:StartTime,Desc:Description}" --output table
```

If a stack shows `DELETE_FAILED`, find out why (replace the stack name):

```bat
REM Command Prompt
aws cloudformation describe-stack-events --stack-name eksctl-eks-lab-cluster --region %AWS_REGION% --query "StackEvents[?ResourceStatus==`DELETE_FAILED`].{Resource:LogicalResourceId,Reason:ResourceStatusReason}" --output table
```

Then follow [cleanup.md §9](./cleanup.md#9-verify-cloudformation-stacks-are-deleted) and [§13](./cleanup.md#13-verify-vpc-resources-are-deleted).

### 16.3 Leftovers eksctl does not delete

```bat
REM Command Prompt
echo === IAM roles named after the cluster ===
aws iam list-roles --query "Roles[?contains(RoleName, 'eksctl-%CLUSTER_NAME%')].RoleName" --output table
echo === CloudWatch log groups - bill until deleted ===
aws logs describe-log-groups --region %AWS_REGION% --log-group-name-prefix "/aws/eks/%CLUSTER_NAME%" --query "logGroups[].{Name:logGroupName,Bytes:storedBytes}" --output table
```

Only if a log group was listed:

```bat
REM Command Prompt - DESTRUCTIVE
aws logs delete-log-group --log-group-name "/aws/eks/%CLUSTER_NAME%/cluster" --region %AWS_REGION%
```

### 16.4 Final sweep

Every section should print **nothing**:

```bat
REM Command Prompt
echo === 1. EKS clusters ===
aws eks list-clusters --region %AWS_REGION% --query "clusters" --output text
echo === 2. eksctl stacks ===
aws cloudformation list-stacks --region %AWS_REGION% --stack-status-filter CREATE_COMPLETE UPDATE_COMPLETE ROLLBACK_COMPLETE DELETE_FAILED --query "StackSummaries[?starts_with(StackName,'eksctl-')].StackName" --output text
echo === 3. Running EC2 instances ===
aws ec2 describe-instances --region %AWS_REGION% --filters "Name=instance-state-name,Values=running" --query "Reservations[].Instances[].InstanceId" --output text
echo === 4. Unattached EBS volumes ===
aws ec2 describe-volumes --region %AWS_REGION% --filters "Name=status,Values=available" --query "Volumes[].VolumeId" --output text
echo === 5. Load balancers v2 ===
aws elbv2 describe-load-balancers --region %AWS_REGION% --query "LoadBalancers[].LoadBalancerName" --output text
echo === 6. Classic load balancers ===
aws elb describe-load-balancers --region %AWS_REGION% --query "LoadBalancerDescriptions[].LoadBalancerName" --output text
echo === 7. Target groups ===
aws elbv2 describe-target-groups --region %AWS_REGION% --query "TargetGroups[].TargetGroupName" --output text
echo === 8. NAT Gateways ===
aws ec2 describe-nat-gateways --region %AWS_REGION% --filter "Name=state,Values=available,pending" --query "NatGateways[].NatGatewayId" --output text
echo === 9. Unassociated Elastic IPs ===
aws ec2 describe-addresses --region %AWS_REGION% --query "Addresses[?AssociationId==null].PublicIp" --output text
echo === 10. eksctl-created VPCs ===
aws ec2 describe-vpcs --region %AWS_REGION% --filters "Name=tag-key,Values=alpha.eksctl.io/cluster-name" --query "Vpcs[].VpcId" --output text
echo === 11. Snapshots ===
aws ec2 describe-snapshots --owner-ids self --region %AWS_REGION% --query "Snapshots[].SnapshotId" --output text
echo === SWEEP COMPLETE ===
```

### 16.5 Check the bill the next day

cmd cannot do date arithmetic, so PowerShell computes "7 days ago":

```bat
REM Command Prompt
for /f %d in ('powershell -NoProfile -Command "(Get-Date).ToUniversalTime().AddDays(-7).ToString('yyyy-MM-dd')"') do set START=%d
for /f %d in ('powershell -NoProfile -Command "(Get-Date).ToUniversalTime().ToString('yyyy-MM-dd')"') do set END=%d
echo %START% to %END%
aws ce get-cost-and-usage --time-period "Start=%START%,End=%END%" --granularity DAILY --metrics UnblendedCost --group-by "Type=DIMENSION,Key=SERVICE" --query "ResultsByTime[-1].Groups[?Metrics.UnblendedCost.Amount>`0.01`].[Keys[0],Metrics.UnblendedCost.Amount]" --output table
```

(Or just type the dates: `set START=2026-11-22` and `set END=2026-11-29`.)

Billing data lags up to 24 hours — the number the **day after** deletion is the one that tells you cleanup was complete. What each service should show: [cleanup.md §15](./cleanup.md#15-check-billing-and-cost-explorer).

### 16.6 Clean up your Windows machine

```bat
REM Command Prompt
kubectl config get-contexts
for /f %c in ('kubectl config get-contexts -o name ^| findstr %CLUSTER_NAME%') do @(kubectl config delete-context %c & kubectl config delete-cluster %c 2>nul & kubectl config delete-user %c 2>nul)
kubectl config get-contexts
del my-cluster.yaml 2>nul
```

`delete-cluster` / `delete-user` may report *"not found"* — eksctl names those entries differently from the context. That is harmless.

If you created access keys for this lab, delete them: **IAM → Users → *you* → Security credentials → Access keys → Deactivate → Delete**.

---

## 17. Troubleshooting on Windows

Problems specific to Command Prompt. For EKS problems in general, see [troubleshooting.md](./troubleshooting.md).

| Symptom | Cause | Fix |
|---|---|---|
| `'aws' / 'eksctl' / 'kubectl' is not recognized as an internal or external command` | Installed after this window was opened, or not installed | Open a **new** Command Prompt; re-check §2 |
| `'--region' is not recognized as an internal or external command` (or any `--flag`) | A `^` is missing or has a **space after it** on the previous line | Remove trailing spaces after every `^`; paste again |
| A query prints the query text itself (e.g. `cluster.status`), or an AWS error mentions `'...'` with quotes | Single quotes used around `--query` | Use double quotes — rule 1 in §1.2 |
| Errors mention `%CLUSTER_NAME%` literally | Variable not set **in this window** | Re-run §7 |
| `echo %CLUSTER_NAME%` prints nothing useful after `set CLUSTER_NAME=<...>` | `<` is redirection; the variable was never set | Use a real value — rule 2 |
| `Invalid value for --region` / region `us-east-1 ` with a trailing space | Comment or space after the value in `set` | Rules 3 and 4; check with `echo [%AWS_REGION%]` |
| `'#' is not recognized as an internal or external command` | Pasted a bash/PowerShell comment line | cmd comments start with `REM` |
| `%i was unexpected at this time.` | `for` loop copied into a `.bat` file | In `.bat` files use `%%i` — rule 5 |
| `The system cannot find the file specified` from a `for /f` | A `=`, `,` or `\|` inside `('...')` was not escaped | Use the commands exactly as written here (`^=`, `^,`, `^\|`) |
| Output stops at `-- More --` | AWS CLI pager | §3.1 |
| `CMD does not support UNC paths as current directories` | Current folder is under `\\wsl.localhost\...` | Use a Windows folder — §3.2 |
| `The system cannot find the path specified` for `manifests\...` | Not in the `eksctl` folder | `cd /d "%USERPROFILE%\labs\basic-installations\kubernetes-cluster-setup\eksctl"` |
| `ERROR: Input redirection is not supported` from `timeout` | Commands were run from a script with redirected input | Use `ping -n 31 127.0.0.1 >nul` for a 30-second wait instead |
| eksctl prints odd characters instead of `[ℹ]` / `[✔]` | Console code page | Cosmetic. Use Windows Terminal, or run `chcp 65001` first |
| `Unable to connect to the server: getting credentials: exec: executable aws not found` | kubectl calls `aws eks get-token`, and `aws` is not on this window's `PATH` | Open a new window after installing the AWS CLI |
| `getting credentials: exec: executable aws failed with exit code 255` | SSO session expired | `aws sso login --profile <name>` (type the real profile name) |
| `error: You must be logged in to the server (Unauthorized)` | Different AWS identity from the one that created the cluster | `aws sts get-caller-identity`, check `echo %AWS_PROFILE%`; see [README.md §9.2](./README.md#92-cluster-creator-access) |
| `SignatureDoesNotMatch` / `Signature expired` | PC clock is wrong | *Settings → Time & language → Date & time → Sync now* |
| Works in Command Prompt but not in WSL (or the reverse) | Separate installs and separate `.aws` / `.kube` folders | Pick one environment and stay in it — [prerequisites.md §4.6](./prerequisites.md#46-which-shell-runs-what) |

---

## Official documentation

- `cmd` command reference — <https://learn.microsoft.com/windows-server/administration/windows-commands/cmd>
- `for /f` — <https://learn.microsoft.com/windows-server/administration/windows-commands/for>
- `findstr` — <https://learn.microsoft.com/windows-server/administration/windows-commands/findstr>
- AWS CLI quoting on Windows — <https://docs.aws.amazon.com/cli/latest/userguide/cli-usage-parameters-quoting-strings.html>
- AWS CLI pager — <https://docs.aws.amazon.com/cli/latest/userguide/cli-usage-pagination.html#cli-usage-pagination-clientside>
- AWS CLI shorthand syntax — <https://docs.aws.amazon.com/cli/latest/userguide/cli-usage-shorthand.html>
- eksctl — <https://eksctl.io/>
