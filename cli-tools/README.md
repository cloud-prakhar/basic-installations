# Kubernetes CLI Tools — Installation Guides

Step-by-step installation of the three command-line tools you need for almost any Kubernetes work, on **Windows**, **WSL2**, **macOS**, and **Linux**.

Each tool has its own self-contained guide. Read only the ones you need.

| Guide | What the tool does | You need it for |
|-------|-------------------|-----------------|
| [kubectl.md](./kubectl.md) | Talks to any Kubernetes cluster: create, inspect, and delete resources | **Every** Kubernetes cluster — local or cloud |
| [helm.md](./helm.md) | Installs pre-packaged applications ("charts") into a cluster | Installing ingress controllers, monitoring, databases, your own apps |
| [eksctl.md](./eksctl.md) | Creates and manages Amazon EKS clusters with one command (also covers installing the AWS CLI) | Only if you use **Amazon EKS** |

Versions current as of **2026-11-29**: kubectl **v1.37.3**, Helm **v4.3.2**, eksctl **v0.232.0**. All commands install the **latest** release by default, and each guide shows how to pin an older one. The Ubuntu / WSL2 steps were tested on Ubuntu 24.04 and 22.04.

---

## Which order?

```text
1. kubectl   ← always first
2. helm      ← optional, but you will want it soon
3. eksctl    ← only for AWS EKS (installs the AWS CLI too)
```

Then create a cluster with one of the guides in [`../kubernetes-cluster-setup/`](../kubernetes-cluster-setup/).

---

## How the tools fit together

```text
                    ┌──────────────────────────────┐
  eksctl ──────────▶│ AWS (CloudFormation → EKS)   │  creates the cluster,
     │              └──────────────────────────────┘  writes ~/.kube/config
     ▼
 ~/.kube/config  ◀── also written by minikube / kind / kubeadm
     │
     ├──▶ kubectl ──┐
     │              ├──▶ Kubernetes API server ──▶ your cluster
     └──▶ helm ─────┘
```

- **kubectl** and **helm** are both just clients. They read the same kubeconfig file and act on whichever cluster is the *current context*.
- **eksctl** builds and deletes EKS clusters. It uses your AWS credentials, not the kubeconfig — but writes a kubeconfig entry so kubectl and helm can reach the new cluster.

---

## Pick your platform method at a glance

| | Windows | WSL2 / Ubuntu | macOS | Other Linux |
|---|---|---|---|---|
| **kubectl** | `winget install -e --id Kubernetes.kubectl` | `apt` from `pkgs.k8s.io` — [kubectl.md §4](./kubectl.md#4-wsl2-and-ubuntu) | `brew install kubectl` | Direct binary, or `dnf` from `pkgs.k8s.io` |
| **helm** | `winget install -e --id Helm.Helm` | `get-helm-4` script or `apt` — [helm.md §5](./helm.md#5-wsl2-and-ubuntu) | `brew install helm` | `get-helm-4` script |
| **eksctl** | `winget install -e --id eksctl.eksctl` | Direct binary + AWS CLI v2 — [eksctl.md §5](./eksctl.md#5-wsl2-and-ubuntu) | `brew install eksctl` | Direct binary from GitHub releases |

The one-liners are a summary. Follow the full guide for checksums, `PATH` setup, verification, and troubleshooting.

---

## Ubuntu and WSL2 users

Each guide has one **"WSL2 and Ubuntu"** section that is complete on its own — you never need to read the general Linux section. Those sections were run end to end on **Ubuntu 24.04 and 22.04** on 2026-11-29, and the expected output shown is what the commands actually printed, including the "errors" that are normal before you have a cluster or AWS credentials.

They apply equally to Ubuntu on WSL2, Ubuntu Desktop, Ubuntu Server, and Ubuntu EC2 instances. WSL2-only notes are in a clearly marked subsection at the end that native Ubuntu users skip.

---

## Windows vs WSL2: read this once

WSL2 is a separate Linux system running on your Windows machine. That has three consequences that trip up almost everyone:

1. **Install tools on the side you will use them.** `kubectl` installed with winget on Windows is *not* the `kubectl` inside your Ubuntu terminal. From WSL, Windows tools are visible only under their `.exe` name (`kubectl.exe`, `helm.exe`) — typing plain `kubectl` in WSL runs the Linux one, or says *command not found* if you have not installed it in Ubuntu yet.
2. **Config files are separate.** Windows uses `C:\Users\<you>\.kube\config` and `C:\Users\<you>\.aws\`. WSL uses `/home/<you>/.kube/config` and `/home/<you>/.aws/`. A cluster or AWS login set up on one side is invisible on the other until you share the files (each guide shows how). Your Windows and WSL user names are often different — the guides find the Windows folder for you with `wslpath`.
3. **Do not alias the `.exe` versions** (`alias kubectl=kubectl.exe`). They read the Windows config files and misunderstand Linux paths.

If you are not sure which to use: if you run your other Kubernetes tooling (Docker, Kind, Minikube) from an Ubuntu terminal, use **WSL2** for everything. If you use PowerShell, use **Windows** for everything. Mixing them is possible but is the main source of "it works in one terminal but not the other" problems.

---

## Quick health check

Once everything is installed, all of these should print a version with no error:

```bash
kubectl version --client
helm version --short
eksctl version          # only if you installed it
aws --version           # only if you installed eksctl
```
