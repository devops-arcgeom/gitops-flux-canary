<div align="right">
  🌍 <b>English</b> &nbsp;|&nbsp; <a href="README.ru.md"><b>Русский</b></a>
</div>

<div align="left">
  ⬅️ Back to <a href="https://github.com/devops-arcgeom/devops-portfolio#track-c"><b>DevOps Portfolio</b></a> &nbsp;·&nbsp; <b>Topic:</b> delivery &nbsp;·&nbsp; <a href="https://github.com/devops-arcgeom/helm-platform-charts"><b>helm-platform-charts</b></a> &nbsp;·&nbsp; <a href="https://github.com/devops-arcgeom/zero-trust-cicd"><b>zero-trust-cicd</b></a>
</div>

<div align="center">

# Trunk-Based GitOps &amp; Canary Delivery

### One Branch. Automated Dev. SLO-Gated Canary Prod.

**FluxCD v2 reconciling immutable OCI Helm releases with Istio STRICT mTLS and Flagger auto-rollback.**

<br />

[![Downtime](https://img.shields.io/badge/RELEASE%20DOWNTIME-0%25-10B981?style=for-the-badge&logo=flux&logoColor=white)](#overview)
[![Rollback](https://img.shields.io/badge/AUTO--ROLLBACK-%3C%203%20MIN-5468FF?style=for-the-badge)](#how-it-works)
[![Istio](https://img.shields.io/badge/ISTIO-STRICT%20MTLS-466BB0?style=for-the-badge&logo=istio&logoColor=white)](#security)
[![Branching](https://img.shields.io/badge/TRUNK%20BRANCH-1%20(MAIN)-0EA5E9?style=for-the-badge)](#overview)

<p>
  <a href="#overview">💎 <b>Overview</b></a> &nbsp;·&nbsp;
  <a href="#features">✨ <b>Features</b></a> &nbsp;·&nbsp;
  <a href="#how-it-works">⚡ <b>How It Works</b></a> &nbsp;·&nbsp;
  <a href="#security">🛡️ <b>Security</b></a> &nbsp;·&nbsp;
  <a href="#deploy">🚀 <b>Quick Start</b></a> &nbsp;·&nbsp;
  <a href="#files">📚 <b>Files</b></a> &nbsp;·&nbsp;
  <a href="#faq">❓ <b>FAQ</b></a>
</p>

<p>
  <a href="#deploy"><img src="https://img.shields.io/badge/%F0%9F%9A%80%20QUICK%20START-0066FF?style=for-the-badge" alt="Quick Start" /></a>
  <a href="progressive-delivery/flagger/metric-templates.yaml"><img src="https://img.shields.io/badge/SLO%20TEMPLATES-181717?style=for-the-badge&logo=istio&logoColor=white" alt="SLO Templates" /></a>
  <a href="https://github.com/devops-arcgeom/devops-portfolio#projects"><img src="https://img.shields.io/badge/%E2%AC%85%20ALL%20REPOS-10B981?style=for-the-badge" alt="All Repos" /></a>
</p>

</div>

---

<a id="overview"></a>
## 💎 Overview &amp; Measured Impact

Replaces long-lived GitFlow branches with a **single main branch** reconciled continuously by FluxCD v2. Automated image updates stay strictly scoped to dev, while prod deploys progress through Istio + Flagger guarded by VictoriaMetrics SLOs.

| Challenge | Before | **After (Measured Impact)** |
| :--- | :--- | :--- |
| **Branch Drift** | Separate dev/stage/prod branches | **1 trunk branch (main)** with directory-isolated envs |
| **Big-Bang Outages** | 100% traffic switches immediately | **0% unplanned downtime** via 20% → 40% → 60% → 100% rollout |
| **Slow Rollbacks** | Manual diagnosis during incidents | **&lt; 3 min auto-rollback** after 3 SLO breaches |
| **Unapproved Prod Changes** | Automation mutates prod directly | **4-eyes PR gate** required for production |

> 🚀 Topic: **delivery** — runs identically on AWS EKS or On-Premises Kubernetes.

---

<a id="features"></a>
## ✨ Key Features

<table>
<tr>
<td valign="top" width="50%">

### 🔁 FluxCD v2 Automation
* **Native OCI HelmRelease** with automatic remediation retries and zero Redis dependency
* **Image Automation** scanning every 2m and updating only dev setter markers
* **Tiered priorities** (10000 dev / 50000 stage / 100000 prod + PDB)

</td>
<td valign="top" width="50%">

### 🕸️ Istio + Flagger SLO Gates
* **STRICT mTLS** encrypting all east-west pod traffic automatically
* **Dark Launch (0% traffic)** testable via the X-Canary: true header
* **VictoriaMetrics checks** enforcing ≥ 99% success rate &amp; ≤ 1000 ms p95 latency

</td>
</tr>
</table>

---

<a id="how-it-works"></a>
## ⚡ How It Works

1. **New SemVer artifact lands** in the private OCI registry from Zero-Trust CI/CD.
2. **Flux updates dev automatically** via the scoped setter marker inside dev values.
3. **Stage verifies, prod requires PR** — explicit 4-eyes review merges updates into main.
4. **Flagger shifts traffic progressively** — promotes on green VictoriaMetrics SLOs or rolls back automatically.

```mermaid
flowchart LR
    OCI["OCI Registry\nImages & Charts"] --> IMG["Flux Image Auto\n(dev only)"] --> GIT["GitOps main\n(dev | stage | prod)"]
    GIT --> FLUX["FluxCD v2\nHelmRelease"] --> FLAG["Flagger Canary\n20% → 100%"] --> ISTIO["Istio Mesh\nSTRICT mTLS"]
    ISTIO -.->|Golden Signals| VM["VictoriaMetrics\n≥ 99% · ≤ 1s p95"] -.->|SLO gate| FLAG
```

---

<a id="security"></a>
## 🛡️ Security &amp; Reliability

<table>
<tr>
<td valign="top" width="50%">

### 🔒 Cluster-Wide STRICT mTLS
Blocks plaintext pod-to-pod communication across every mesh-enabled namespace.

</td>
<td valign="top" width="50%">

### 🛡️ Scoped Auto-Commit
ImageUpdateAutomation commits strictly inside dev — stage and prod require Pull Requests.

</td>
</tr>
<tr>
<td valign="top" width="50%">

### ↩️ &lt; 3 min Auto-Rollback
Three consecutive SLO breaches return 100% of traffic cleanly to the primary revision.

</td>
<td valign="top" width="50%">

### 🧱 Production Priority &amp; PDB
Prod holds priority 100000 and minAvailable 2 to survive cluster maintenance.

</td>
</tr>
</table>

---

<a id="deploy"></a>
## 🚀 Quick Start

| Step | Action | Check |
| :-: | :--- | :--- |
| **1** | Bootstrap FluxCD with image-automation controllers | flux check |
| **2** | Apply Istio STRICT mTLS &amp; Envoy scrape | PeerAuthentication active |
| **3** | Apply Flagger MetricTemplates &amp; watch rollout | get canary -w |

<details>
<summary>📋 <b>View Bootstrap Commands</b></summary>

```console
flux check --pre
flux bootstrap gitlab \
  --owner=acme-platform --repository=gitops --branch=main \
  --path=clusters/production --token-auth \
  --components-extra=image-reflector-controller,image-automation-controller
kubectl apply -f progressive-delivery/istio/mesh-policies.yaml
kubectl apply -f progressive-delivery/istio/vmpodscrape.yaml
kubectl apply -f progressive-delivery/flagger/metric-templates.yaml
```

</details>

---

<a id="files"></a>
## 🏗️ Tech Stack &amp; Key Files

<div align="center">
  <img src="https://skillicons.dev/icons?i=kubernetes,gitlab,grafana" alt="Kubernetes, GitLab, Grafana" />
</div>

<br />

| File | Purpose |
| :--- | :--- |
| **[clusters/production/apps.yaml](clusters/production/apps.yaml)** | Root Flux Kustomization (prune &amp; wait) |
| **[clusters/production/image-automation/image-update.yaml](clusters/production/image-automation/image-update.yaml)** | Dev-only image setter automation |
| **[apps/platform-app/environments/prod/helmrelease.yaml](apps/platform-app/environments/prod/helmrelease.yaml)** | OCI HelmRelease with retries |
| **[progressive-delivery/istio/mesh-policies.yaml](progressive-delivery/istio/mesh-policies.yaml)** | STRICT mTLS &amp; Istio Gateway |
| **[progressive-delivery/flagger/metric-templates.yaml](progressive-delivery/flagger/metric-templates.yaml)** | VictoriaMetrics SLO templates |

<details>
<summary>📂 <b>View Directory Tree</b></summary>

```text
gitops-flux-canary/
├── clusters/production/    # apps.yaml + image-automation/
├── apps/platform-app/      # sources/ + environments/{dev,stage,prod}
├── progressive-delivery/   # istio/ + flagger/metric-templates.yaml
├── .gitignore
├── LICENSE
├── README.md
└── README.ru.md
```

</details>

---

<a id="faq"></a>
## ❓ Quick FAQ

<details>
<summary><b>Can Flux accidentally update prod?</b></summary>

No — only dev carries the image-policy marker, and ImageUpdateAutomation is scoped strictly to the dev directory.

</details>

<details>
<summary><b>How do engineers test a canary before live users?</b></summary>

Send the X-Canary: true header during the 0% Dark Launch phase to route straight to the new version.

</details>

---

<div align="center">

<p>
  <a href="https://github.com/devops-arcgeom/devops-portfolio#track-c">🏠 <b>Back to Portfolio</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/devops-arcgeom/helm-platform-charts"><b>helm-platform-charts</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/devops-arcgeom/zero-trust-cicd"><b>zero-trust-cicd</b></a> &nbsp;·&nbsp;
  <a href="#deploy">quick start</a> &nbsp;·&nbsp;
  <a href="#security">security</a> &nbsp;·&nbsp;
  <a href="#faq">faq</a>
</p>

<p><b>Part of the <a href="https://github.com/devops-arcgeom/devops-portfolio">DevOps Portfolio</a> — Topic: delivery.</b></p>

<p><sub>#GitOps &nbsp;·&nbsp; #FluxCD &nbsp;·&nbsp; #Istio &nbsp;·&nbsp; #Flagger &nbsp;·&nbsp; #Canary</sub></p>

</div>
