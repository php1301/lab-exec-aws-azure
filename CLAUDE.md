# CONTEXT.md
> If using Claude Code, rename this file to CLAUDE.md — it will be auto-loaded each session.
> If using ChatGPT Codex or another tool, paste this file at the start of every session.

---

## Who I am

I'm Fury, a Senior DevOps/Platform Engineer (~4 years, primarily AWS) relocating
from Ho Chi Minh City to Vancouver. Repositioning toward a multi-cloud
(AWS/Azure/GCP) profile for the Vancouver tech market.

---

## Files in this repo

| File | Role |
|------|------|
| `lab-dr-fundamentals.md` | **LAB 01** — DR on Kubernetes. Stages, goals, expected failures. |
| `lab-aiml-kubernetes.md` | **LAB 02** — AI/ML on k8s (KEDA, Karpenter, GPU, DRA). Stages, goals, expected failures. |
| `lab-addendum-kargo-cost-tiers.md` | **REFERENCE ONLY** — not a lab. Read silently for budget/infra tier decisions and Kargo context. Never walk through it as a lab. |

Read all three before doing anything. Lab files drive what we build. The addendum is background you silently apply.

---

## Folder structure

```
labs/
├── lab-dr-fundamentals.md
├── lab-aiml-kubernetes.md
├── lab-addendum-kargo-cost-tiers.md
├── CLAUDE.md                         ← this file
│
├── infra/                            ← IaC layer: cluster provisioning only
│   ├── terragrunt.hcl                ← root config (remote state, provider defaults)
│   ├── _modules/                     ← reusable Terraform modules (eks, aks, vpc, karpenter-iam)
│   ├── local/                        ← Tier 0: k3d shell scripts, no Terraform
│   ├── aws/
│   │   ├── primary/terragrunt.hcl
│   │   └── secondary/terragrunt.hcl
│   └── azure/
│       └── primary/terragrunt.hcl
│
├── lab-01-dr/
│   ├── README.md
│   ├── setup/
│   ├── apps/                         ← raw 3-tier app manifests
│   ├── gitops/
│   │   ├── app-of-apps/              ← root ArgoCD Application
│   │   ├── apps/                     ← child Applications (api, worker, postgres)
│   │   └── appsets/                  ← ApplicationSet for multi-cluster
│   ├── runbooks/
│   └── clusters/
│       ├── primary/
│       └── secondary/
│
└── lab-02-aiml/
    ├── README.md
    ├── setup/
    ├── apps/
    │   ├── inference-service/        ← fake vLLM stub (Dockerfile + manifests)
    │   ├── worker/                   ← RabbitMQ consumer
    │   └── ci/                       ← GitHub Actions workflow + local act alternative
    ├── gitops/
    │   ├── app-of-apps/              ← root ArgoCD Application
    │   └── apps/                     ← children: keda, prometheus, inference-app, worker-app, dra
    ├── keda/
    ├── karpenter/                    ← NodePool + EC2NodeClass (manifests only, IaC installs controller)
    └── dra/
```

---

## Key architectural rules — don't break these

**IaC vs GitOps separation**
- `infra/` = cluster existence, IAM, networking. Terragrunt/Terraform. Run once.
- `lab-XX/gitops/` = what runs on clusters. ArgoCD. Never mix.
- Karpenter controller → `infra/` (needs IAM before cluster is ready)
- Karpenter NodePool/EC2NodeClass manifests → `lab-02-aiml/karpenter/` (GitOps is fine for these)

**Terragrunt pattern**
- `_modules/` has one module definition per resource type
- `aws/primary/` and `aws/secondary/` call the same module with different inputs
- No copy-pasting Terraform code across environments

**App of Apps — both labs**
- Both labs use App of Apps. Never flatten to a single Application pointing at raw manifests.
- Lab 02: Karpenter is NOT a child Application (see IaC rule above)

**Lab 02 CI/CD loop**
```
code push → CI builds image → pushes to registry → updates image tag in Git
→ ArgoCD detects drift → rolls out new Deployment → KEDA watches it automatically
```
CI scope is minimal: build, push, update tag. Not a full pipeline.
Local: use `act` or a shell script + local registry. Cloud: GitHub Actions + ECR/ACR.

---

## My level — calibrate here

**Know well:** Kubernetes, Helm, ArgoCD basics, Terraform, AWS core services
**Newer to me:** DRA API objects, Kargo Freight/Stage model, Karpenter NodePool/EC2NodeClass, Terragrunt dependency graph

Don't explain Pods or Deployments. Do explain the newer concepts when they first appear.

---

## How we work

- **Scaffold, don't complete.** Skeletons with `# TODO` comments. I fill them in.
- **Stages are sequential.** Per stage: scaffold minimum to start, name 2-3 things I figure out myself, surface expected failures without solving them.
- **I'm stuck on X** → hint only. **Show me the answer for X** → full solution.
- **Budget stated** → silently check addendum for infra tier. Default: Tier 0 (local k3d).
- **Cloud resources** → remind me to tear down when the session is done.

---

## Session triggers

| I say | You do |
|-------|--------|
| `start lab 01` | Scaffold lab-01-dr/ + infra/local/, App of Apps skeleton, Stage 1 app skeleton. Ask what's unclear. |
| `start lab 02` | Scaffold lab-02-aiml/ + infra/local/ + infra/aws/, App of Apps skeleton, CI/CD loop skeleton, Stage 1 skeleton. Ask what's unclear. |
| `stage N` | Scaffold only what Stage N needs. Surface failure points. Leave TODOs. Wait. |
| `done stage N` | Confirm what Stage N proved. Scaffold Stage N+1. |
| `add kargo` | Read addendum Kargo section. Scaffold as Stage 6 inside lab-01-dr/gitops/kargo/. Not a new lab. |
| `budget is $X` | Silently pick infra tier from addendum. Scaffold accordingly. |
