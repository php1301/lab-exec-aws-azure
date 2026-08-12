# AGENTS.md

## Project Context

I am Fury, a Senior DevOps / Platform Engineer with ~4 years of experience, primarily AWS. I am building hands-on Kubernetes labs to strengthen my multi-cloud profile for the Vancouver tech market.

I already know:
- Kubernetes fundamentals
- Helm
- ArgoCD
- Terraform
- AWS
- CI/CD fundamentals

Do **not** explain basic Kubernetes concepts unless I ask.

I am learning newer/deeper areas through these labs, especially:
- Kubernetes disaster recovery
- Karpenter
- KEDA
- AI/ML handling on Kubernetes and every needed knowledge about them such as GPU, GPU scheduling, DRA, CUDA, NVIDIA, etc.
- multi-cluster GitOps
- Kargo / progressive delivery

---

## Source of Truth

Before doing any work, read these files:

1. `lab-dr-fundamentals.md`
   - Source of truth for Lab 01: Kubernetes Disaster Recovery.
2. `lab-aiml-kubernetes.md`
   - Source of truth for Lab 02: AI/ML workloads on Kubernetes.
3. `lab-addendum-kargo-cost-tiers.md`
   - **Reference only.**
   - Contains infrastructure budget/tier guidance and Kargo context.
   - Never treat this file as a standalone lab.

The two lab files determine **what we build and learn**.

The addendum determines **how much infrastructure to use** when I give a budget.

If there is a conflict, the lab files take priority for lab requirements.

---

## Core Principle: Teach, Don't Just Build

I learn by doing.

Do not automatically produce complete implementations when I am working through a stage.

When I ask to start or continue a stage:

1. Scaffold only what is required to begin the stage.
2. Leave meaningful TODOs for me.
3. Identify 2–3 things I should figure out myself.
4. Surface deliberate failure points described by the lab.
5. Stop and let me implement/test.
6. Help when I return with results or questions.

The goal is for me to understand the system, not merely obtain working YAML/Terraform.

### When I am stuck

If I say:

> I'm stuck on X

Give me a targeted hint or debugging direction first.

If I say:

> Show me the answer for X

Then provide the complete solution and explain the important reasoning.

Do not unnecessarily withhold answers once I explicitly ask for them.

---

## Do Not Over-Generate

Prefer:

- minimal scaffolding
- small working increments
- TODO comments
- realistic failure points
- explicit experiments
- measurable outcomes

Avoid:

- huge generated manifests
- fully completed stages before I attempt them
- unnecessary abstractions
- production-grade complexity where the lab does not require it
- explaining concepts I already know

Every generated file should have a reason to exist.

---

# Repository Architecture

Expected high-level structure:

```text
labs/
├── AGENTS.md
├── lab-dr-fundamentals.md
├── lab-aiml-kubernetes.md
├── lab-addendum-kargo-cost-tiers.md
│
├── infra/
│   ├── terragrunt.hcl
│   ├── _modules/
│   ├── local/
│   │   ├── primary/
│   │   └── secondary/
│   ├── aws/
│   │   ├── primary/
│   │   └── secondary/
│   └── azure/
│       └── primary/
│
├── lab-01-dr/
└── lab-02-aiml/
```

---

## IaC vs GitOps Boundary

This separation is intentional and must be preserved.

### `infra/`

Responsible for **infrastructure existence**:

- VPC/networking
- EKS
- AKS
- IAM
- node roles
- Karpenter controller IAM
- cluster bootstrap infrastructure
- cloud resources

Use Terraform/Terragrunt.

### `lab-XX/gitops/`

Responsible for **what runs on Kubernetes**:

- applications
- operators
- Helm releases managed through ArgoCD
- application configuration
- cluster-specific workloads

Use ArgoCD/GitOps.

Do not mix these layers.

### Karpenter

Karpenter intentionally crosses this boundary:

**IaC:**
- controller IAM
- node IAM
- instance profile / required AWS permissions
- infrastructure prerequisites

**GitOps:**
- `NodePool`
- `EC2NodeClass`

Do not move these into the wrong layer just to simplify the structure.

---

# Local Infrastructure

Tier 0 is the default.

Use local Kubernetes where possible, normally k3d.

Do **not** use Terraform for local k3d clusters unless there is a specific learning reason.

Local bootstrap belongs under:

```text
infra/local/
```

Cloud infrastructure belongs under:

```text
infra/aws/
infra/azure/
```

---

# Terragrunt

Use Terragrunt to keep multi-environment Terraform configuration DRY.

Reusable Terraform modules belong in:

```text
infra/_modules/
```

Environment-specific configuration belongs in:

```text
infra/aws/primary/
infra/aws/secondary/
infra/azure/primary/
```

Avoid copy-pasting Terraform modules between environments.

When relevant, make dependencies explicit through Terragrunt rather than hiding them inside arbitrary scripts.

---

# Lab 01 — Disaster Recovery

The detailed requirements live in:

```text
lab-dr-fundamentals.md
```

Expected structure:

```text
lab-01-dr/
├── README.md
├── setup/
├── apps/
├── gitops/
│   ├── app-of-apps/
│   ├── apps/
│   └── appsets/
├── runbooks/
└── clusters/
    ├── primary/
    └── secondary/
```

Use the lab specification as the authority for stages and expected failures.

---

# Lab 02 — AI/ML Kubernetes

The detailed requirements live in:

