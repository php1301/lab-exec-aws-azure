# Lab: Disaster Recovery on Kubernetes
### Learn by doing — reasoning-first, minimal copy-paste

---

## Part 0: Mental model before touching anything

Before you write a single manifest, you need these concepts cold. Not memorized — *understood*. Every decision in the lab traces back to one of these.

---

### The core vocabulary

**RPO — Recovery Point Objective**
The maximum amount of data loss your business can tolerate, expressed in time.
"RPO = 1 hour" means: if disaster strikes, losing up to 1 hour of data is acceptable. Anything older than 1 hour must survive.
This drives your *backup and replication frequency*. If RPO = 1 hour, you must replicate state at least every 60 minutes.

**RTO — Recovery Time Objective**
The maximum time the system can be down before business impact becomes unacceptable.
"RTO = 10 minutes" means: from the moment you declare an outage, you have 10 minutes to restore service.
This drives your *failover automation and runbook speed*. Manual steps that take 20 minutes kill a 10-minute RTO.

**SLA — Service Level Agreement**
The *contractual promise* you make to customers about availability.
"99.95% SLA" = ~4.4 hours of allowed downtime per year.
SLA is the business contract. RTO/RPO are the engineering targets you design to in order to *meet* that SLA.

**The relationship:** SLA sets the ceiling → RTO/RPO are the engineering constraints → your DR architecture is built to satisfy RTO/RPO.

**SLO — Service Level Objective**
Your *internal* target, tighter than the SLA. If SLA = 99.95%, your internal SLO might be 99.99% so you have buffer before breaching customer contracts. SLO is what your monitoring and alerting is actually tuned to.

**SLI — Service Level Indicator**
The actual metric you measure. Latency p99, error rate, availability percentage. SLI is the data; SLO is the target; SLA is the contract.

**MTTR — Mean Time To Recovery**
Average time to restore service after an incident. Closely related to RTO but descriptive (what actually happened) vs. prescriptive (what must happen).

**MTBF — Mean Time Between Failures**
How often you expect failures. High MTBF = rare failures. Influences how much you invest in DR vs. reliability engineering.

**RPO/RTO trade-off to internalize:**
- Lower RPO = more frequent replication = higher cost and complexity
- Lower RTO = more automation and hot standby = higher cost
- You cannot have RPO=0 and RTO=0 cheaply. Every DR design is a negotiation between these and cost.

---

### DR tiers (know where your lab fits)

| Tier | Pattern | RTO | RPO | Cost |
|------|---------|-----|-----|------|
| Cold standby | Infrastructure exists but off. Manual restore from backup. | Hours–days | Hours | Low |
| Warm standby | Scaled-down replica running, syncing data, no live traffic | Minutes–hours | Minutes | Medium |
| Hot standby / Active-passive | Full replica running, traffic switchable in seconds | Seconds–minutes | Seconds | High |
| Active-active | Traffic runs on both sites simultaneously, no failover needed | Near-zero | Near-zero | Very high |

Your CV bullet claimed sub-10-minute RTO for 12+ apps — that's **warm-to-hot standby** territory. That's what this lab simulates.

---

### What "failover" actually means mechanically

When primary fails, failover = three problems you must solve simultaneously:
1. **Traffic problem** — DNS, load balancer, or ingress must stop sending to dead cluster and start sending to standby
2. **State problem** — the standby cluster must have recent enough data (RPO) and it must be consistent (no split-brain)
3. **Configuration problem** — the standby cluster must have the same application configuration, secrets, and infrastructure state as primary

GitOps (ArgoCD) solves #3. Data replication tools solve #2. DNS TTL and ingress controllers solve #1. Your lab will touch all three.

---

### What ArgoCD's role is specifically

ArgoCD is not a DR tool. It is a GitOps continuous delivery tool. Its role in DR is:
- Git repo = source of truth for all cluster state (Deployments, Services, ConfigMaps, Helm values)
- ArgoCD on secondary cluster watches the same Git repo as primary
- When you need to failover, secondary is already running the same app version because ArgoCD keeps it synced
- You are solving the **configuration problem** with ArgoCD, not the traffic or state problems

This distinction matters in interviews. If someone asks "how did ArgoCD contribute to your RTO?" the answer is: "It eliminated the time to deploy and configure applications on the standby cluster — that was already done continuously."

---

### Split-brain — the problem nobody explains well

