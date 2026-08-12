# Lab: AI/ML Workloads on Kubernetes
### GPU scheduling, KEDA autoscaling, Karpenter, DRA — reasoning-first

---

## Part 0: The mental model map

Before touching anything, you need to understand what each piece of this stack actually does and — critically — what it does NOT do. Most confusion in this space comes from blurring responsibilities across tools.

```
┌─────────────────────────────────────────────────────────────┐
│                      YOUR AI WORKLOAD                       │
│           (inference pod, training job, batch job)          │
└───────────────────┬─────────────────────────────────────────┘
                    │ requests resources
                    ▼
┌─────────────────────────────────────────────────────────────┐
│              POD SCHEDULING LAYER                           │
│   kube-scheduler / KAI-Scheduler                            │
│   "Which node does this pod land on?"                       │
│   Inputs: node affinity, taints/tolerations,                │
│           resource availability, topology                    │
└───────────────────┬─────────────────────────────────────────┘
                    │ asks: what nodes exist?
                    ▼
┌─────────────────────────────────────────────────────────────┐
│              NODE PROVISIONING LAYER                        │
│   Karpenter (AWS) / Cluster Autoscaler                      │
│   "What EC2 instances should I launch for these pods?"      │
│   Lives at the cluster level, talks to AWS APIs             │
└───────────────────┬─────────────────────────────────────────┘
                    │ nodes have GPUs, need exposing
                    ▼
┌─────────────────────────────────────────────────────────────┐
│              GPU EXPOSURE LAYER                             │
│   NVIDIA GPU Operator → device plugin OR DRA driver         │
│   "How does Kubernetes know GPUs exist on this node?"       │
│   Advertises nvidia.com/gpu or ResourceSlice objects        │
└───────────────────┬─────────────────────────────────────────┘
                    │ pods scale based on what signal?
                    ▼
┌─────────────────────────────────────────────────────────────┐
│              AUTOSCALING LAYER (PODS)                       │
│   KEDA                                                      │
│   "How many inference pods should run right now?"           │
│   Reads queue depth, GPU metrics, HTTP load — not CPU       │
└─────────────────────────────────────────────────────────────┘
```

**The chain in plain English:**
KEDA decides how many pods you need → pods stay Pending if no GPU nodes exist → Karpenter sees Pending pods → Karpenter launches a GPU EC2 instance → GPU Operator installs drivers and exposes GPUs → scheduler places the pod → pod runs.

Each layer is independent. You can have KEDA without Karpenter (manual nodes). You can have Karpenter without KEDA (static replica counts). You can have neither and still use GPU Operator. Understanding where one tool's job ends and the next begins is the actual interview question.

---

## Core vocabulary — GPU edition

**CUDA**
NVIDIA's parallel computing platform. When people say "CUDA workload" they mean software written to run on NVIDIA GPU hardware via the CUDA runtime. You don't need to program CUDA, but you need to understand: CUDA code requires a specific driver version on the host. This is why GPU node setup is more complex than CPU node setup — driver version mismatches between the container's CUDA version and the host driver will silently fail or crash.

**CUDA version vs Driver version**
These are not the same. CUDA version = what the application was compiled against (in the container image). Driver version = what's installed on the host. NVIDIA maintains a compatibility matrix. If your inference container uses CUDA 12.4 and your host has driver 520, it won't work. This is a real operational pain point. Know it.

**nvidia.com/gpu — the device plugin model (legacy, still common)**
The old way. NVIDIA's device plugin runs on each node, counts the physical GPUs, and advertises them to the k8s API as `nvidia.com/gpu: N`. Pods request `nvidia.com/gpu: 1`. The scheduler allocates one whole GPU per pod. Simple, opaque, limited.

Problems with this model:
- One pod = one whole GPU, even if the pod uses 5% of it
- No way to express "I need a GPU with 40GB VRAM" — just "I need a GPU"
- No topology awareness (NVLink, multi-GPU placement)
- No sharing semantics in the API itself

