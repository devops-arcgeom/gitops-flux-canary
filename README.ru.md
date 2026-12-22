<div align="right">
  🌍 <a href="README.md"><b>English</b></a> &nbsp;|&nbsp; <b>Русский</b>
</div>

<div align="left">
  ⬅️ Назад к <a href="https://github.com/devops-arcgeom/devops-portfolio/blob/main/README.ru.md#track-c"><b>DevOps-портфолио</b></a> &nbsp;·&nbsp; <b>Тег:</b> delivery &nbsp;·&nbsp; <a href="https://github.com/devops-arcgeom/helm-platform-charts/blob/main/README.ru.md"><b>helm-platform-charts</b></a> &nbsp;·&nbsp; <a href="https://github.com/devops-arcgeom/zero-trust-cicd/blob/main/README.ru.md"><b>zero-trust-cicd</b></a>
</div>

<div align="center">

# Trunk-Based GitOps и Canary-релизы

### Одна ветка. Авто-доставка в dev. Canary-защита prod по SLO.

**FluxCD v2 синхронизирует неизменяемые OCI Helm-релизы с Istio STRICT mTLS и автооткатом Flagger.**

<br />

[![Downtime](https://img.shields.io/badge/ПРОСТОЙ%20РЕЛИЗОВ-0%25-10B981?style=for-the-badge&logo=flux&logoColor=white)](#overview)
[![Rollback](https://img.shields.io/badge/АВТООТКАТ-%3C%203%20МИН-5468FF?style=for-the-badge)](#how-it-works)
[![Istio](https://img.shields.io/badge/ISTIO-STRICT%20MTLS-466BB0?style=for-the-badge&logo=istio&logoColor=white)](#security)
[![Branching](https://img.shields.io/badge/ОСНОВНАЯ%20ВЕТКА-1%20(MAIN)-0EA5E9?style=for-the-badge)](#overview)

<p>
  <a href="#overview">💎 <b>Обзор</b></a> &nbsp;·&nbsp;
  <a href="#features">✨ <b>Возможности</b></a> &nbsp;·&nbsp;
  <a href="#how-it-works">⚡ <b>Как работает</b></a> &nbsp;·&nbsp;
  <a href="#security">🛡️ <b>Безопасность</b></a> &nbsp;·&nbsp;
  <a href="#deploy">🚀 <b>Запуск</b></a> &nbsp;·&nbsp;
  <a href="#files">📚 <b>Файлы</b></a> &nbsp;·&nbsp;
  <a href="#faq">❓ <b>FAQ</b></a>
</p>

<p>
  <a href="#deploy"><img src="https://img.shields.io/badge/%F0%9F%9A%80%20БЫСТРЫЙ%20СТАРТ-0066FF?style=for-the-badge" alt="Быстрый старт" /></a>
  <a href="progressive-delivery/flagger/metric-templates.yaml"><img src="https://img.shields.io/badge/ШАБЛОНЫ%20SLO-181717?style=for-the-badge&logo=istio&logoColor=white" alt="Шаблоны SLO" /></a>
  <a href="https://github.com/devops-arcgeom/devops-portfolio/blob/main/README.ru.md#projects"><img src="https://img.shields.io/badge/%E2%AC%85%20ВСЕ%20РЕПО-10B981?style=for-the-badge" alt="Все репо" /></a>
</p>

</div>

---

<a id="overview"></a>
## 💎 Обзор и измеримый эффект

Заменяет долгоживущие ветки GitFlow **единой веткой main**, которую непрерывно синхронизирует FluxCD v2. Автообновление тегов ограничено только dev, а релизы в prod проходят через Istio + Flagger под контролем метрик VictoriaMetrics.

| Задача | Было | **Стало (измеримый эффект)** |
| :--- | :--- | :--- |
| **Расхождение веток** | Отдельные ветки dev/stage/prod | **1 ветка main** с окружениями по папкам |
| **Падения при выкатке** | 100% трафика переключается сразу | **0% простоя** через шаги 20% → 40% → 60% → 100% |
| **Долгие откаты** | Ручной разбор инцидентов | **Автооткат &lt; 3 мин** после 3 нарушений SLO |
| **Несогласованный prod** | Автоматика правит prod напрямую | **Ревью PR в 4 глаза** обязательно для prod |

> 🚀 Тег: **delivery** — работает одинаково на AWS EKS и On-Premises Kubernetes.

---

<a id="features"></a>
## ✨ Ключевые возможности

<table>
<tr>
<td valign="top" width="50%">

### 🔁 Автоматизация FluxCD v2
* **Нативный OCI HelmRelease** с автоповторами при сбое и без зависимости от Redis
* **Image Automation** сканирует теги каждые 2 мин и меняет только маркер dev
* **Уровни приоритета** (10000 dev / 50000 stage / 100000 prod + PDB)

</td>
<td valign="top" width="50%">

### 🕸️ Контроль SLO (Istio + Flagger)
* **STRICT mTLS** автоматически шифрует весь east-west трафик между подами
* **Dark Launch (0% трафика)** проверяется заголовком X-Canary: true
* **Проверки VictoriaMetrics:** ≥ 99% успешных ответов и ≤ 1000 мс p95

</td>
</tr>
</table>

---

<a id="how-it-works"></a>
## ⚡ Как это работает

1. **Новый SemVer-артефакт попадает** в приватный OCI registry из Zero-Trust CI/CD.
2. **Flux обновляет dev автоматически** строго по маркеру в values окружения dev.
3. **Stage проверяется, prod требует PR** — явное ревью в 4 глаза сливает изменения в main.
4. **Flagger плавно сдвигает трафик** — продвигает релиз при зелёных SLO или сам откатывает назад.

```mermaid
flowchart LR
    OCI["OCI Registry\nОбразы и чарты"] --> IMG["Flux Image Auto\n(только dev)"] --> GIT["GitOps main\n(dev | stage | prod)"]
    GIT --> FLUX["FluxCD v2\nHelmRelease"] --> FLAG["Flagger Canary\n20% → 100%"] --> ISTIO["Istio Mesh\nSTRICT mTLS"]
    ISTIO -.->|Golden Signals| VM["VictoriaMetrics\n≥ 99% · ≤ 1с p95"] -.->|SLO-гейт| FLAG
```

---

<a id="security"></a>
## 🛡️ Безопасность и надёжность

<table>
<tr>
<td valign="top" width="50%">

### 🔒 Глобальный STRICT mTLS
Запрещает незашифрованный трафик между подами во всех namespace с mesh.

</td>
<td valign="top" width="50%">

### 🛡️ Ограниченный автокоммит
ImageUpdateAutomation коммитит только в папку dev — stage и prod требуют PR.

</td>
</tr>
<tr>
<td valign="top" width="50%">

### ↩️ Автооткат &lt; 3 мин
Три подряд нарушения SLO мгновенно возвращают 100% трафика на primary.

</td>
<td valign="top" width="50%">

### 🧱 Приоритет prod и PDB
У prod приоритет 100000 и minAvailable 2 для защиты при обслуживании нод.

</td>
</tr>
</table>

---

<a id="deploy"></a>
## 🚀 Быстрый старт

| Шаг | Действие | Проверка |
| :-: | :--- | :--- |
| **1** | Выполнить bootstrap FluxCD с image-automation | flux check |
| **2** | Применить Istio STRICT mTLS и сбор Envoy-метрик | PeerAuthentication активен |
| **3** | Применить MetricTemplate Flagger и следить за канарейкой | get canary -w |

<details>
<summary>📋 <b>Показать команды bootstrap</b></summary>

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
## 🏗️ Стек и ключевые файлы

<div align="center">
  <img src="https://skillicons.dev/icons?i=kubernetes,gitlab,grafana" alt="Kubernetes, GitLab, Grafana" />
</div>

<br />

| Файл | Назначение |
| :--- | :--- |
| **[clusters/production/apps.yaml](clusters/production/apps.yaml)** | Корневой Flux Kustomization (prune и wait) |
| **[clusters/production/image-automation/image-update.yaml](clusters/production/image-automation/image-update.yaml)** | Автообновление тегов только для dev |
| **[apps/platform-app/environments/prod/helmrelease.yaml](apps/platform-app/environments/prod/helmrelease.yaml)** | OCI HelmRelease с автоповторами |
| **[progressive-delivery/istio/mesh-policies.yaml](progressive-delivery/istio/mesh-policies.yaml)** | STRICT mTLS и Istio Gateway |
| **[progressive-delivery/flagger/metric-templates.yaml](progressive-delivery/flagger/metric-templates.yaml)** | Шаблоны SLO для VictoriaMetrics |

<details>
<summary>📂 <b>Показать дерево файлов</b></summary>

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
## ❓ Частые вопросы

<details>
<summary><b>Может ли Flux случайно обновить prod?</b></summary>

Нет — маркер image-policy стоит только в dev, а ImageUpdateAutomation ограничен исключительно каталогом dev.

</details>

<details>
<summary><b>Как проверить канарейку в prod до реальных пользователей?</b></summary>

Передайте заголовок X-Canary: true на этапе Dark Launch (0% трафика), чтобы попасть прямо на новую версию.

</details>

---

<div align="center">

<p>
  <a href="https://github.com/devops-arcgeom/devops-portfolio/blob/main/README.ru.md#track-c">🏠 <b>Назад к портфолио</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/devops-arcgeom/helm-platform-charts/blob/main/README.ru.md"><b>helm-platform-charts</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/devops-arcgeom/zero-trust-cicd/blob/main/README.ru.md"><b>zero-trust-cicd</b></a> &nbsp;·&nbsp;
  <a href="#deploy">запуск</a> &nbsp;·&nbsp;
  <a href="#security">безопасность</a> &nbsp;·&nbsp;
  <a href="#faq">faq</a>
</p>

<p><b>Часть <a href="https://github.com/devops-arcgeom/devops-portfolio/blob/main/README.ru.md">DevOps-портфолио</a> — Тег: delivery.</b></p>

<p><sub>#GitOps &nbsp;·&nbsp; #FluxCD &nbsp;·&nbsp; #Istio &nbsp;·&nbsp; #Flagger &nbsp;·&nbsp; #Canary</sub></p>

</div>
