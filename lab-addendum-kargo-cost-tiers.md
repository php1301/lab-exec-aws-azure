# Lab Addendum: Kargo + Cost-Tiered Setup Guide
### Kargo's role in DR, and cheapest-to-standard infra for both labs

---

## Part A: Does Kargo fit in the DR lab?

**Short answer: Yes, but it solves a different layer than what DR is fundamentally about.**

Here's the honest breakdown.

### What Kargo actually is

<cite index="36-1">Kargo handles promotion: given a new artifact, it moves that artifact through the right stages with the right verification and approvals. ArgoCD handles deployment: given a desired state in Git, it makes the cluster reflect it.</cite>

The mental model: ArgoCD = deployment engine. Kargo = promotion orchestrator on top of ArgoCD.

Kargo's core objects:
- **Warehouse** — watches for new artifacts (image tags, Helm chart versions, Git commits)
- **Freight** — an immutable snapshot of artifact versions at a point in time
- **Stage** — a promotion target (dev → staging → prod, or primary → secondary)
- **Promotion** — the act of moving Freight from one Stage to the next, with verification gates

### Where Kargo fits in the DR context

Your DR lab has two clusters: primary and secondary. Without Kargo, your workflow is: push to Git → ArgoCD on both clusters syncs → secondary is always at the same version as primary (passive mirror).

That works. But it doesn't teach you *promotion-aware* DR, which is a real pattern:

**Pattern: Kargo as promotion gate before secondary cluster**

Instead of secondary blindly following every commit:
1. Kargo promotes Freight: `dev → staging → primary`
2. Only after primary is verified healthy does Kargo promote the same Freight to `secondary`
3. Failover runbook: switch traffic to secondary, which is guaranteed to have a verified Freight version

This gives you: secondary is never ahead of primary, secondary only has versions that passed verification, and you have an audit trail of exactly what's deployed where and when.

**Concrete use in your lab:** Add a Kargo Stage for each cluster. Add a verification step between primary and secondary promotion — a simple HTTP health check or Prometheus metric gate. Now your "quarterly drill" includes validating that Kargo's promotion history correctly reflects the state of both clusters.

### Where Kargo does NOT fit in DR

Kargo does not help with:
- DNS failover (traffic switching)
- Database state replication (RPO)
- RTO measurement (timing your runbook)
- Fencing (preventing split-brain)

If you add Kargo to the DR lab, it enriches the GitOps/promotion layer only. The other three DR problems remain unchanged. Don't confuse "Kargo is here" with "my DR is more complete."

### Honest take: should you add it to the lab?

<cite index="40-1">The concepts of Warehouse → Freight → Stage → Promotion are genuinely different from how most teams think about deployments. Engineers take a couple of days to internalize the model before they can configure things correctly without trial and error.</cite>

**Recommendation:** Do the DR lab first without Kargo, get your RTO measured and your failover runbook working. Then add Kargo as a Stage 6 extension. This way you understand what it adds rather than fighting two new tools simultaneously.

**CV value:** Being able to say "I used Kargo to gate secondary cluster promotion — secondary only received verified Freight" is a legitimate and current thing to mention. It shows you understand the ArgoCD ecosystem beyond just the basic tool.

---

## Part B: Cost-tiered setup guide — both labs

The goal: understand what you can do free, what costs <$10/month, and what a real multi-cloud setup costs. You pick the tier based on what you're trying to prove.

---

### Tier 0: Fully local — $0

**What you can cover:**

| Lab | Coverage |
|---|---|
| DR lab: Stages 1–4 | 100% — both clusters local, full ArgoCD, runbook drill, RTO measurement |
| DR lab: Stage 5 (drill) | 100% |
| AI/ML lab: Stages 1–3 (KEDA) | 100% — k3d + RabbitMQ + Prometheus, no GPU needed |
| AI/ML lab: Stage 6 (DRA fake driver) | 100% — kind + fake DRA driver |
| Karpenter | 0% — requires AWS APIs |
| GPU Operator / real GPU | 0% — requires NVIDIA hardware |

**Tools:**
- `k3d` or `kind` — runs k8s clusters in Docker
- `helm` — install everything
- Docker Desktop or Rancher Desktop (OrbStack on Mac is fastest)
- Local Git repo or free GitHub

**Resource requirements:** A laptop with 16GB RAM can run two k3d clusters simultaneously with KEDA, ArgoCD, Prometheus, and RabbitMQ. 8GB is tight but possible if you're careful with resource limits.

**k3d vs kind — pick one:**
- k3d: faster startup, better for multi-cluster (built-in load balancer), less community tutorials
- kind: slower, more community resources to Google, standard for most lab guides you'll find

For DR lab (2 clusters): k3d is better. For DRA (need specific k8s version features): kind is better.

**DNS simulation locally:**
For the DR failover traffic switch, use `/etc/hosts` editing or run a local nginx as "global load balancer." Not realistic but teaches the concept.