**DRA — Dynamic Resource Allocation (new, GA since k8s 1.34)**
The new Kubernetes-native framework for specialized hardware. Instead of opaque integer counts, DRA introduces proper API objects:
- `ResourceSlice` — node-level advertisement of what hardware exists and its properties
- `ResourceClaim` — pod-level declaration of what hardware the pod needs
- `DeviceClass` — cluster-level policy for a category of devices
- `ResourceClaimTemplate` — like PVC template but for hardware

What DRA lets you express that device plugins cannot:
- "I need any GPU with ≥ 20GB VRAM"
- "I need 2 GPUs connected via NVLink on the same node"
- "I need a MIG 3g.20gb slice, not a whole GPU"
- Hardware health is visible in pod status

**GPU sharing strategies — this is a common interview topic**

| Strategy | How it works | Memory isolation | Fault isolation | Use case |
|---|---|---|---|---|
| Time-slicing | GPU context switches between pods like CPU time-slicing | No | No | Dev, batch, latency-tolerant |
| MPS (Multi-Process Service) | Processes share CUDA context concurrently | Partial | No (one crash can kill others) | Trusted, concurrent CUDA workloads |
| MIG (Multi-Instance GPU) | Hardware-level partitioning into slices | Yes | Yes | Production multi-tenant, A100/H100 only |
| DRA + HAMi | Software fractional allocation with enforced limits | Soft limits | Partial | Any GPU, fine-grained |

Know which hardware supports which: MIG requires A100, H100, or H200. Time-slicing works on any NVIDIA GPU. MPS is experimental in k8s. DRA is the direction everything is heading.

**GPU Operator**
A Kubernetes operator from NVIDIA that installs and manages the entire GPU software stack on nodes: kernel driver, CUDA toolkit, container runtime hook, device plugin, DCGM exporter for metrics. Think of it as "GPU node setup, automated." In production you always use GPU Operator rather than installing drivers manually.

**DCGM — Data Center GPU Manager**
NVIDIA's tool for GPU telemetry: utilization, memory used, temperature, power draw, error counts. DCGM Exporter makes these metrics available to Prometheus. This is how you feed GPU metrics into KEDA for autoscaling — the signal chain is: GPU → DCGM Exporter → Prometheus → KEDA ScaledObject.

**Karpenter vs Cluster Autoscaler**
Both provision nodes. Key difference: Cluster Autoscaler works with pre-defined node groups (fixed instance types). Karpenter provisions any instance type dynamically based on what the pending pods actually need. For GPU workloads this matters enormously: Cluster Autoscaler forces you to pre-define "GPU node group uses g5.xlarge". Karpenter can pick g5.xlarge, g5.2xlarge, or g6.xlarge depending on cost and availability at the moment the pod is pending.

**KEDA vs HPA**
HPA scales pods based on CPU/memory from the metrics-server. KEDA scales pods based on anything — queue depth, GPU utilization, HTTP request rate, custom Prometheus queries. For AI inference: CPU usage is a terrible signal (inference pods wait on GPU, CPU looks idle). GPU queue depth or request latency is the right signal. HPA cannot read these. KEDA can.

**vLLM**
The dominant open-source LLM inference server in 2026. You'll see it in every real AI/ML on k8s setup. It exposes Prometheus metrics including `num_requests_waiting` (queue depth) — this is the KEDA trigger signal for inference autoscaling. You don't need to understand the internals, but you need to know what it is.

**KAI Scheduler**
NVIDIA donated this to CNCF at KubeCon EU 2026 (from their Run:ai acquisition). It extends kube-scheduler with gang scheduling (all pods of a distributed training job schedule together or none do), hierarchical queuing, and topology-aware GPU placement. Optional for your lab but important to know exists.

