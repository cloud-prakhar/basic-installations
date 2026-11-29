# EKS on Windows — PowerShell Walkthrough

The complete EKS lab — prerequisites, cluster creation, verification, sample app, scaling, and cleanup — with **every command written for Windows PowerShell**.

This page is the *how*. The *why* — architecture, costs, what each flag means — is in [README.md](./README.md), and each section below links to the matching explanation. You build exactly the same cluster: one managed node group, desired **1**, max **2**, no NAT Gateway.

> [!CAUTION]
> 💰 **This lab costs money from the moment the cluster exists.** Read [README.md §2 Cost warning](./README.md#2-cost-warning) first, and finish with [§16 Cleanup](#16-cleanup--stop-the-bill).

**Using Command Prompt (`cmd.exe`) instead?** → [windows-cmd.md](./windows-cmd.md). **WSL2 Ubuntu?** → follow the main pages ([prerequisites.md](./prerequisites.md), [README.md](./README.md)) — they are bash.

> [!NOTE]
> **How this page was checked (2026-11-29):** every command's quoting was run through Windows PowerShell 5.1 on Windows 11 and the exact arguments received by the program were inspected; the YAML-editing and helper commands were run for real. The AWS calls themselves were not run against a live account from Windows — their behaviour is the same as in the bash pages.

---

## Contents

1. [PowerShell rules for this guide](#1-powershell-rules-for-this-guide)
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

## 1. PowerShell rules for this guide

### 1.1 Which PowerShell

Two programs are called PowerShell. **Both work** with every command on this page.

| | Windows PowerShell 5.1 | PowerShell 7 |
|---|---|---|
| Comes with Windows | ✅ Yes | ❌ Install with `winget install -e --id Microsoft.PowerShell` |
| Start menu name | *Windows PowerShell* | *PowerShell 7* (runs `pwsh.exe`) |
| Window title / prompt | `PS C:\Users\you>` | `PS C:\Users\you>` |

Check yours:

```powershell
# PowerShell
$PSVersionTable.PSVersion
```

**Expected output:** `5.1.x` or `7.x.x`. Windows Terminal is recommended — it shows eksctl's `[ℹ]` / `[✔]` symbols properly — but the classic window works too.

You do **not** need an Administrator window for anything on this page except Chocolatey installs.

### 1.2 bash → PowerShell cheat sheet

The bash pages of this guide use bash syntax. Here is what each piece becomes:

| bash | PowerShell | Notes |
|---|---|---|
| `export CLUSTER_NAME=eks-lab` | `$env:CLUSTER_NAME = 'eks-lab'` | Lasts until you close the window |
| `"${CLUSTER_NAME}"` | `$env:CLUSTER_NAME` | No quotes needed around a lone variable |
| `\` at end of line | `` ` `` (backtick) at end of line | **Nothing** may follow the backtick — not even a space |
| `$(command)` | `$(command)` or `$x = command` | |
| `\| grep text` | `\| Select-String text` | |
| `\| head -5` / `\| tail -3` | `\| Select-Object -First 5` / `-Last 3` | |
| `\| wc -l` | `\| Measure-Object -Line` | |
| `2>/dev/null` | `2>$null` | |
| `sleep 30` | `Start-Sleep 30` | |
| `watch -n 30 cmd` | `while ($true) { Clear-Host; cmd; Start-Sleep 30 }` | `Ctrl+C` to stop |
| `curl -s URL` | `curl.exe -s URL` | Always type the `.exe` — see §1.3 |
| `cmd1 && cmd2 \|\| cmd3` | `cmd1; if ($LASTEXITCODE -eq 0) { cmd2 } else { cmd3 }` | `&&` / `\|\|` do not exist in 5.1 |
| `sed 's/a/b/' f` | `(Get-Content f -Raw).Replace('a','b')` | |
| `basename "$ARN"` | `Split-Path -Leaf $ARN` | |
| `date -u -d '7 days ago' +%F` | `(Get-Date).ToUniversalTime().AddDays(-7).ToString('yyyy-MM-dd')` | |

### 1.3 Four quoting rules that prevent nearly every error

1. **JMESPath queries go in single quotes** — `--query 'AvailabilityZones[?State==`available`]'`. In single quotes, PowerShell leaves backticks (`` ` ``) and `$` alone, which is exactly what the AWS CLI needs.
2. **If the query must include a variable, use double quotes, and use JMESPath single-quoted strings inside** — `--query "StackSummaries[?starts_with(StackName, 'eksctl-$env:CLUSTER_NAME')]"`. Do **not** put backticks inside double quotes; PowerShell treats a backtick as its escape character there.
3. **Type `curl.exe`, never `curl`.** In Windows PowerShell 5.1, `curl` is an alias for `Invoke-WebRequest` and rejects options like `-s`.
4. **PowerShell 5.1 silently drops an empty argument `""`.** The only place this guide needs one is turning off the pager (§3.1), which uses the `--%` "stop parsing" token to work around it.

---

## 2. Install the tools

You need **AWS CLI v2**, **kubectl**, **eksctl**, and **Git** (to download this guide's files). Helm is optional.

```powershell
# PowerShell
winget install -e --id Amazon.AWSCLI
winget install -e --id Kubernetes.kubectl
winget install -e --id eksctl.eksctl
winget install -e --id Git.Git
winget install -e --id Helm.Helm          # optional
```

**Close PowerShell and open a new window** — the new programs are only on `PATH` in new windows.

✅ **Verify:**

```powershell
# PowerShell
aws --version
kubectl version --client
eksctl version
git --version
```

**Expected output** (versions will differ):

```text
aws-cli/2.x.x Python/3.x.x Windows/11 exe/AMD64
Client Version: v1.37.x
Kustomize Version: v5.x.x
0.232.0
git version 2.x.x.windows.1
```

`aws-cli/1.x` → you have the old v1; uninstall it from *Settings → Apps* and reinstall as above.

Full per-tool guides with Chocolatey, Scoop, and manual-download options: [cli-tools/kubectl.md](../../cli-tools/kubectl.md#3-windows) · [cli-tools/eksctl.md](../../cli-tools/eksctl.md#4-windows) · [cli-tools/helm.md](../../cli-tools/helm.md#4-windows).

### 2.1 Docker Desktop's kubectl

If Docker Desktop is installed, it has its own, often older, `kubectl.exe`. Check which one runs:

```powershell
# PowerShell
Get-Command kubectl -All | Select-Object Source
```

The **first** line wins. kubectl must be within one minor version of your cluster — if the first one is older, move its folder down in *System Properties → Environment Variables → Path*.

---

## 3. One-time Windows setup

### 3.1 Turn off the AWS CLI pager

On Windows, AWS CLI v2 sends long output through `more`, so commands stop at `-- More --` and wait for a key press. Turn that off once:

```powershell
# PowerShell
aws --% configure set cli_pager ""
```

> [!NOTE]
> The `--%` is required in Windows PowerShell 5.1: without it, PowerShell drops the empty `""` and the AWS CLI complains that a value is missing. If you use a named profile, run it once per profile: `aws --% configure set cli_pager "" --profile eks-lab`.

### 3.2 Get this guide's files

The YAML files you will apply live in this repository. Clone it into a normal Windows folder:

```powershell
# PowerShell
New-Item -ItemType Directory -Force -Path "$HOME\labs" | Out-Null
Set-Location "$HOME\labs"
git clone https://github.com/cloud-prakhar/basic-installations.git
Set-Location basic-installations\kubernetes-cluster-setup\eksctl
Get-ChildItem
```

**Expected output:** `cluster-config.yaml`, `manifests`, and the `.md` files.

> [!IMPORTANT]
> **Every command from here on runs from this folder.** If you open a new window, run `Set-Location "$HOME\labs\basic-installations\kubernetes-cluster-setup\eksctl"` first. Do not use a folder under `\\wsl.localhost\...` — keep Windows work in a Windows folder.

---

## 4. Sign in to AWS

Background: [prerequisites.md §5](./prerequisites.md#5-configure-aws-authentication).

**Option A — IAM Identity Center / SSO (recommended):**

```powershell
# PowerShell
aws configure sso
aws sso login --profile eks-lab          # use the profile name you chose
$env:AWS_PROFILE = 'eks-lab'
```

**Option B — IAM user access keys (personal learning account):**

```powershell
# PowerShell
aws configure --profile eks-lab
$env:AWS_PROFILE = 'eks-lab'
```

Credentials are saved in `$HOME\.aws\` (that is `C:\Users\<you>\.aws\`). If you also use WSL2, note that WSL has its **own**, separate `~/.aws` — see [cli-tools/eksctl.md §5.6](../../cli-tools/eksctl.md#56-wsl2-only-things-that-differ-from-windows).

✅ **Verify:**

```powershell
# PowerShell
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

```powershell
# PowerShell
$AccountId = aws sts get-caller-identity --query Account --output text
aws budgets create-budget --account-id $AccountId `
  --budget 'BudgetName=eks-lab-budget,BudgetLimit={Amount=20,Unit=USD},TimeUnit=MONTHLY,BudgetType=COST'
```

This uses the AWS CLI's shorthand syntax, so no JSON file is needed. The single quotes matter: unquoted `{...}` means something else in PowerShell.

Add an e-mail alert at 80 % in the console: **Billing and Cost Management → Budgets → eks-lab-budget → Edit alerts**. Also enable **Cost Explorer** (Billing → Cost Explorer) now — it takes up to 24 hours to start.

---

## 6. Pre-flight check

Background and the full checklist: [prerequisites.md §6](./prerequisites.md#6-pre-flight-validation). Change the first two lines, then paste the whole block:

```powershell
# PowerShell
$env:AWS_REGION = 'us-east-1'       # change to your region
$InstanceType   = 't3.medium'       # the type you plan to use

'==================== 1. AWS IDENTITY ===================='
aws sts get-caller-identity --output table

'==================== 2. REGION AND PROFILE ===================='
aws configure list
"AWS_REGION=$env:AWS_REGION"
if ($env:AWS_PROFILE) { "AWS_PROFILE=$env:AWS_PROFILE" } else { 'AWS_PROFILE=<not set - using default>' }

'==================== 3. TOOL VERSIONS ===================='
aws --version
eksctl version
kubectl version --client
if (Get-Command helm -ErrorAction SilentlyContinue) { helm version --short } else { 'helm: not installed (optional)' }

'==================== 4. EKS PERMISSIONS ===================='
aws eks list-clusters --region $env:AWS_REGION --output table
if ($LASTEXITCODE -eq 0) { 'OK: can call the EKS API' } else { 'FAIL: no EKS permissions, or wrong region' }

'==================== 5. EC2 QUOTAS ===================='
aws service-quotas get-service-quota --service-code ec2 --quota-code L-1216C47A `
  --region $env:AWS_REGION --query 'Quota.{Quota:QuotaName,Value:Value}' --output table

'==================== 6. VPC QUOTAS ===================='
aws service-quotas get-service-quota --service-code vpc --quota-code L-F678F1CE `
  --region $env:AWS_REGION --query 'Quota.{Quota:QuotaName,Value:Value}' --output table
Write-Host -NoNewline 'VPCs currently in use: '
aws ec2 describe-vpcs --region $env:AWS_REGION --query 'length(Vpcs)'

'==================== 7. AVAILABILITY ZONES ===================='
aws ec2 describe-availability-zones --region $env:AWS_REGION `
  --query 'AvailabilityZones[?State==`available`].[ZoneName,ZoneId]' --output table

'==================== 8. INSTANCE TYPE AVAILABILITY ===================='
aws ec2 describe-instance-type-offerings --location-type availability-zone `
  --filters "Name=instance-type,Values=$InstanceType" `
  --region $env:AWS_REGION --query 'InstanceTypeOfferings[].Location' --output table

'==================== 9. SUPPORTED EKS VERSIONS ===================='
aws eks describe-cluster-versions --region $env:AWS_REGION `
  --query 'clusterVersions[].{Version:clusterVersion,Status:clusterVersionStatus}' --output table

'==================== 10. EXISTING RESOURCES ===================='
'Existing EKS clusters:'
aws eks list-clusters --region $env:AWS_REGION --query 'clusters' --output text
'Existing CloudFormation stacks named eksctl-*:'
aws cloudformation list-stacks --region $env:AWS_REGION `
  --stack-status-filter CREATE_COMPLETE UPDATE_COMPLETE ROLLBACK_COMPLETE CREATE_FAILED `
  --query 'StackSummaries[?starts_with(StackName, `eksctl-`)].{Name:StackName,Status:StackStatus}' --output table

'==================== 11. YOUR PUBLIC IP ===================='
"Your public IP CIDR (for publicAccessCIDRs): $((Invoke-RestMethod https://checkip.amazonaws.com).Trim())/32"

'==================== 12. BILLING ALERT ===================='
$AccountId = aws sts get-caller-identity --query Account --output text
aws budgets describe-budgets --account-id $AccountId `
  --query 'Budgets[].{Name:BudgetName,Limit:BudgetLimit.Amount}' --output table

'==================== PRE-FLIGHT COMPLETE ===================='
```

Every section should print data, not an error. Section 7 and 8 must each list **at least two** Availability Zones.

> [!TIP]
> Want to keep this as a script file (`preflight.ps1`)? Windows blocks scripts by default. Allow your own scripts once with `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`, then run `.\preflight.ps1`. Pasting the block, as above, needs no change.

---

## 7. Set your variables

Background: [README.md §4.1](./README.md#41-set-your-variables). **Edit the values**, then paste:

```powershell
# PowerShell — change these values
$env:CLUSTER_NAME       = 'eks-lab'      # lowercase letters, digits, hyphens
$env:AWS_REGION         = 'us-east-1'
$env:KUBERNETES_VERSION = '1.36'         # a version listed in pre-flight section 9
$env:NODE_GROUP_NAME    = 'ng-lab'
$env:INSTANCE_TYPE      = 't3.medium'
$env:OWNER              = 'your-name'    # used in AWS tags

"$env:CLUSTER_NAME / $env:AWS_REGION / $env:KUBERNETES_VERSION / $env:NODE_GROUP_NAME / $env:INSTANCE_TYPE"
aws sts get-caller-identity          # last chance to confirm the account
```

> [!IMPORTANT]
> `$env:` variables exist **only in this window**. Open a new window (for example for `port-forward`) and they are gone — re-paste this block, or the commands will run with empty values.

---

## 8. Create the cluster — with a command

Background and every argument explained: [README.md §4](./README.md#4-create-the-cluster-with-a-command).

```powershell
# PowerShell  💰 starts billing
eksctl create cluster `
  --name $env:CLUSTER_NAME `
  --region $env:AWS_REGION `
  --version $env:KUBERNETES_VERSION `
  --nodegroup-name $env:NODE_GROUP_NAME `
  --node-type $env:INSTANCE_TYPE `
  --nodes 1 `
  --nodes-min 1 `
  --nodes-max 2 `
  --node-volume-size 20 `
  --node-volume-type gp3 `
  --managed `
  --node-labels 'role=worker,environment=learning' `
  --tags "Environment=learning,Purpose=kubernetes-training,Owner=$env:OWNER" `
  --with-oidc `
  --vpc-nat-mode Disable `
  --node-private-networking=false `
  --alb-ingress-access=false `
  --asg-access=false
```

> [!WARNING]
> **Every line except the last ends in a backtick with nothing after it.** A trailing space after a backtick ends the command early, and PowerShell then fails on the next line with `Missing expression after unary operator '--'`. If that happens, eksctl either never started or started with too few options — if it began creating, let it finish and delete properly ([§16](#16-cleanup--stop-the-bill)); otherwise fix the line and paste again.

Takes **15–20 minutes**. **Do not press `Ctrl+C`** — it leaves half-built, billable CloudFormation stacks. The expected output is shown in [README.md §4.4](./README.md#44-what-happens-and-how-long); on Windows the `saved kubeconfig as` line shows a path under `C:\Users\<you>\.kube\`.

**Watch progress** from a second PowerShell window (re-run §7 there first):

```powershell
# PowerShell (second window) — Ctrl+C to stop watching; this does not affect creation
while ($true) {
  Clear-Host; Get-Date
  aws cloudformation list-stacks --region $env:AWS_REGION `
    --query 'StackSummaries[?starts_with(StackName, `eksctl-`)].{Name:StackName,Status:StackStatus}' --output table
  Start-Sleep -Seconds 30
}
```

➡️ Skip to [§10 Verify](#10-verify-the-cluster).

---

## 9. Create the cluster — with a YAML file

Use this **instead of** §8, not as well. Background: [README.md §5](./README.md#5-create-the-cluster-with-a-yaml-file).

### 9.1 Fill in the placeholders

This reads `cluster-config.yaml`, replaces every `<PLACEHOLDER>` with your §7 values, and writes `my-cluster.yaml` as UTF-8:

```powershell
# PowerShell
$env:MY_IP = "$((Invoke-RestMethod https://checkip.amazonaws.com).Trim())/32"
$DeleteAfter = (Get-Date).ToString('yyyy-MM-dd')

$c = Get-Content -Path cluster-config.yaml -Raw -Encoding UTF8
$c = $c.Replace('<CLUSTER_NAME>',            $env:CLUSTER_NAME).
        Replace('<AWS_REGION>',              $env:AWS_REGION).
        Replace('<KUBERNETES_VERSION>',      $env:KUBERNETES_VERSION).
        Replace('<NODE_GROUP_NAME>',         $env:NODE_GROUP_NAME).
        Replace('<INSTANCE_TYPE_ALTERNATE>', 't3a.medium').
        Replace('<INSTANCE_TYPE>',           $env:INSTANCE_TYPE).
        Replace('<YOUR_PUBLIC_IP_CIDR>',     $env:MY_IP).
        Replace('<YOUR_NAME_OR_TEAM>',       $env:OWNER).
        Replace('<YYYY-MM-DD>',              $DeleteAfter)
[IO.File]::WriteAllText((Join-Path $PWD.ProviderPath 'my-cluster.yaml'), $c)
"Your API access CIDR: $env:MY_IP"
```

Notes:

- `<INSTANCE_TYPE_ALTERNATE>` is replaced **before** `<INSTANCE_TYPE>` on purpose — otherwise the shorter name would match inside the longer one.
- `t3a.medium` is the fallback instance type. Use a different one if pre-flight section 8 did not list it in two AZs.
- `[IO.File]::WriteAllText` writes UTF-8 without a byte-order mark. That is the safest format for `eksctl`. Avoid `> my-cluster.yaml` in Windows PowerShell 5.1 — it writes UTF-16.

### 9.2 Check nothing was missed

```powershell
# PowerShell
if (Select-String -Path my-cluster.yaml -Pattern '^[^#]*<[A-Z_-]+>' -Quiet) {
  '❌ placeholders remain:'; Select-String -Path my-cluster.yaml -Pattern '^[^#]*<[A-Z_-]+>'
} else { '✅ no placeholders left' }
```

**Expected output:** `✅ no placeholders left`. The pattern ignores comment lines, which mention placeholders on purpose.

Open the file to read it once: `notepad my-cluster.yaml`.

### 9.3 Dry run, then create

```powershell
# PowerShell
eksctl create cluster -f my-cluster.yaml --dry-run
```

Prints the fully resolved config without creating anything. Then:

```powershell
# PowerShell  💰 starts billing
eksctl create cluster -f my-cluster.yaml
```

Same 15–20 minutes; watch progress with the loop in §8.

---

## 10. Verify the cluster

Background and expected output for each step: [README.md §6](./README.md#6-verify-the-cluster).

**Cluster status:**

```powershell
# PowerShell
eksctl get cluster --name $env:CLUSTER_NAME --region $env:AWS_REGION

aws eks describe-cluster --name $env:CLUSTER_NAME --region $env:AWS_REGION `
  --query 'cluster.{Name:name,Status:status,Version:version,Endpoint:endpoint,PlatformVersion:platformVersion}' `
  --output table
```

✅ `Status` is `ACTIVE`.

**kubeconfig and context:**

```powershell
# PowerShell
aws eks update-kubeconfig --name $env:CLUSTER_NAME --region $env:AWS_REGION
kubectl config current-context
```

**Expected output:** `Updated context arn:aws:eks:...:cluster/eks-lab in C:\Users\you\.kube\config`, then the ARN.

**Node group and nodes:**

```powershell
# PowerShell
aws eks describe-nodegroup `
  --cluster-name $env:CLUSTER_NAME --nodegroup-name $env:NODE_GROUP_NAME --region $env:AWS_REGION `
  --query 'nodegroup.{Name:nodegroupName,Status:status,Desired:scalingConfig.desiredSize,Min:scalingConfig.minSize,Max:scalingConfig.maxSize,AMI:amiType}' `
  --output table

kubectl get nodes -o wide
```

✅ `Desired 1`, `Min 1`, `Max 2`, and exactly **one** node `Ready`.

**Taints, system Pods, add-ons:**

```powershell
# PowerShell
$Node = kubectl get nodes -o jsonpath='{.items[0].metadata.name}'
kubectl describe node $Node | Select-String -Context 0,2 'Taints'

kubectl get pods -n kube-system -o wide

foreach ($a in 'vpc-cni', 'coredns', 'kube-proxy', 'aws-ebs-csi-driver') {
  aws eks describe-addon --cluster-name $env:CLUSTER_NAME --addon-name $a --region $env:AWS_REGION `
    --query 'addon.{Addon:addonName,Version:addonVersion,Status:status}' --output text 2>$null
}
```

✅ `Taints: <none>`; `aws-node`, `coredns` ×2 and `kube-proxy` all `Running`.

**CloudFormation stacks:**

```powershell
# PowerShell
aws cloudformation list-stacks --region $env:AWS_REGION `
  --stack-status-filter CREATE_COMPLETE UPDATE_COMPLETE `
  --query "StackSummaries[?starts_with(StackName, 'eksctl-$env:CLUSTER_NAME')].{Name:StackName,Status:StackStatus}" `
  --output table
```

✅ Exactly two stacks, both `CREATE_COMPLETE`.

**Full checklist in one go:**

```powershell
# PowerShell
'=== Cluster ===';     aws eks describe-cluster --name $env:CLUSTER_NAME --region $env:AWS_REGION --query 'cluster.status' --output text
'=== Context ===';     kubectl config current-context
'=== Nodes ===';       kubectl get nodes
'=== Node count ==='; (kubectl get nodes --no-headers | Measure-Object -Line).Lines
'=== System pods ==='; kubectl get pods -n kube-system
'=== Addons ===';      aws eks list-addons --cluster-name $env:CLUSTER_NAME --region $env:AWS_REGION --query 'addons' --output text
'=== API health ===';  kubectl get --raw='/readyz?verbose' | Select-Object -Last 3
'=== DNS test ===';    kubectl run dnstest --image=busybox:1.37 --rm -it --restart=Never -- nslookup kubernetes.default
```

✅ Node count is **1**, API health ends with `readyz check passed`, and the DNS test prints an `Address:` for `kubernetes.default`.

---

## 11. Deploy the sample application

Background: [README.md §7](./README.md#7-deploy-the-sample-application). Run from the `eksctl` folder (§3.2).

```powershell
# PowerShell
kubectl apply -f manifests\00-namespace.yaml
kubectl apply -f manifests\10-deployment.yaml
kubectl apply -f manifests\20-service-clusterip.yaml

kubectl -n demo rollout status deployment/web --timeout=180s
kubectl -n demo get all -o wide
```

✅ Two `web` Pods `Running`, with `192.168.x.x` VPC IP addresses.

**Open it — `kubectl port-forward` (free):**

```powershell
# PowerShell — leave this running
kubectl -n demo port-forward svc/web 8080:80
```

In a **second** PowerShell window:

```powershell
# PowerShell (second window)
curl.exe -s http://localhost:8080 | Select-Object -First 5
Start-Process http://localhost:8080          # or open it in your browser
```

**Expected output:** the start of the nginx welcome page. Press `Ctrl+C` in the first window to stop forwarding.

> [!NOTE]
> The first time, **Windows Defender Firewall** may ask whether `kubectl.exe` may communicate on networks. Port-forward only listens on `localhost`, so **Cancel** / deny is fine and it still works.

---

## 12. Optional: LoadBalancer Service

> [!CAUTION]
> 💰 This creates a real, hourly-billed **Network Load Balancer**. Background: [README.md §7.3](./README.md#73-optional-exercise--a-loadbalancer-service). Delete it as soon as you have seen it work.

```powershell
# PowerShell  💰 creates a billable load balancer
$env:MY_IP = "$((Invoke-RestMethod https://checkip.amazonaws.com).Trim())/32"
$lb = (Get-Content -Path manifests\30-service-loadbalancer.yaml -Raw -Encoding UTF8).Replace('<YOUR_PUBLIC_IP_CIDR>', $env:MY_IP)
[IO.File]::WriteAllText((Join-Path $PWD.ProviderPath 'lb.yaml'), $lb)
kubectl apply -f lb.yaml

kubectl -n demo get svc web-lb -w          # Ctrl+C when EXTERNAL-IP appears (2–4 min)
```

Test it:

```powershell
# PowerShell
$LB = kubectl -n demo get svc web-lb -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'
"http://$LB"
curl.exe -s "http://$LB" | Select-Object -First 5
```

DNS can take a couple of minutes; retry if it fails at first.

**Delete it now:**

```powershell
# PowerShell  💰 do this as soon as you have tested
kubectl -n demo delete svc web-lb
Start-Sleep 30
aws elbv2 describe-load-balancers --region $env:AWS_REGION `
  --query 'LoadBalancers[].{Name:LoadBalancerName,DNS:DNSName,Created:CreatedTime}' --output table
aws elb describe-load-balancers --region $env:AWS_REGION `
  --query 'LoadBalancerDescriptions[].LoadBalancerName' --output table
Remove-Item lb.yaml
```

✅ Both tables empty (or only load balancers you own for other reasons).

---

## 13. Add-ons and IAM commands

Background: [README.md §8](./README.md#8-eks-add-ons) and [§9](./README.md#9-iam-and-access). Only the commands that need translating are repeated here.

**List add-ons and the versions available:**

```powershell
# PowerShell
aws eks list-addons --cluster-name $env:CLUSTER_NAME --region $env:AWS_REGION --output table
aws eks describe-addon-versions --kubernetes-version $env:KUBERNETES_VERSION `
  --query 'addons[].addonName' --output table
```

**Install the EBS CSI driver if you skipped it** (re-uses an existing `ebs-csi` IAM role):

```powershell
# PowerShell
$EbsRole = (aws iam list-roles --query "Roles[?contains(RoleName, 'ebs-csi')].Arn" --output text) -split '\s+' | Select-Object -First 1
"Using role: $EbsRole"
eksctl create addon --name aws-ebs-csi-driver `
  --cluster $env:CLUSTER_NAME --region $env:AWS_REGION `
  --service-account-role-arn $EbsRole --force
```

If `Using role:` is empty, there is no such role yet — create the cluster from the YAML file (§9), which sets `wellKnownPolicies.ebsCSIController: true` and builds the role for you.

**Your access entry:**

```powershell
# PowerShell
aws eks list-access-entries --cluster-name $env:CLUSTER_NAME --region $env:AWS_REGION --output table

$Me = aws sts get-caller-identity --query Arn --output text
aws eks describe-access-entry --cluster-name $env:CLUSTER_NAME --region $env:AWS_REGION `
  --principal-arn $Me --output table 2>$null
if ($LASTEXITCODE -ne 0) { 'No explicit access entry - you are the cluster creator' }

kubectl auth whoami
kubectl auth can-i create deployments -n demo
```

**Grant a colleague read-only access** (replace both `<...>` values inside the quotes):

```powershell
# PowerShell
eksctl create accessentry `
  --cluster $env:CLUSTER_NAME --region $env:AWS_REGION `
  --principal-ARN 'arn:aws:iam::<ACCOUNT_ID>:role/<ROLE_NAME>' `
  --access-policy-arn 'arn:aws:eks::aws:cluster-access-policy/AmazonEKSViewPolicy' `
  --access-scope-type cluster
```

**The node group's IAM role and its policies:**

```powershell
# PowerShell
$NodeRole = aws eks describe-nodegroup `
  --cluster-name $env:CLUSTER_NAME --nodegroup-name $env:NODE_GROUP_NAME `
  --region $env:AWS_REGION --query 'nodegroup.nodeRole' --output text
$NodeRole
aws iam list-attached-role-policies --role-name (Split-Path -Leaf $NodeRole) --output table
```

**IRSA example:**

```powershell
# PowerShell
eksctl create iamserviceaccount `
  --cluster $env:CLUSTER_NAME --region $env:AWS_REGION `
  --namespace demo --name s3-reader `
  --attach-policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess `
  --approve
```

---

## 14. Optional: scale to two nodes and back

> [!CAUTION]
> 💰 A second node doubles your EC2 cost. Background and what to observe: [scaling.md](./scaling.md). **Never** go above two.

**Scale up:**

```powershell
# PowerShell  💰 starts billing a second instance
eksctl scale nodegroup `
  --cluster $env:CLUSTER_NAME --region $env:AWS_REGION --name $env:NODE_GROUP_NAME `
  --nodes 2 --nodes-min 1 --nodes-max 2

kubectl get nodes -w          # Ctrl+C once the second node is Ready
```

**Observe** ([scaling.md §4](./scaling.md#4-observe-what-changed)):

```powershell
# PowerShell
(kubectl get nodes --no-headers | Measure-Object -Line).Lines          # 2
kubectl -n kube-system get daemonset
kubectl -n kube-system get pods -o wide | Select-String 'aws-node|kube-proxy'
kubectl -n demo get pods -o wide                                        # Pods did NOT move

kubectl -n demo rollout restart deployment/web
kubectl -n demo rollout status deployment/web
kubectl -n demo get pods -o wide                                        # now one per node

kubectl describe nodes | Select-String -Context 0,5 'Allocated resources'
```

**Scale back down — as soon as you have finished:**

```powershell
# PowerShell
eksctl scale nodegroup `
  --cluster $env:CLUSTER_NAME --region $env:AWS_REGION --name $env:NODE_GROUP_NAME `
  --nodes 1 --nodes-min 1 --nodes-max 2

kubectl get nodes -w          # Ctrl+C when only one node remains (2–5 min)
```

✅ **Verify the second instance is really gone:**

```powershell
# PowerShell
(kubectl get nodes --no-headers | Measure-Object -Line).Lines          # must print 1

aws ec2 describe-instances --region $env:AWS_REGION `
  --filters "Name=tag:eks:cluster-name,Values=$env:CLUSTER_NAME" 'Name=instance-state-name,Values=running' `
  --query 'Reservations[].Instances[].{ID:InstanceId,Type:InstanceType,IP:PublicIpAddress}' --output table

aws ec2 describe-volumes --region $env:AWS_REGION --filters 'Name=status,Values=available' `
  --query 'Volumes[].{ID:VolumeId,Size:Size,Created:CreateTime}' --output table
```

✅ Exactly one instance; no `available` volumes.

**Scaling diagnostics** (when something is stuck — see [scaling.md §7](./scaling.md#7-troubleshooting)):

```powershell
# PowerShell
aws eks describe-nodegroup --cluster-name $env:CLUSTER_NAME --nodegroup-name $env:NODE_GROUP_NAME `
  --region $env:AWS_REGION --query 'nodegroup.{status:status,health:health,scalingConfig:scalingConfig}' --output json

$Asg = aws eks describe-nodegroup --cluster-name $env:CLUSTER_NAME --nodegroup-name $env:NODE_GROUP_NAME `
  --region $env:AWS_REGION --query 'nodegroup.resources.autoScalingGroups[0].name' --output text
aws autoscaling describe-scaling-activities --auto-scaling-group-name $Asg --region $env:AWS_REGION `
  --max-items 5 --query 'Activities[].{Status:StatusCode,Cause:Cause,Time:StartTime}' --output table

kubectl get events -A --sort-by=.lastTimestamp | Select-Object -Last 20
```

---

## 15. Before deleting: Kubernetes-created resources

> [!IMPORTANT]
> **Do these steps BEFORE deleting the cluster.** Load balancers and volumes created *by Kubernetes* are cleaned up by controllers inside the cluster. Delete the cluster first and they are orphaned — and keep billing. Background: [cleanup.md — The strict order](./cleanup.md#the-strict-order).

First, make sure you are pointed at the right cluster:

```powershell
# PowerShell
aws sts get-caller-identity --query Arn --output text
kubectl config current-context
```

**1 — LoadBalancer Services:**

```powershell
# PowerShell
kubectl get svc -A --field-selector spec.type=LoadBalancer
```

If any are listed, delete them all:

```powershell
# PowerShell  🔴 DESTRUCTIVE
kubectl get svc -A --field-selector spec.type=LoadBalancer `
  -o 'custom-columns=NS:.metadata.namespace,NAME:.metadata.name' --no-headers |
  ForEach-Object { $ns, $name = -split $_; kubectl delete svc $name -n $ns }

Start-Sleep 60
aws elbv2 describe-load-balancers --region $env:AWS_REGION `
  --query 'LoadBalancers[].{Name:LoadBalancerName,Type:Type,DNS:DNSName}' --output table
```

Do not continue until no load balancer from this cluster remains.

**2 — Ingresses** (each can be a billable ALB):

```powershell
# PowerShell
kubectl get ingress -A
```

```powershell
# PowerShell  🔴 DESTRUCTIVE — only if any were listed
kubectl delete ingress --all -A
Start-Sleep 60
```

**3 — PersistentVolumeClaims** (each can be a billable EBS volume):

```powershell
# PowerShell
kubectl get pvc -A
kubectl get pv
kubectl get storageclass -o 'custom-columns=NAME:.metadata.name,RECLAIM:.reclaimPolicy'
```

```powershell
# PowerShell  🔴 DESTRUCTIVE — deletes the data on those volumes; only if any were listed
kubectl delete pvc --all -A
Start-Sleep 30
kubectl get pv          # should be empty
```

**4 to 7 — Orphan checks** (volumes, load balancers, target groups, Elastic IPs):

```powershell
# PowerShell
'=== 4. Unattached EBS volumes ==='
aws ec2 describe-volumes --region $env:AWS_REGION --filters 'Name=status,Values=available' `
  --query "Volumes[].{ID:VolumeId,Size:Size,Type:VolumeType,Created:CreateTime,Cluster:Tags[?Key=='kubernetes.io/cluster/$env:CLUSTER_NAME'].Value|[0]}" `
  --output table

'=== 5. Load balancers ==='
aws elbv2 describe-load-balancers --region $env:AWS_REGION `
  --query 'LoadBalancers[].{Name:LoadBalancerName,Type:Type,VPC:VpcId,Created:CreatedTime}' --output table
aws elb describe-load-balancers --region $env:AWS_REGION `
  --query 'LoadBalancerDescriptions[].{Name:LoadBalancerName,VPC:VPCId}' --output table

'=== 6. Target groups ==='
aws elbv2 describe-target-groups --region $env:AWS_REGION `
  --query 'TargetGroups[].{Name:TargetGroupName,VPC:VpcId,Type:TargetType}' --output table

'=== 7. Elastic IPs ==='
aws ec2 describe-addresses --region $env:AWS_REGION `
  --query 'Addresses[].{IP:PublicIp,AllocationId:AllocationId,Instance:InstanceId,Assoc:AssociationId}' --output table
```

To delete something these list, use the commands in [cleanup.md §4–7](./cleanup.md#4-check-ebs-volumes) — replace `"${AWS_REGION}"` with `$env:AWS_REGION` and paste the ID in place of `<VOLUME_ID>` / `<LB_ARN>` / `<TG_ARN>` / `<ALLOCATION_ID>`. For example:

```powershell
# PowerShell  🔴 DESTRUCTIVE
aws ec2 delete-volume --volume-id vol-0123456789abcdef0 --region $env:AWS_REGION
```

---

## 16. Cleanup — stop the bill

> [!CAUTION]
> 🔴 **DESTRUCTIVE AND IRREVERSIBLE.** Deletes the control plane, the node group, every worker, the VPC eksctl created, and its IAM roles. Complete §15 first.

### 16.1 Delete the cluster

```powershell
# PowerShell  🔴 DESTRUCTIVE
eksctl delete cluster --name $env:CLUSTER_NAME --region $env:AWS_REGION --wait
```

Takes **10–15 minutes**. Do not interrupt it. Expected output: [cleanup.md §8](./cleanup.md#8-delete-the-eks-cluster). If it gets stuck: [troubleshooting.md F1](./troubleshooting.md#f1-cluster-deletion-stuck).

### 16.2 Verify everything is gone

```powershell
# PowerShell
'=== CloudFormation stacks for this cluster (expect none) ==='
aws cloudformation list-stacks --region $env:AWS_REGION `
  --stack-status-filter CREATE_COMPLETE UPDATE_COMPLETE ROLLBACK_COMPLETE CREATE_FAILED DELETE_FAILED UPDATE_ROLLBACK_COMPLETE `
  --query "StackSummaries[?starts_with(StackName, 'eksctl-$env:CLUSTER_NAME')].{Name:StackName,Status:StackStatus}" --output table

'=== EC2 instances from this cluster (terminated rows are fine) ==='
aws ec2 describe-instances --region $env:AWS_REGION --filters "Name=tag:eks:cluster-name,Values=$env:CLUSTER_NAME" `
  --query 'Reservations[].Instances[].{ID:InstanceId,State:State.Name,Type:InstanceType}' --output table

'=== Unattached EBS volumes (expect none) ==='
aws ec2 describe-volumes --region $env:AWS_REGION --filters 'Name=status,Values=available' `
  --query 'Volumes[].{ID:VolumeId,Size:Size,Type:VolumeType,Created:CreateTime}' --output table

'=== Load balancers and target groups (expect none) ==='
aws elbv2 describe-load-balancers --region $env:AWS_REGION --query 'LoadBalancers[].{Name:LoadBalancerName,Type:Type}' --output table
aws elb describe-load-balancers --region $env:AWS_REGION --query 'LoadBalancerDescriptions[].LoadBalancerName' --output table
aws elbv2 describe-target-groups --region $env:AWS_REGION --query 'TargetGroups[].{Name:TargetGroupName,VPC:VpcId}' --output table

'=== eksctl VPC (expect none) ==='
aws ec2 describe-vpcs --region $env:AWS_REGION --filters "Name=tag:alpha.eksctl.io/cluster-name,Values=$env:CLUSTER_NAME" `
  --query 'Vpcs[].{ID:VpcId,CIDR:CidrBlock,State:State}' --output table

'=== Security groups (expect none) ==='
aws ec2 describe-security-groups --region $env:AWS_REGION --filters "Name=tag:alpha.eksctl.io/cluster-name,Values=$env:CLUSTER_NAME" `
  --query 'SecurityGroups[].{ID:GroupId,Name:GroupName}' --output table

'=== NAT Gateways (expect none) ==='
aws ec2 describe-nat-gateways --region $env:AWS_REGION --filter 'Name=state,Values=available,pending' `
  --query 'NatGateways[].{ID:NatGatewayId,VPC:VpcId,State:State}' --output table

'=== Snapshots (expect none you do not want) ==='
aws ec2 describe-snapshots --owner-ids self --region $env:AWS_REGION `
  --query 'Snapshots[].{ID:SnapshotId,Size:VolumeSize,Started:StartTime,Desc:Description}' --output table
```

If a stack shows `DELETE_FAILED`, find out why (replace the stack name):

```powershell
# PowerShell
aws cloudformation describe-stack-events --stack-name eksctl-eks-lab-cluster --region $env:AWS_REGION `
  --query 'StackEvents[?ResourceStatus==`DELETE_FAILED`].{Resource:LogicalResourceId,Reason:ResourceStatusReason}' --output table
```

Then follow [cleanup.md §9](./cleanup.md#9-verify-cloudformation-stacks-are-deleted) and [§13](./cleanup.md#13-verify-vpc-resources-are-deleted).

### 16.3 Leftovers eksctl does not delete

```powershell
# PowerShell
'=== IAM roles named after the cluster ==='
aws iam list-roles --query "Roles[?contains(RoleName, 'eksctl-$env:CLUSTER_NAME')].RoleName" --output table

'=== CloudWatch log groups (bill until deleted) ==='
aws logs describe-log-groups --region $env:AWS_REGION --log-group-name-prefix "/aws/eks/$env:CLUSTER_NAME" `
  --query 'logGroups[].{Name:logGroupName,Bytes:storedBytes}' --output table
```

```powershell
# PowerShell  🔴 DESTRUCTIVE — only if a log group was listed
aws logs delete-log-group --log-group-name "/aws/eks/$env:CLUSTER_NAME/cluster" --region $env:AWS_REGION
```

### 16.4 Final sweep

Every section should print **nothing**:

```powershell
# PowerShell
'=== 1. EKS clusters ===';               aws eks list-clusters --region $env:AWS_REGION --query 'clusters' --output text
'=== 2. eksctl stacks ===';              aws cloudformation list-stacks --region $env:AWS_REGION --stack-status-filter CREATE_COMPLETE UPDATE_COMPLETE ROLLBACK_COMPLETE DELETE_FAILED --query "StackSummaries[?starts_with(StackName,'eksctl-')].StackName" --output text
'=== 3. Running EC2 instances ===';      aws ec2 describe-instances --region $env:AWS_REGION --filters 'Name=instance-state-name,Values=running' --query 'Reservations[].Instances[].InstanceId' --output text
'=== 4. Unattached EBS volumes ===';     aws ec2 describe-volumes --region $env:AWS_REGION --filters 'Name=status,Values=available' --query 'Volumes[].VolumeId' --output text
'=== 5. Load balancers (v2) ===';        aws elbv2 describe-load-balancers --region $env:AWS_REGION --query 'LoadBalancers[].LoadBalancerName' --output text
'=== 6. Classic load balancers ===';     aws elb describe-load-balancers --region $env:AWS_REGION --query 'LoadBalancerDescriptions[].LoadBalancerName' --output text
'=== 7. Target groups ===';              aws elbv2 describe-target-groups --region $env:AWS_REGION --query 'TargetGroups[].TargetGroupName' --output text
'=== 8. NAT Gateways ===';               aws ec2 describe-nat-gateways --region $env:AWS_REGION --filter 'Name=state,Values=available,pending' --query 'NatGateways[].NatGatewayId' --output text
'=== 9. Unassociated Elastic IPs ===';   aws ec2 describe-addresses --region $env:AWS_REGION --query 'Addresses[?AssociationId==null].PublicIp' --output text
'=== 10. eksctl-created VPCs ===';       aws ec2 describe-vpcs --region $env:AWS_REGION --filters 'Name=tag-key,Values=alpha.eksctl.io/cluster-name' --query 'Vpcs[].VpcId' --output text
'=== 11. Snapshots ===';                 aws ec2 describe-snapshots --owner-ids self --region $env:AWS_REGION --query 'Snapshots[].SnapshotId' --output text
'=== SWEEP COMPLETE ==='
```

### 16.5 Check the bill the next day

```powershell
# PowerShell
$Start = (Get-Date).ToUniversalTime().AddDays(-7).ToString('yyyy-MM-dd')
$End   = (Get-Date).ToUniversalTime().ToString('yyyy-MM-dd')
aws ce get-cost-and-usage --time-period "Start=$Start,End=$End" `
  --granularity DAILY --metrics UnblendedCost --group-by 'Type=DIMENSION,Key=SERVICE' `
  --query 'ResultsByTime[-1].Groups[?Metrics.UnblendedCost.Amount>`0.01`].[Keys[0],Metrics.UnblendedCost.Amount]' `
  --output table
```

Billing data lags up to 24 hours — the number the **day after** deletion is the one that tells you cleanup was complete. What each service should show: [cleanup.md §15](./cleanup.md#15-check-billing-and-cost-explorer).

### 16.6 Clean up your Windows machine

```powershell
# PowerShell
kubectl config get-contexts

kubectl config get-contexts -o name | Select-String -SimpleMatch $env:CLUSTER_NAME | ForEach-Object {
  $ctx = $_.Line
  kubectl config delete-context $ctx
  kubectl config delete-cluster $ctx 2>$null
  kubectl config delete-user $ctx 2>$null
}

kubectl config get-contexts
Remove-Item my-cluster.yaml -ErrorAction SilentlyContinue
```

`delete-cluster` / `delete-user` may print *"not found"* — eksctl names those entries differently from the context. That is harmless.

If you created access keys for this lab, delete them: **IAM → Users → *you* → Security credentials → Access keys → Deactivate → Delete**.

---

## 17. Troubleshooting on Windows

Problems that only happen on Windows / in PowerShell. For EKS problems in general, see [troubleshooting.md](./troubleshooting.md).

| Symptom | Cause | Fix |
|---|---|---|
| `'aws' / 'eksctl' / 'kubectl' is not recognized as the name of a cmdlet` | Installed after this window was opened, or not installed | Open a **new** PowerShell window; re-check §2 |
| `Missing expression after unary operator '--'` / `Unexpected token 'region' in expression or statement` | A backtick at the end of the previous line is missing or has a **space after it** | Remove trailing spaces after every `` ` ``; paste again |
| `Invoke-WebRequest : A parameter cannot be found that matches parameter name 's'` | Typed `curl` — in PowerShell 5.1 that is `Invoke-WebRequest` | Type `curl.exe` |
| Output stops at `-- More --` | AWS CLI pager | §3.1 |
| `the following arguments are required: value` from `configure set cli_pager ""` | PowerShell 5.1 dropped the empty `""` | Use `aws --% configure set cli_pager ""` exactly |
| A query returns the query text itself, or `Bad value for --query` | Backticks inside **double** quotes were eaten by PowerShell | Use single quotes (§1.3 rule 1), or `'...'` strings inside a double-quoted query (rule 2) |
| `eksctl` error `--name must be set` / commands use empty values | `$env:` variables were set in a **different** window | Re-run §7 in this window |
| `Unable to connect to the server: getting credentials: exec: executable aws not found` | kubectl's kubeconfig calls `aws eks get-token`, and `aws` is not on this window's `PATH` | Open a new window after installing the AWS CLI |
| `getting credentials: exec: executable aws failed with exit code 255` | SSO session expired | `aws sso login --profile <name>` |
| `error: You must be logged in to the server (Unauthorized)` | Different AWS identity from the one that created the cluster | `aws sts get-caller-identity`, check `$env:AWS_PROFILE`; see [README.md §9.2](./README.md#92-cluster-creator-access) |
| `Cannot find path ...\manifests\00-namespace.yaml` | Not in the `eksctl` folder | `Set-Location "$HOME\labs\basic-installations\kubernetes-cluster-setup\eksctl"` |
| `... cannot be loaded because running scripts is disabled on this system` | Running a saved `.ps1` file | `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` (pasting commands needs no change) |
| `Exception calling "WriteAllText" ... The given path's format is not supported` | Old copy of the command using `$PWD` instead of `$PWD.ProviderPath`, run from a non-`C:` location | Use the commands exactly as in §9.1 / §12, from a folder under `C:\` |
| eksctl prints `[â„¹]` / `[âœ”]` instead of `[ℹ]` / `[✔]` | Console code page | Cosmetic. Use Windows Terminal, or run `[Console]::OutputEncoding = [Text.Encoding]::UTF8` |
| `kubectl version` shows an old client | Docker Desktop's `kubectl.exe` is first on `PATH` | §2.1 |
| `SignatureDoesNotMatch` / `Signature expired` | PC clock is wrong | *Settings → Time & language → Date & time → Sync now* |
| Commands work in PowerShell but not in WSL (or the reverse) | Separate installs and separate `.aws` / `.kube` folders | Pick one environment and stay in it — [prerequisites.md §4.6](./prerequisites.md#46-which-shell-runs-what) |

---

## Official documentation

- PowerShell quoting rules — <https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_quoting_rules>
- PowerShell stop-parsing token `--%` — <https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_parsing>
- AWS CLI quoting on Windows — <https://docs.aws.amazon.com/cli/latest/userguide/cli-usage-parameters-quoting-strings.html>
- AWS CLI pager — <https://docs.aws.amazon.com/cli/latest/userguide/cli-usage-pagination.html#cli-usage-pagination-clientside>
- AWS CLI shorthand syntax — <https://docs.aws.amazon.com/cli/latest/userguide/cli-usage-shorthand.html>
- eksctl — <https://eksctl.io/>