---

### Tier 1: AWS free tier + spot — $0–15/month

This tier adds real cloud networking and gets you Karpenter partially.

**What's available on AWS free tier:**
- EC2: 750 hours/month of t2.micro or t3.micro (12 months after account creation)
- EKS control plane: **NOT free** — $0.10/hr = $73/month. This is the trap.

**Workaround for EKS cost:** Don't use EKS. Use a t3.medium spot instance (~$0.008-0.013/hr) and install k3s on it directly. k3s is a lightweight k8s distribution — it's not EKS but it's real k8s on real AWS infrastructure.

**What this unlocks:**
- Real EC2 networking (VPCs, security groups, ENIs)
- Real AWS IAM practice
- Route53 for DNS-based failover simulation (minimal cost, ~$0.50/month for a hosted zone)
- S3 for Velero backup destination (free tier: 5GB)

**Karpenter on this tier:** Karpenter requires an EKS cluster (it talks to EKS APIs). On a raw k3s instance, you can't run real Karpenter. But you can: deploy Karpenter in "dry-run" mode to understand its provisioning decisions, or use `eksctl` to create an EKS cluster for a few hours, test Karpenter, then delete it to avoid ongoing control plane cost.

**Estimated cost for DR lab on this tier:**
- 2x t3.small spot instances (primary + secondary cluster nodes): ~$0.006/hr each = ~$9/month running 24/7 (turn off when not studying → <$2/month)
- Route53 hosted zone: $0.50/month
- S3 for Velero: free tier covers it
- **Total: ~$2-5/month if disciplined about stopping instances**

**Setup pattern:**
```
AWS Account
├── t3.small spot (EC2) → k3s "primary cluster" → simulates AWS us-east-1
├── t3.small spot (EC2) → k3s "secondary cluster" → simulates AWS us-west-2
└── Route53 hosted zone → DNS failover between the two
```

---

### Tier 2: AWS EKS + AKS — true multi-cloud DR — $80-150/month

This is where your CV bullet becomes fully defensible. Two managed clusters, two clouds, real DNS failover.

**Cost breakdown:**

| Component | Cost |
|---|---|
| EKS control plane | $73/month |
| AKS control plane | **$0** — AKS control plane is free |
| EKS worker node: 1x t3.medium on-demand | ~$30/month |
| AKS worker node: 1x Standard_B2s on-demand | ~$30/month |
| Route53 health check + failover routing | ~$1-2/month |
| Azure DNS (optional, for AKS ingress) | ~$0.50/month |
| **Total** | **~$135/month** |

**Cost reduction tactics:**
- Use spot/preemptible nodes: EKS t3.medium spot = ~$9/month, AKS spot ~$9/month → drops to ~$90/month
- Only run when actively labbing: spin up for a weekend, delete clusters when done. A full weekend of lab = ~$10-15 total
- Use `eksctl` to create/delete EKS in minutes — don't leave it running