**Kueue**
Kubernetes-native job queue. When you have more training jobs than GPU capacity, Kueue holds jobs in a queue and releases them as GPU nodes become available. Works alongside Karpenter: Kueue holds pods pending → Karpenter provisions nodes → Kueue releases jobs. You'll research this in Stage 4.

---

## Part 1: Business problem statement

**The scenario:**

You work at a company running an AI inference platform. You serve three types of workloads:

1. **LLM inference** — a vLLM server serving a 7B parameter model. Traffic spikes unpredictably (10x during business hours, near-zero at 3am). Each pod needs 1 whole GPU. You can't over-provision 10 GPU nodes 24/7 — too expensive.

2. **Image classification** — a lightweight model. Each inference request uses maybe 8% of a GPU. Running one pod per GPU is wasteful. You need GPU sharing.

3. **Batch training jobs** — nightly fine-tuning runs. Lower priority than inference. Need GPU nodes only when running, then nodes should terminate.

Your engineering manager asks:
- "Why are we paying for GPU nodes at 3am when there's zero traffic?"
- "Why does one image classification pod get a whole GPU when it uses 8% of it?"
- "Why does a training job sometimes half-start, run for 20 minutes, then fail because it couldn't schedule all its workers?"

These are exactly the problems this stack solves. Your lab simulates each one.

---

## Part 2: Local lab constraints and honest scoping

**What you can and cannot lab locally:**

| Component | Local lab | What you do instead |
|---|---|---|
| Real GPU | Requires physical NVIDIA GPU | Fake with node labels + fake-device-plugin, or use a cheap cloud GPU for GPU-specific stages |
| Karpenter | AWS-specific, talks to EC2 API | Can't run fully locally. Learn the concepts, write the manifests, test on EKS free tier or use kwok to simulate nodes |
| KEDA | Cloud-agnostic, runs on any k8s | Fully labable locally with k3d + any message queue |
| DRA | Needs k8s 1.34+, GPU for real driver | Can simulate with fake DRA driver or kind with DRA enabled |
| KEDA + GPU metrics | Needs real DCGM | Fake Prometheus metrics manually or use a mock exporter |

**Recommended lab split:**

- **Stages 1-3: Local with k3d** — KEDA fundamentals, scaling patterns, understanding why CPU-based scaling fails for AI workloads. These stages are 100% local, no GPU needed.
- **Stage 4: Cloud GPU node (optional)** — GPU Operator, time-slicing, MIG. Use an AWS g4dn.xlarge spot instance for a few hours ($0.16-0.50/hr). This is where you see real nvidia.com/gpu.
- **Stage 5: Karpenter concepts** — Write real NodePool and EC2NodeClass manifests, understand the provisioning logic, test on EKS or document as theoretical.
- **Stage 6: DRA** — Run with kind using fake DRA driver, or on the cloud GPU node.

---

## Part 3: Lab stages

---

### Stage 1: Why HPA fails for AI workloads

**Goal:** Internalize the problem before building the solution.

**Setup:** k3d cluster, deploy a fake "inference service" — a simple HTTP server that sleeps for 500ms per request (simulating GPU-bound work). The server's CPU usage during this sleep is near zero.

**Tasks:**
1. Deploy the fake inference service with `replicas: 1`
2. Configure standard HPA targeting 50% CPU
3. Use a load generator (`hey` or `k6`) to send 100 concurrent requests
4. Watch what happens: requests queue up, latency spikes, but CPU stays low, HPA does nothing
5. Observe the failure mode — the pod is "idle" from HPA's perspective while it's actually overwhelmed

**What you'll feel:** This is the exact problem. Write down: "HPA scales on the wrong signal. My inference pod's CPU is low because it's waiting on I/O (GPU in production). I need to scale on queue depth or request latency."

**Question to answer:** What would the right scaling signal be for this workload? (There are multiple valid answers — think through them before looking up KEDA.)

---

### Stage 2: KEDA fundamentals — queue-based scaling