If both clusters think they are primary and both accept writes, you get split-brain: two diverging states that cannot be cleanly merged. Classic example: user places order on cluster-A, payment processed on cluster-A. Cluster-B (which thinks it's primary) doesn't see this. User gets charged twice when you try to reconcile.

Split-brain is why **fencing** matters — the mechanism that guarantees the old primary cannot accept writes before the new primary takes over. In k8s DR, fencing is usually done at the ingress/DNS layer (old primary gets no traffic) or at the database layer (read-only mode enforced on demotion).

Your lab doesn't need to implement full fencing, but you should understand why it exists and where it would live.

---

## Part 1: Business problem statement

**The scenario:**

You work at a fintech SaaS company. You have one production Kubernetes cluster (call it `cluster-primary`). It runs 3 services: a REST API, a worker queue processor, and a PostgreSQL database. Your largest enterprise customer has contractually required 99.95% availability with an RTO of 10 minutes.

Your engineering manager asks: *"If us-east-1 goes down tonight, what happens to that customer?"*

Current answer: downtime until you provision a new cluster and redeploy everything manually. That's hours. That breaches the SLA.

Your job: design and implement a DR setup where:
- A secondary cluster (`cluster-secondary`) exists and mirrors primary's application state
- A runbook exists that can be executed to failover traffic in under 10 minutes
- A quarterly drill validates this RTO claim with actual timing

This is what you're building in the lab.

---

## Part 2: Local environment design

### What you need installed
- `kind` or `k3d` — for running multiple local k8s clusters (k3d is faster, kind is more common in tutorials so easier to Google)
- `kubectl` — with context switching between clusters (learn `kubectx` or just alias)
- `argocd` CLI
- `helm`
- A local DNS trick — you'll use `/etc/hosts` or a local CoreDNS hack to simulate DNS-based failover

### Cluster topology for the lab

```
cluster-primary     → simulates "AWS us-east-1"
cluster-secondary   → simulates "Azure eastus" (or AWS us-west-2, doesn't matter)
```

Both clusters are local. Both will run ArgoCD. You'll designate one ArgoCD instance as the *management plane* that controls both clusters (hub-spoke model) — this is the production pattern. Or you can run ArgoCD independently on each cluster and point both at the same Git repo — this is simpler and also valid.

**Recommended for learning:** start with independent ArgoCD per cluster, same Git repo. Graduate to hub-spoke after you understand what's happening.

### Git repo structure to create

Design this yourself, but think about:
- How do you separate cluster-specific values (different ingress hostnames, different resource limits) from shared app config?
- Where do secrets live? (Hint: not in Git. Research `Sealed Secrets` or `External Secrets Operator`.)
- How does ArgoCD know which environment to deploy to?

Research: ArgoCD ApplicationSets, Helm values files per environment, Kustomize overlays. Pick one approach and understand *why* you chose it.

---

## Part 3: Lab stages

Work through these in order. Don't skip to stage 3 without completing stage 1.

---

### Stage 1: Foundations — what does "cluster state" even mean?

**Goal:** Understand what you're actually protecting before you build protection.

**Tasks:**
1. Create `cluster-primary` with k3d or kind
2. Deploy a simple 3-tier app manually (kubectl apply, no GitOps yet): a Deployment, a Service, a ConfigMap, and a PostgreSQL StatefulSet using a Helm chart
3. Write some data to PostgreSQL via the app
4. **Simulate disaster:** delete the entire namespace. `kubectl delete namespace app`
5. Time how long it takes you to restore from scratch by re-applying everything manually

**What you'll feel:** pain. This is your baseline. Write down the time. This is your "before DR" RTO.

**Question to answer before moving on:**
- What survived the namespace deletion? (Hint: check PersistentVolumes)
- What is the difference between a PV, a PVC, and a StorageClass in terms of what gets deleted?
- What does this tell you about where your real data loss risk is?

---

### Stage 2: GitOps baseline — ArgoCD as config source of truth

**Goal:** Git becomes the source of truth. Restoring app config becomes `git repo + argocd sync`.

**Tasks:**
1. Create a Git repo (GitHub, local Gitea, whatever)
2. Push all your manifests from Stage 1 into the repo with a sensible directory structure
3. Install ArgoCD on `cluster-primary`
4. Create an ArgoCD Application that points to your repo. Let ArgoCD sync and deploy your app.
5. **Simulate config disaster:** manually change a Deployment's replica count with kubectl. Watch ArgoCD detect drift and revert it.
6. **Simulate full cluster loss:** delete the namespace again. This time, restore using only ArgoCD sync. Time it.

**Expected problems you'll hit:**
- ArgoCD sync order matters — if your Deployment references a ConfigMap that doesn't exist yet, sync fails. Research: ArgoCD sync waves and sync phases.
- Secrets in Git — you'll have a PostgreSQL password somewhere. Figure out how to handle this without committing plaintext. Research Sealed Secrets. Getting this wrong is realistic and common.
- ArgoCD self-management — does ArgoCD back itself up? What happens if ArgoCD itself is gone? Research ArgoCD disaster recovery docs.

**What you'll measure:** time from "namespace deleted" to "app healthy" with GitOps. Compare to Stage 1. This delta is the value GitOps adds to RTO.

---

### Stage 3: Secondary cluster — warm standby

**Goal:** A second cluster runs the same app, always synced, ready to receive traffic.

**Tasks:**
1. Create `cluster-secondary` with k3d/kind
2. Install ArgoCD on it (or register it with primary's ArgoCD — research hub-spoke)
3. Point secondary's ArgoCD at the same Git repo, same manifests
4. Both clusters now run your app. Neither receives real traffic yet — secondary is warm standby.

**Questions to research and answer:**
- If both clusters write to different PostgreSQL instances, how do you keep data in sync? (Research: PostgreSQL streaming replication, Zalando postgres-operator, or just logical replication concepts)
- If both clusters write to the *same* external database, what is the dependency risk?
- For this lab, you can skip real DB replication — use a separate PostgreSQL per cluster and accept RPO = "last backup." But *document* why this is an RPO trade-off.

**Expected problem:** your app on secondary probably uses hardcoded hostnames or service URLs that only exist on primary. Find every place this is true and fix it using environment-specific Helm values.

---

### Stage 4: Failover runbook — the thing that determines your RTO

**Goal:** A documented, executable, timed runbook that switches traffic from primary to secondary.

**Traffic switching for local lab:**
- Edit `/etc/hosts` to point your app's hostname to secondary's IP (simulates DNS failover)
- Or set up a local nginx/HAProxy as a "global load balancer" and switch its upstream

**Your runbook must include:**
1. Detection — how do you know primary is down? (For lab: just kill the cluster)
2. Decision — who is authorized to declare a failover? (For lab: just you, but think about why this matters in prod)
3. Fencing — how do you prevent primary from accepting writes if it comes back? (For lab: document the step, even if you can't fully implement it locally)
4. Traffic switch — the actual DNS/ingress change, with exact commands
5. Validation — how do you verify secondary is serving traffic correctly? What health checks run?
6. Communication — who do you notify? (For lab: just write a template)

**Execute the runbook. Time it.** From "primary cluster killed" to "app validated on secondary." This is your measured RTO.

If it's over 10 minutes, find what's slow. Is it DNS TTL? Is it ArgoCD sync taking too long? Is it manual steps that could be scripted? Fix each bottleneck and re-run.

**This iteration loop is the actual skill.** Not the final working state — the debugging of why your RTO is 18 minutes and getting it to 8.

---

### Stage 5: Quarterly drill simulation

**Goal:** Prove repeatability. A DR setup you've only run once isn't a DR setup.

**Tasks:**
1. Let some time pass (or just reset your mental state)
2. Fail back to primary: reverse the failover, simulate primary "recovering"
3. Run the failover again, this time with a twist — introduce a complication:
   - Secondary's ArgoCD is out of sync (you made a manual change)
   - The PostgreSQL on secondary has a schema migration that didn't run
   - Your runbook has a step that no longer works because you updated a tool version
4. Document what broke, why, and what the runbook update is

**The insight this teaches:** DR runbooks rot. The drill is not just practice — it's the mechanism that keeps the runbook accurate.

---

## Part 4: What to document (for CV credibility)

After completing the lab, write a post-mortem style document that includes:

- Architecture diagram of both clusters, traffic flow, ArgoCD sync paths
- Your measured RTO (actual number from your drill, not aspirational)
- Your RPO (what data loss would occur given your PostgreSQL setup)
- Three things that broke during the lab and how you fixed them
- What you would add if this were a real cloud environment (Velero for backup, Route53 for DNS failover, real cross-region DB replication)

This is what you put in your Docusaurus. This is what you reference in interviews. "My lab measured RTO was 8 minutes. In production I'd expect X additional overhead from Y factors."

Honest lab results beat fabricated production claims every time.

---

## Part 5: Concepts to research independently (don't skip these)

These are not in the lab steps but will come up in interviews:

- **Velero** — backup and restore for Kubernetes workloads and PVs. What does it protect that ArgoCD doesn't?
- **Chaos engineering** — Chaos Mesh, LitmusChaos. How do you validate DR without waiting for real failures?
- **Active-active vs active-passive** — when does active-active make sense and why is it harder?
- **Database DR specifically** — PostgreSQL HA (Patroni), replication lag as RPO risk, read replicas vs synchronous standby
- **Ingress and DNS TTL** — why does a 5-minute DNS TTL create a 5-minute floor on your RTO even if everything else is instant?
- **Stateless vs stateful DR** — why is stateless app DR easy and stateful DR hard? (Everything in k8s is "easy" except the database)

---

## What this lab actually proves you can do

When an interviewer asks about your DR experience after this lab, you can say:

- "I built a two-cluster GitOps-based DR setup locally using ArgoCD and k3d, executed a timed failover runbook, and measured actual RTO."
- "The main bottleneck I found was ArgoCD sync time and DNS propagation, which I addressed by pre-syncing secondary and lowering TTL."
- "In a real environment I'd add Velero for stateful workload backup and use Route53 health checks for automated DNS failover, which I didn't implement locally but understand the design for."

That is a credible answer. It's honest about scope. It shows you understand the real problems, not just the happy path.