**What this gives you:**
- Real ArgoCD hub-spoke: one ArgoCD managing both EKS and AKS
- Real DNS failover: Route53 health check on EKS, failover record pointing to AKS ingress IP
- Real cross-cloud networking concepts (even if you don't implement VPN peering)
- Credible CV claim: "I built a two-cluster DR setup across AWS EKS and Azure AKS"

**AKS free control plane is the key unlock here.** <cite index="51-1">AKS includes the control plane free; EKS and GKE Standard charge $0.10/hr.</cite> This is why multi-cloud (EKS + AKS) is actually cheaper than two EKS clusters for this lab.

**Setup pattern:**
```
AWS Account                           Azure Account
├── EKS cluster (us-east-1)          ├── AKS cluster (eastus)
│   ├── ArgoCD (hub)                 │   ├── ArgoCD (spoke, managed by hub)
│   ├── App: Deployment + Service    │   ├── App: same Freight via Kargo
│   └── Ingress (ALB)                │   └── Ingress (Azure LB)
│                                    │
└── Route53                          └── Azure DNS (optional)
    ├── primary.yourdomain.com → EKS ALB
    ├── secondary.yourdomain.com → AKS LB
    └── app.yourdomain.com → health-check-based failover
```

---

### Tier 3: GPU lab — $0 to $5 per session

For the AI/ML lab, GPU is a separate concern from cluster cost.

**Option A: Local — $0, if you have an NVIDIA GPU**
If your laptop or desktop has any NVIDIA GPU (even a GTX 1060, RTX 2060), you can install the NVIDIA driver, GPU Operator, and actually see real `nvidia.com/gpu` resources. Time-slicing works on consumer GPUs. MIG requires A100/H100 (not realistic locally).

Check: `nvidia-smi` → if it shows something, you have a real GPU for the lab.

**Option B: AWS spot GPU instance — ~$0.21-0.50/hr**
- `g4dn.xlarge` (Tesla T4 GPU): $0.21/hr spot → ~$1.68 for 8 hours of lab
- `g5.xlarge` (A10G GPU): $0.37/hr spot → ~$3 for 8 hours
- `g4dn.xlarge` is the sweet spot: cheap enough to be disposable, T4 supports time-slicing and MIG-lite

**What a 4-8 hour g4dn.xlarge session gives you:**
- Install GPU Operator on EKS or raw k3s
- See real `kubectl get nodes -o json | jq '.items[].status.allocatable'` showing `nvidia.com/gpu: 1`
- Configure time-slicing: set replicas=4, watch 4 pods schedule on 1 physical GPU
- See DCGM Exporter metrics in Prometheus
- Test KEDA scaling based on real DCGM metric
- Install DRA driver, see real ResourceSlice with actual GPU attributes (T4 memory, UUID, index)

**Total cost for a complete GPU session: $1.68-$3. Do this once. It's worth it.**

**Option C: GCP spot GPU — sometimes cheaper**
GCP's `n1-standard-4` + `nvidia-tesla-t4` accelerator: varies by region but often $0.15-0.25/hr spot. GCP also has a $300 free credit for new accounts — enough for extensive GPU labbing if you're a new GCP user.

**Option D: Lambda Labs / Vast.ai — GPU rental by the hour**
For pure GPU experimentation (not k8s orchestration): Lambda Labs rents A10 at $0.60/hr, Vast.ai has community GPUs from $0.10/hr. But these don't give you k8s control — use AWS/GCP for GPU + k8s integration.

---

### Tier 4: Karpenter — requires EKS, minimal viable cost

Karpenter is AWS-only (there are ports for Azure and GCP but they're less mature). You need a real EKS cluster.

**Cheapest Karpenter lab:**
1. Create an EKS cluster with `eksctl` (control plane only, no nodes): $0.10/hr = $0.80 for 8 hours
2. Install Karpenter, configure a NodePool with t3.micro instances
3. Deploy a pending pod → watch Karpenter provision a node → observe in under 60 seconds
4. Delete pod → wait for consolidation → node terminates
5. Delete EKS cluster when done

**Total for a Karpenter session: ~$1-3 depending on how many nodes you spin up and how long you leave them.**

**GPU + Karpenter together:**
1. EKS cluster: $0.80 for 8 hours
2. Karpenter NodePool pointing at g4dn.xlarge spot
3. Deploy a pod requesting `nvidia.com/gpu: 1`
4. Watch Karpenter provision the GPU node (~3-5 min with pre-baked GPU AMI)
5. Watch GPU Operator DaemonSet install, GPU advertised
6. Pod schedules, runs

**Total for this session: ~$2-5 for the 8 hours including one GPU node running for ~2-3 hours.**

---

### Recommended lab progression by cost

| Stage | What to do | Cost |
|---|---|---|
| Week 1 | DR lab Stages 1-4, KEDA lab Stages 1-3 | $0 local |
| Week 2 | Add Kargo to DR lab, DRA fake driver | $0 local |
| Week 3 (optional) | Tier 1: 2x t3.small spot on AWS, Route53 failover | <$5 |
| Weekend session | GPU session: g4dn.xlarge spot, install GPU Operator, time-slicing, DCGM | $1.68-3 |
| Weekend session | Karpenter: EKS control plane + 1 NodePool + GPU node | $2-5 |
| Optional | Tier 2: EKS + AKS multi-cloud DR | $10-20 for a weekend |

**Total realistic spend to cover everything: $15-30 if you do all cloud sessions.** You don't need to run anything continuously. Create → lab → delete.

---

### The `eksctl` delete discipline

This is what separates expensive cloud labs from cheap ones:

```
# Create
eksctl create cluster --name lab-dr --region us-east-1 --nodes 1 --node-type t3.medium

# Lab for a day

# Delete EVERYTHING when done (control plane + nodes + VPC)
eksctl delete cluster --name lab-dr --region us-east-1
```

If you forget to delete: $73/month control plane fee + node costs. Set a phone alarm. This is a real failure mode people hit.

Same for Azure:
```
az group delete --name lab-rg --yes --no-wait
```

AKS deletes everything in the resource group.

---

### One-time setup cost estimate for full credibility

To honestly say you've run every CV bullet in a real environment:

| Session | Duration | Est. cost |
|---|---|---|
| Local DR lab (full) | 1-2 weeks, $0 | $0 |
| AWS t3.small 2-cluster DR | 2 weekends | ~$5 |
| EKS + AKS multi-cloud DR | 1 weekend | ~$15 |
| GPU session (g4dn.xlarge) | 1 day | ~$3 |
| Karpenter session (EKS) | 1 day | ~$3 |
| **Total** | | **~$26** |

That's the cost of one bubble tea per session to turn every bullet on your CV from "I larped this" to "I built and measured this."