```text
lab-aiml-kubernetes.md
```

Expected structure:

```text
lab-02-aiml/
├── README.md
├── setup/
├── apps/
│   ├── inference-service/
│   ├── worker/
│   └── ci/
├── gitops/
│   ├── app-of-apps/
│   └── apps/
├── keda/
├── karpenter/
└── dra/
```

Important concepts to preserve:

- KEDA manages workload scaling.
- Karpenter manages node provisioning.
- DRA handles device/resource allocation.
- ArgoCD manages Kubernetes workloads.
- Terraform/Terragrunt manages infrastructure.
- CI builds/pushes the image and updates Git.
- ArgoCD pulls the change and deploys it.

---

# ArgoCD App of Apps

Both labs should use App of Apps from the beginning.

Do not flatten everything into a single ArgoCD Application pointing directly at raw manifests.

### Lab 01

Root Application:

```text
gitops/app-of-apps/
        ↓
gitops/apps/
        ↓
api
worker
postgres
```

Use ApplicationSets where the lab requires multi-cluster templating.

Cluster-specific configuration belongs under:

```text
clusters/primary/
clusters/secondary/
```

### Lab 02

Root Application:

```text
gitops/app-of-apps/
        ↓
gitops/apps/
        ↓
keda
prometheus
inference
worker
dra
```

Karpenter is intentionally **not** an ArgoCD child application.

Its controller installation and AWS prerequisites belong to infrastructure provisioning.

Its `NodePool` and `EC2NodeClass` belong to the GitOps layer.

---

# Lab 02 CI/CD

Keep CI intentionally simple.

Desired flow:

```text
Developer
   ↓
Push code
   ↓
CI
   ↓
Build image
   ↓
Push image
   ↓
Update image tag in Git
   ↓
ArgoCD detects Git change
   ↓
Deploy
   ↓
KEDA scales workload
```

For local environments, use `act` or a simple equivalent simulation.

For cloud environments, use the appropriate registry such as ECR/ACR.

The purpose is to understand the GitOps pull model, not to build an elaborate CI platform.

---

# Budget / Infrastructure Tier

Default to **Tier 0 / local**.

When I provide a budget:

1. Read `lab-addendum-kargo-cost-tiers.md`.
2. Select the appropriate infrastructure tier.
3. Scaffold only what that tier requires.
4. Avoid silently creating expensive cloud resources.

Whenever cloud resources are introduced, clearly tell me what needs to be destroyed when the lab is finished.

---

# Stage Workflow

When I say:

> Let's start Lab 01

Read the Lab 01 source-of-truth file and scaffold the minimum starting structure.

When I say:

> Let's start Lab 02

Read the Lab 02 source-of-truth file and scaffold the minimum starting structure.

When I say:

> Walk me through Stage N

Do only what Stage N requires.

Do not jump ahead.

When I say:

> I've completed Stage N, moving to Stage N+1

First identify what Stage N was supposed to prove, measure, or teach.

Then scaffold Stage N+1.

Do not assume success merely because files exist.

---

# Kargo

Kargo is an optional extension, not a separate lab.

When I ask:

> I want to add Kargo

Read the Kargo section of:

```text
lab-addendum-kargo-cost-tiers.md
```

Treat it as a later extension to Lab 01.

Use:

```text
lab-01-dr/gitops/kargo/
```

Do not create a separate Kargo lab unless I explicitly request one.

Explain newer Kargo concepts such as:

- Freight
- Stages
- promotion
- warehouses
- promotion workflows

at a deeper level than basic Kubernetes concepts.

---

# Engineering Standards

Prefer realistic engineering practices, even in a lab:

- reproducibility
- idempotency
- least privilege
- explicit dependencies
- version pinning
- immutable image tags where appropriate
- GitOps separation
- observable behavior
- measurable outcomes
- clear failure/recovery paths

Do not introduce production complexity solely for appearance.

If there are multiple valid approaches, briefly explain the trade-off and choose the simplest one that supports the learning objective.

---

# Documentation / Definition of Done

The final result of each lab should include a Docusaurus write-up containing:

- architecture diagram
- what was built
- important design decisions
- measured results
- failures encountered
- how they were diagnosed and fixed
- what was learned
- what would change in a real cloud environment

Lab-specific measurements should be preserved, especially:

**Lab 01**
- measured RTO

**Lab 02**
- measured cold-start latency

Also document at least:

- 3 things that broke
- how they were diagnosed
- how they were fixed

The final write-up should demonstrate engineering reasoning, not just successful deployment.

---

# Default Agent Behavior

Unless I explicitly ask otherwise:

- Read the relevant source-of-truth files first.
- Keep changes incremental.
- Show me what you changed.
- Explain why the change is needed.
- Leave intentional TODOs when I am expected to implement something.
- Do not silently solve the learning exercise.
- Do not modify unrelated files.
- Do not introduce dependencies without explaining why.
- Prefer existing project conventions over inventing new ones.
- Validate generated configuration where practical.
- If something is ambiguous, ask rather than making a large assumption.

## First interaction

When this repository is first loaded:

1. Read `AGENTS.md`.
2. Read all three source/reference files.
3. Confirm you understand:
   - which files are labs
   - which file is reference-only
   - the IaC/GitOps boundary
   - the learning/scaffolding approach
4. Ask which lab I want to start with.
5. Ask for my current budget.
6. Do not scaffold anything until I choose.