**Goal:** Understand KEDA's architecture, then implement queue-based autoscaling.

**What to research first (before deploying anything):**
- KEDA's three components: Operator, Metrics Adapter, ScaledObject/ScaledJob
- What is a ScaledObject vs a ScaledJob? When do you use each?
- What is a TriggerAuthentication and why does it exist?
- What does `minReplicaCount: 0` mean and why is it important for AI workloads?

**Setup:** k3d cluster + RabbitMQ (deploy via Helm) + KEDA (deploy via Helm)

**Business problem framing:** Your image processing service reads from a RabbitMQ queue. When queue depth = 0, you want 0 pods (saving cost). When queue depth is 100, you want 10 pods. When queue depth is 1000, you want 50 pods.

**Tasks:**
1. Deploy RabbitMQ, deploy KEDA
2. Deploy a worker Deployment (replicas: 0 initially) — a simple script that reads from a queue and sleeps 2 seconds per message
3. Create a TriggerAuthentication for RabbitMQ credentials
4. Create a ScaledObject pointing at your worker, triggered by RabbitMQ queue depth, minReplica: 0, maxReplica: 10
5. Publish 0 messages — verify worker scales to 0
6. Publish 50 messages — watch workers scale up, process messages, scale back to 0

**Expected failures you'll hit:**
- TriggerAuthentication secret is in the wrong namespace (KEDA is namespace-scoped)
- Queue name in ScaledObject doesn't match actual queue name (typo, case sensitive)
- Workers scale up but can't connect to RabbitMQ (service DNS resolution inside the pod)
- Scale-down happens too fast and messages are lost (learn: `cooldownPeriod` and connection draining)
- `minReplicaCount: 0` and the first message arrives — there's a cold-start delay. How long? Why? Can you reduce it?

**What you'll measure:** time from "first message published" to "first worker pod Ready." This is your KEDA cold-start latency. Understand every second of it.

---

### Stage 3: KEDA for inference — scaling on the right metric

**Goal:** Scale an inference service on request queue depth, not CPU.

**The problem with Stage 2's setup for inference:** RabbitMQ queue depth is great for async batch workers. Real inference is synchronous — user sends HTTP request, waits for response. The queue is implicit (HTTP server's request queue), not explicit (message queue). How do you scale on that?

**Research before building:**
- KEDA HTTP Add-on — what does it add and why does the default KEDA not handle HTTP scaling?
- Prometheus scaler in KEDA — how does it work?
- What metric would vLLM expose that you could scale on? (`num_requests_waiting` in Prometheus format)

**Setup:** k3d + KEDA + Prometheus (deploy via kube-prometheus-stack Helm chart)

**Tasks:**
1. Deploy your fake inference service from Stage 1, but this time make it expose a Prometheus metric: `inference_requests_in_queue` (a gauge you manually increment/decrement in the fake server, or use a simple counter)
2. Deploy Prometheus, confirm it scrapes your service's metrics endpoint
3. Create a KEDA ScaledObject using the Prometheus scaler, targeting your custom metric
4. Load test: send requests faster than the service processes them → metric climbs → KEDA scales up pods → throughput increases → metric drops → KEDA scales down

**Expected failures:**
- Prometheus can't scrape your service (ServiceMonitor vs scrape config, labels must match)
- KEDA Prometheus scaler can't reach Prometheus (service URL wrong, namespace)
- Scaling up pods doesn't actually help because your fake service has no real concurrency — understand: more pods = more throughput only if the bottleneck is per-pod, not shared

**Key insight to extract:** In production, the KEDA trigger for LLM inference would be vLLM's `num_requests_waiting` from DCGM or vLLM's built-in metrics endpoint. You've now built the local equivalent of that pipeline.

---

### Stage 4: GPU concepts — what you'd do with real hardware

**This stage is conceptual-heavy with optional cloud validation.**

**Topic 1: The device plugin model**

Research and be able to explain:
- How does the NVIDIA device plugin run? (DaemonSet on every GPU node)
- What does it advertise to the API server?
- How does a pod request a GPU? What happens if no GPU node exists?
- What is the `nvidia.com/gpu` extended resource and why is it "opaque"?

**Lab task (no GPU needed):** Fake a GPU node by manually labeling a k3d node with `nvidia.com/gpu: 2` using a fake extended resource. Deploy a pod requesting `nvidia.com/gpu: 1`. What happens? Does it schedule? Why?

Research: extended resources in Kubernetes, who can advertise them, why the scheduler treats them as opaque integers.

**Topic 2: GPU sharing — the real problem**

The device plugin model: 1 pod = 1 whole GPU. This is catastrophically wasteful for small inference workloads.

Three solutions exist. For each one, answer:
- How does it work mechanically?
- What does it require from the GPU hardware?
- What does isolation look like (memory? fault)?
- When would you choose it?

The three: **time-slicing**, **MIG**, **MPS**. Research each. The answers are in NVIDIA's docs and the scaleops.com article is a good comparison reference.

**Topic 3: DRA — the future model**

DRA changes the API. Instead of `resources.limits.nvidia.com/gpu: 1` you write a `ResourceClaim`. Instead of advertising opaque integers, the driver advertises `ResourceSlice` objects with rich attributes (VRAM size, GPU model, MIG profile, NVLink topology).

Research and be able to explain:
- What are the four DRA API objects and what does each one do?
- How is a ResourceClaim different from a PVC? (Same pattern, different layer)
- What is a DeviceClass and who creates it?
- How does the scheduler use ResourceSlice information to make placement decisions?
- What can DRA express that the device plugin cannot?

**If you have cloud access (optional):** Spin up one g4dn.xlarge spot instance in EKS for a few hours. Install GPU Operator. Run `kubectl get resourceslice` with DRA enabled. Actually see what the driver advertises. This 2-hour exercise is worth more than 10 hours of reading.

---

### Stage 5: Karpenter — GPU node provisioning

**Goal:** Understand Karpenter's provisioning model for GPU workloads.

**Why this matters:** KEDA scales pods. Those pods are Pending if no GPU node exists. Karpenter watches Pending pods, reads their resource requests, and provisions the right EC2 instance. The chain only works if Karpenter picks an instance type that actually has GPUs and has the NVIDIA drivers pre-baked in the AMI.

**Cannot run fully locally.** Options:
- Use `kwok` (Kubernetes Without Kubelet) to simulate Karpenter node behavior — nodes appear in the API but don't run real workloads
- Deploy on EKS with a basic cluster (the control plane free tier covers this, you pay for nodes)
- Study the manifests deeply and validate conceptually

**What to design and write (even if you can't fully run it):**

1. **GPU-specific NodePool:** Design a NodePool that:
   - Only selects GPU instance families (g5, g6, p4d — know what GPUs these have)
   - Applies a taint `nvidia.com/gpu=present:NoSchedule` (so only GPU-tolerating pods land here)
   - Has `consolidationPolicy: WhenEmpty` with a 5-minute window (so idle GPU nodes terminate quickly)
   - Has `limits: nvidia.com/gpu: 20` (budget ceiling)

2. **EC2NodeClass:** Design one that:
   - Uses an AMI with NVIDIA drivers pre-baked (EKS optimized GPU AMI) — understand why this matters (driver install at node boot = 5-10 min delay; pre-baked AMI = node ready in 2-3 min)
   - References appropriate subnets and security groups

3. **The provisioning flow:** Trace through exactly what happens from `kubectl apply -f inference-deployment.yaml` (0 GPU nodes exist) to the pod Running state. Every step: KEDA triggers scale-up → pod created Pending → Karpenter sees Pending pod → Karpenter calls EC2 API → instance launches → node joins cluster → GPU Operator installs device plugin → nvidia.com/gpu advertised → scheduler sees available GPU → pod scheduled → pod starts.

**Time each step mentally.** A real GPU cold-start (no warm nodes) takes 8-15 minutes for large models. Know why.

**The cost optimization insight to articulate:** Without Karpenter, you keep GPU nodes running 24/7 (expensive). With Karpenter + KEDA: zero GPU nodes at 3am, auto-provision when KEDA triggers pod scale-up, terminate when pods scale to zero. The trade-off: first-request cold start latency. This trade-off is the core interview answer for "how did you reduce compute costs 30-40%."

**Fractional GPU and Karpenter:** Karpenter itself doesn't do fractional GPU scheduling — that's the GPU Operator/DRA layer's job. What you do: configure your NodePool to request GPU nodes, let GPU Operator time-slice them, and configure multiple pods per GPU via time-slicing replicas. Karpenter provisions the node; GPU sharing happens above it.

---

### Stage 6: DRA hands-on with fake driver

**Goal:** Interact with the actual DRA API objects, even without real GPU hardware.

**Setup:** kind cluster with k8s 1.34+ (DRA enabled by default), fake DRA driver from kubernetes-sigs

Research: `kubernetes-sigs/dra-example-driver` — a reference implementation of a DRA driver that simulates fake GPU devices. This lets you work with ResourceSlice, ResourceClaim, DeviceClass without real hardware.

**Tasks:**
1. Deploy the fake DRA driver
2. Inspect what ResourceSlice objects it creates — understand the schema: devices list, attributes (model, memory, uuid), capacity
3. Create a DeviceClass that selects devices with a specific attribute
4. Write a Pod manifest that uses a ResourceClaim (not `nvidia.com/gpu: 1`) to request a device from that DeviceClass
5. Watch the scheduler allocate the device — inspect ResourceClaim status to see which specific device was allocated
6. Deploy two pods requesting devices. If only one fake GPU exists, what happens to the second pod? What does the ResourceClaim status show?

**Expected failures:**
- ResourceClaim references wrong DeviceClass name — no allocation, pod stays Pending, no obvious error (learn: `kubectl describe resourceclaim` to see allocation status)
- DeviceClass selector doesn't match any available devices — same symptom, different root cause
- Pod spec references ResourceClaim that's already allocated to another pod (claims are not shared by default) — understand: ResourceClaimTemplate vs ResourceClaim

**Key insight to articulate:** With device plugins, a pending pod just says "waiting for nvidia.com/gpu." With DRA, you can `kubectl describe resourceclaim` and see exactly which physical device was allocated, what its attributes are, and why a particular scheduling decision was made. This is the observability improvement DRA gives you.

---

## Part 4: How the tools connect — the full AI/ML stack picture

After completing the lab, you should be able to draw and explain this without notes:

```
Traffic spike arrives at inference service
         ↓
vLLM's num_requests_waiting metric rises
         ↓
KEDA ScaledObject reads metric via Prometheus scaler
         ↓
KEDA triggers HPA to scale inference Deployment
         ↓
New pods created in Pending state (no GPU node available)
         ↓
Karpenter sees Pending pods, reads nvidia.com/gpu request
         ↓
Karpenter calls EC2 API, launches g5.xlarge spot instance
         ↓
Node joins cluster, GPU Operator DaemonSet runs on new node
         ↓
DRA driver (or device plugin) advertises GPU via ResourceSlice
         ↓
Scheduler sees available GPU, places inference pod
         ↓
Pod starts, loads model weights into GPU VRAM (~2-5 min for 7B)
         ↓
Pod enters service, starts handling requests
         ↓
Traffic drops, vLLM queue empties
         ↓
KEDA scales pods to 0
         ↓
Karpenter sees empty GPU node (no pods scheduled)
         ↓
After consolidateAfter window, Karpenter terminates the node
         ↓
GPU cost: $0 until next traffic spike
```

Being able to explain every arrow in this diagram — what triggers it, what can go wrong, what the latency is — is the interview answer for both the KEDA bullet and the Karpenter bullet on your CV.

---

## Part 5: The failure modes to know cold

These are the things that actually go wrong in production. Interviewers who've run AI on k8s will probe these.

**Cold start latency:** First request after scale-from-zero takes 8-15 minutes (Karpenter + driver + model load). Solutions: keep at least 1 warm replica, use pre-baked AMIs, cache model weights on fast local NVMe.

**GPU memory fragmentation:** Multiple small models loaded into VRAM can fragment memory so that a larger model won't fit, even if total free VRAM looks sufficient. Not a k8s problem, but a scheduling-awareness problem. DRA's attribute selectors help by letting you request a minimum VRAM size.

**CUDA version mismatch:** Container image built with CUDA 12.4, host has driver 520 which only supports up to CUDA 12.3. Pod starts, crashes immediately, unclear error. Always pin CUDA version in your images and validate against your AMI's driver version.

**Time-slicing oversubscription:** You set 10 replicas per GPU via time-slicing. 10 pods schedule. Each thinks it has a "whole" GPU from a memory perspective — there's no memory isolation. All 10 try to load a 10GB model. GPU has 16GB VRAM. 10th pod crashes with OOM. Time-slicing doesn't isolate memory, only compute time.

**Karpenter and GPU spot interruptions:** Spot instances can be reclaimed with 2 minutes warning. For inference, this is manageable (KEDA scales replacement immediately). For training jobs, a spot interruption kills hours of work unless you've checkpointed. Understand: checkpointing strategy, Spot with on-demand fallback in NodePool.

**Gang scheduling failure:** Distributed training job needs 8 GPU pods. 6 schedule immediately, 2 stay Pending. The 6 running pods hold GPUs but can't start training (they need all 8). You're paying for 6 GPUs doing nothing. Solution: Kueue + KAI Scheduler gang scheduling. Know the problem even if you didn't implement the solution.

---

## Part 6: What to document for CV credibility

After the lab, your Docusaurus post should cover:

**For KEDA:**
- The HPA failure mode you demonstrated (Stage 1 data — what did CPU look like while requests queued?)
- Your measured cold-start time from minReplica: 0 (Stage 2 — actual seconds)
- The metric you chose to scale on and why (queue depth vs request rate vs GPU utilization)

**For Karpenter/GPU:**
- The provisioning chain diagram you can draw from memory
- The cost calculation: what does a g5.xlarge cost per hour? How many hours per day would it sit idle without scale-to-zero? What's the monthly saving?
- The trade-off you made (cold-start latency vs cost) and how you'd tune it

**For DRA:**
- What DRA replaces and why (device plugin limitations)
- The difference between time-slicing, MIG, MPS — when you'd choose each
- What `kubectl describe resourceclaim` shows that the old model couldn't

---

## What this lab proves you can say in an interview

"I built a local KEDA lab that demonstrated why HPA fails for inference workloads — CPU utilization was under 5% while request queue depth was climbing. I configured KEDA with a Prometheus scaler targeting request queue depth, achieved scale-from-zero, and measured the cold-start latency.

For the GPU/Karpenter piece, I don't have a production GPU cluster, but I can walk you through the full provisioning chain from KEDA trigger to GPU node to pod scheduled — I built the manifests and understand every handoff point. I also ran the DRA fake driver on kind to work with ResourceClaim and ResourceSlice directly, which is the direction NVIDIA and the k8s community are standardizing on since DRA went GA in 1.34.

The cost argument for KEDA + Karpenter + scale-to-zero: a g5.xlarge at $1.01/hr sitting idle 16 hours a day is $500/month per node. With this stack, you pay only when workloads are running."

That's honest. It shows understanding of the full stack. It's defensible under technical probing.
