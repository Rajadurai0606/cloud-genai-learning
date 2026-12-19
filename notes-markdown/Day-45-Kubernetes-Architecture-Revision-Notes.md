# Day 45 — Kubernetes Architecture: Revision Notes

**Control Plane, Reconciliation and Scheduling**  
Revision date: 19 December 2026  
Project: Fictional FastAPI Employee API (`cloud-genai-learning`)

## Purpose of this supplement

I completed Day 45 earlier and then revisited the concepts using active recall. Instead of reading the original notes again, I answered questions in my own words, identified doubts, and clarified them with my mentor. These notes record **only the topics revisited in the revision session**, including my answers, mistakes, corrections and additional explanations. They supplement `Day45_Kubernetes_Control_Plane.md`; they do not replace it. I have kept the original learning topic IDs as parent references so that I can find the corresponding original sections. The more extensive clarifications on rollout, readiness, availability and reconciliation are grouped under T003.2.

All scenarios, timestamps, examples of command output, and YAML using `employee-api:v1` or `v2` in these notes are conceptual. They are not newly executed labs, confirmed current image tags or actual cluster observations. No cloud resources were created during this revision. There were no original screenshots in this revision session.

## Quick navigation

| Original topic | Revision content |
|---|---|
| T001 / T002 | Why GKE exists; control plane outage and regional availability |
| T003 / T003.1 | Complete `kubectl apply` flow; API gateway; etcd; dry runs |
| T003.2 | Deployment vs ReplicaSet; ReplicaSet vs kubelet; reconciliation and status reporting |
| T003.2 | RollingUpdate, maxSurge, maxUnavailable, terminating Pods, old/new ReplicaSets |
| T003.2 | Running vs Ready vs Available, minReadySeconds, Service traffic, deletion selection |
| T003.3 | Scheduling using requests; limits; overcommitment |

---

## T001 / T002 — Why GKE exists and control plane failure

### Round 1, Q1: Why do I need GKE when Kubernetes already manages Pods?

My answer: I can install Kubernetes on company-owned servers and have my infrastructure team maintain the servers and the control plane. With GKE, Google manages Kubernetes. If a control plane server goes down, my infrastructure team does not need to repair Google's control plane. I thought there might already be an equivalent control plane available in a different region.

**Clarification:** My understanding of self-managed Kubernetes versus GKE was correct. The correction is **region versus zone**. In a regional GKE cluster, multiple control plane replicas are distributed across zones **within one region**, not across different regions. This increases availability of cluster management. It does not guarantee that the application itself is highly available; workload replicas, placement, dependencies and operational design remain important. A zonal cluster differs in its control plane topology.

```mermaid
flowchart TD
    G["Google Cloud"] --> R["One region"]
    R --> Z1["Zone A: control plane replica"]
    R --> Z2["Zone B: control plane replica"]
    R --> Z3["Zone C: control plane replica"]
```

This is an illustrative regional topology. GKE is not necessary for Kubernetes to perform its normal workload orchestration. Its value is reducing cluster operations responsibility, including control plane operation and recovery. GKE Standard and Autopilot will be explored in Day 47, not here.

### Round 2, Q6: What if the entire control plane becomes unavailable?

**Scenario:** One control plane, three healthy workers, three existing Employee API Pods. Assume a complete outage of the control plane and that necessary local resources, runtime and application dependencies remain available.

| Subquestion | My answer | Correct understanding |
|---|---|---|
| A. Can existing containers continue running? | Yes, worker nodes are healthy. | Yes, they can continue running without new control plane decisions. This is not a guarantee of overall application availability. |
| B. Can kubelet restart a crashed container? | Yes, each node has its own kubelet, which requests the runtime to restart it. | Yes, for already known assigned Pods, subject to restart policy and necessary local resources. |
| C. If an entire worker node fails, can a replacement Pod be scheduled elsewhere? | No with the control plane down; yes if it is functioning. | During this outage: no. After recovery, controllers can detect/reconcile node failure and the scheduler can assign replacements to suitable healthy nodes, subject to timing, capacity and policies. |
| D. Can `kubectl scale` succeed? | No, control plane is down. | Correct; the API write cannot be accepted when the API server is unavailable. |

```mermaid
flowchart TD
    A["Control plane completely unavailable"] --> B["Healthy workers and existing Pods"]
    B --> C["Existing containers can continue"]
    B --> D["kubelet + runtime: local container restart if needed"]
    A --> E["No new controller/API/scheduler decisions"]
    E --> F["No normal replacement Pod creation or assignment"]
    E --> G["kubectl scale cannot submit change"]
```

**Memory aid:** Worker nodes execute assigned workloads. A healthy control plane is needed for normal cluster-wide reconciliation and new scheduling. GKE changes who operates the control plane; the underlying Kubernetes responsibilities still apply.

---

## T003 / T003.1 — End-to-end Kubernetes architecture and dry runs

### Round 1, Q2: What happens when I execute `kubectl apply`?

```powershell
kubectl apply -f deployment.yaml
```

My recalled flow was: `kubectl` reaches the kube-apiserver, the Deployment controller observes a Deployment and requests a ReplicaSet, the ReplicaSet controller observes the ReplicaSet and requests Pod objects, the scheduler finds nodes based on resource requests and other scheduling constraints, and the kubelet on each assigned node requests the runtime to create the Pod environment and containers. I also remembered that the API server is the central gateway, etcd stores cluster objects, and controllers use caches and queues rather than constantly querying the database.

**What I missed:** Before the controllers act, the API server must process and accept the Deployment request. This includes identity/authentication, permission/authorization, appropriate admission and object validation. If accepted, the Deployment object is persisted. Storing the Deployment is not the same as running the application.

```mermaid
flowchart TD
    U["kubectl apply -f deployment.yaml"] --> A["kube-apiserver"]
    A --> B["Authentication: who am I?"]
    B --> C["Authorization: am I allowed?"]
    C --> D["Admission and object validation"]
    D --> E["Persist accepted Deployment in etcd"]
    E --> F["Deployment controller observes Deployment"]
    F --> G["Create/update ReplicaSet object via API server"]
    G --> H["ReplicaSet controller observes ReplicaSet"]
    H --> I["Create Pod objects via API server"]
    I --> J["Scheduler observes unassigned Pods"]
    J --> K["Select node and record assignment via API server"]
    K --> L["kubelet observes assigned Pod"]
    L --> M["Runtime and networking prepare execution environment"]
    M --> N["Application container starts"]
```

This diagram shows the logical order of operations, not direct component-to-component messages. API resources are created or updated through the kube-apiserver and persisted in etcd when accepted. Controllers generally observe API objects via watches and maintain local caches/work queues. They do not directly query etcd to detect every change. The runtime starts containers; it is not Kubernetes object storage.

```mermaid
flowchart LR
    U["kubectl"] --> A["kube-apiserver"]
    A <--> E["etcd"]
    D["Deployment controller"] <--> A
    R["ReplicaSet controller"] <--> A
    S["kube-scheduler"] <--> A
    K["kubelet on assigned node"] <--> A
    K --> C["Container runtime"]
    C --> P["Application containers in Pod"]
```

### Round 2, Q9: Three apply commands

My answers were correct: client-side dry run does not submit a resource write, server-side dry run submits it for server processing without saving the object, normal apply persists the accepted resource. I also remembered that client-side dry run may still communicate with the API server for other information.

```powershell
kubectl apply -f deployment.yaml --dry-run=client
kubectl apply -f deployment.yaml --dry-run=server
kubectl apply -f deployment.yaml
```

| Operation | Client dry run | Server dry run | Normal apply |
|---|---|---|---|
| Parse/prepare object | Yes | Yes | Yes |
| May contact API for discovery/schema/existing object | Yes | Yes | Yes |
| Submit create/update write | No | Yes, marked dry-run | Yes |
| Authentication/authorization for that write | Not submitted | Yes | Yes |
| Server admission and validation of that write | No | Yes | Yes |
| Processed server object returned | No | Yes, or error | Yes, or error |
| Persist accepted change in etcd | No | No | Yes |
| Trigger reconciliation for that persisted change | No | No | Yes |

Client-side dry run is not necessarily offline; read/discovery requests may still be authenticated and authorized. Server-side dry run may return defaults or mutations, so it is not necessarily an identical copy of the YAML. It does not prove the image can be pulled or the containers will become Ready. A webhook that cannot safely support dry-run can cause the request to fail. Normal apply also depends on successful API processing. This distinction is useful for our Helm and CI/CD validation workflow.

```mermaid
flowchart TD
    A["Deployment YAML"] --> B["Client dry run: prepare object"]
    A --> C["Server dry run: submit dry-run write"]
    A --> D["Normal apply: submit real write"]
    B --> B1["No resource write submitted"]
    C --> C1["API checks and processed response"]
    C1 --> C2["No persistence"]
    D --> D1["API checks"]
    D1 --> D2["Persist if accepted"]
    D2 --> D3["Controllers reconcile"]
```

---

## T003.2 — Controllers, observations and layered reconciliation

### Round 1, Q3: Why do I need both the Deployment and ReplicaSet controllers?

My answer: the Deployment controller watches the Deployment object and creates a ReplicaSet object; the ReplicaSet controller watches the ReplicaSet and creates Pod objects. This was correct but incomplete: the Deployment controller also manages changes to the desired counts of existing ReplicaSets and coordinates version rollouts. The ReplicaSet controller creates **or deletes** Pods to match each ReplicaSet's count.

| Component | Observes | Corrective actions |
|---|---|---|
| Deployment controller | Deployment, associated ReplicaSets and rollout state | Creates/reuses ReplicaSets, changes their desired counts, coordinates rollout and reports Deployment status |
| ReplicaSet controller | ReplicaSet object and associated Pods | Creates missing Pod objects, deletes excess Pods, reports ReplicaSet status |
| Scheduler | Unassigned Pod objects and candidate nodes | Records a suitable node assignment |
| kubelet | Pods assigned to its own node | Prepares execution environment, coordinates container lifecycle, performs probes, reports Pod status |
| Container runtime | Requests from kubelet | Pulls images and performs container creation/start/stop operations |

### Round 1, Q4: ReplicaSet controller's observation vs kubelet's observation

I remembered that the ReplicaSet controller compares the desired and actual active Pod count, while kubelet ensures the containers for assigned Pods run as specified. I should not say the ReplicaSet controller ignores health entirely: its **Pod-count reconciliation** does not create an extra Pod just because an active Pod is unhealthy, but it also observes and reports readiness/availability counts.

**Scenario A — Container in Pod 2 crashes (three replicas).**

```text
ReplicaSet controller's observation:
  Desired active Pods = 3
  Observed active Pods = 3
  Action: No extra Pod needed solely because a container failed.

kubelet's observation on the affected worker:
  Assigned Pod exists.
  Expected container state = Running
  Observed container state = Terminated
  Action: Request a container restart via the runtime, according to restart policy.
```

The Pod can retain its name while the restart count increases. kubelet also executes configured startup, liveness and readiness probes. Not all probe failures restart a container: readiness failure normally changes traffic eligibility; startup/liveness failures can trigger restarts under their applicable behavior.

**Scenario B — an entire Pod is manually deleted.**

```powershell
kubectl delete pod <pod-name> -n learning
```

```text
ReplicaSet controller's observation:
  Desired active Pods = 3
  Observed active Pods = 2
  Action: Request a replacement Pod object through the API server.

kubelet's observation on the affected worker:
  Pod deletion/termination requested.
  Action: Coordinate container shutdown and cleanup via the runtime.

kubelet on the replacement Pod's assigned worker:
  Newly assigned Pod observed.
  Action: Prepare and start its containers.
```

The scheduler assigns the replacement Pod, possibly to a different worker. The kubelet does not independently create replacement Deployment-managed Pod API objects.

```mermaid
flowchart TD
    A["Application failure or deletion"] --> B{"Existing active Pod remains?"}
    B -->|"Yes: container crash"| C["RS controller: desired 3, actual 3"]
    C --> D["No additional Pod needed"]
    B -->|"No: entire Pod deleted"| E["RS controller: desired 3, actual 2"]
    E --> F["Request replacement Pod object"]
    F --> G["Scheduler assigns node"]
    G --> H["Assigned kubelet + runtime start containers"]
    B -->|"Yes: container crash"| I["kubelet observes termination"]
    I --> J["Runtime restarts container if policy permits"]
```

### What does reconciliation mean? (final clarification Q E)

I asked whether "reconciles the Deployment's desired state" simply means the controller observes the Deployment object. I now understand that observing is only one part. Reconciliation means identifying desired and observed state, comparing them, and taking suitable action where needed, then observing again. The operation is repeated asynchronously as the cluster changes.

Example: Deployment requests three replicas of v2, but all three existing Pods are v1. A controller that only notices this discrepancy does not reconcile it. The Deployment controller creates or updates ReplicaSets following the rollout strategy. The ReplicaSet controller then reconciles the resulting Pod counts.

```mermaid
flowchart TD
    A["Observe object and related resources"] --> B["Identify desired state from spec"]
    B --> C["Identify observed state"]
    C --> D{"Does current state match desired state?"}
    D -->|"No"| E["Request corrective changes through API server"]
    E --> A
    D -->|"Yes"| F["No corrective change required"]
    F --> A
```

Conceptual C# analogy (not Kubernetes source code):

```csharp
void ReconcileDeployment(Deployment deployment)
{
    var replicaSets = GetAssociatedReplicaSets(deployment);
    var desiredState = deployment.Spec;
    var currentState = GetCurrentState(replicaSets);
    if (!MatchesDesiredState(desiredState, currentState))
    {
        ApplyRequiredReplicaSetChanges(desiredState, currentState);
    }
}
```

My final answer: observation alone is not reconciliation. The controller attempts to bring the observed state towards the desired state. It may not succeed immediately if requirements cannot be met.

---

## T003.2 — RollingUpdate: exact coordination, surge and availability

This was the part I needed to revisit in detail. I remembered the formulas but initially confused a Running Pod with an Available Pod, and wanted to understand how the Deployment controller actually changes the individual ReplicaSet objects.

### Round 2, Q7: My original answers and doubts

```yaml
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
```

- A. Maximum non-terminating Pods? I calculated 3 + 1 = 4, but asked what non-terminating means and why the parameter is called `maxSurge`.
- B. Minimum available Pods? I calculated 3 - 0 = 3, but originally spoke of Pods being "Running". The correct term here is **Available**.
- C. Why does the old ReplicaSet not recreate its deleted Pod? I remembered that the Deployment controller reduces the old replica count, but asked how the old and new ReplicaSets work together.

### Why maxSurge is called surge, and what non-terminating means

A surge is a temporary increase. During a rollout, the Deployment controller can temporarily raise the combined desired counts of its ReplicaSets above the Deployment's own desired count by the configured allowance. With `replicas: 3` and `maxSurge: 1`, the normal rollout target permits four non-terminating Pods. `spec.replicas` on the **Deployment stays 3**, unless a separate scaling action changes it. The surge is not a permanent increase in desired application replicas.

`maxUnavailable: 0` means the rolling update should not deliberately reduce availability below three available Pods. It is not an absolute guarantee against external failures.

| Desired replicas | maxSurge | maxUnavailable | Maximum normal rollout count | Minimum availability target |
|---:|---:|---:|---:|---:|
| 3 | 1 | 0 | 4 | 3 |
| 5 | 2 | 1 | 7 | 4 |

My later question about five replicas and two surge Pods: I correctly calculated 7 and 4, but initially thought the rollout must maintain exactly five Pods at every moment. It does not. Five is the final desired count; seven is a permitted maximum during a normal rollout, not a required count. With `maxUnavailable: 1`, the availability target is four. After a successful rollout converges, all five should be available. The examples use absolute integers, not percentages.

**Non-terminating** means the Pod is not in the deletion/termination process. It may be Running, starting, restarting, or Pending; non-terminating does not imply healthy or ready. A Pod shown as `Terminating` may still exist and use resources while shutting down. This can temporarily increase the number of Pod objects observed beyond replicas + surge.

Illustrative snapshot, with three desired replicas and one surge:

```text
Pod A1 (v1) — Terminating
Pod A2 (v1) — Running
Pod A3 (v1) — Running
Pod B1 (v2) — Running
Pod B2 (v2) — Starting

Non-terminating Pods = 4
Terminating Pods     = 1
Total visible objects = 5
```

The normal surge bound is about rollout reconciliation of active/non-terminating replicas; abrupt external changes, asynchronous reconciliation and delayed termination can affect observed counts. Graceful shutdown details belong to Day 46.

### How the old and new ReplicaSets actually work

A Deployment, a ReplicaSet and a Pod are **separate API resources**, not internal variables inside a controller. Each has a distinct desired `spec` and recorded `status`. The Deployment controller watches the Deployment and associated ReplicaSets, and updates each ReplicaSet's `spec.replicas` through the kube-apiserver, according to the rollout strategy. The ReplicaSet controller observes each modified ReplicaSet and independently creates/deletes Pods. Both communicate through API objects, not direct calls to each other. Ownership references and selectors associate the resources.

Illustrative complete Deployment definition (not applied; verify real image tag/registry before using):

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: employee-api
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: employee-api
  template:
    metadata:
      labels:
        app: employee-api
    spec:
      containers:
        - name: employee-api
          image: employee-api:v1
          ports:
            - containerPort: 8000
```

I considered changing the image to `employee-api:v2` and issuing an apply. These are read-only inspection commands plus the conceptual apply command, not results from a new experiment:

```powershell
kubectl get deployments -n learning
kubectl get replicasets -n learning
kubectl get pods -n learning
# Conceptual change following verification of the manifest and context:
# kubectl apply -f deployment.yaml -n learning
```

The old RS (A) has the v1 Pod template. A new RS (B) has the v2 Pod template, assuming no reusable matching RS already exists. For clarity, here are abbreviated object fragments; these are not standalone deployable manifests.

```yaml
# ReplicaSet A: old version
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: employee-api-abc123
spec:
  replicas: 3
  template:
    spec:
      containers:
        - name: employee-api
          image: employee-api:v1
```

```yaml
# ReplicaSet B: new version
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: employee-api-def456
spec:
  replicas: 1
  template:
    spec:
      containers:
        - name: employee-api
          image: employee-api:v2
```

### Step-by-step example

| Step | Deployment spec.replicas | Old RS desired | New RS desired | Combined RS desired | Reason/action |
|---|---:|---:|---:|---:|---|
| 1 | 3 | 3 | 0 | 3 | Three v1 Pods available |
| 2 | 3 | 3 | 1 | 4 | New RS receives desired count 1, RS controller creates B1 |
| 3 | 3 | 2 | 1 | 3 | Only after B1 becomes Available, reduce old RS count; old RS controller reconciliation deletes one old Pod |
| 4 | 3 | 2 | 2 | 4 | New RS count increased; RS controller creates B2 |
| 5 | 3 | 1 | 2 | 3 | B2 Available; reduce old RS count, delete another old Pod |
| 6 | 3 | 1 | 3 | 4 | New RS count increased, create B3 |
| 7 | 3 | 0 | 3 | 3 | B3 Available; old RS scaled down to zero |

This is a simplified successful timeline; status updates, Pod creation and termination are asynchronous. The old ReplicaSet may be retained at zero replicas for rollback history, depending on revision history settings.

When one new Pod becomes Available, the Deployment controller sends the old RS update via the API server:

```yaml
# Old RS A: before -> after
# Before: spec.replicas: 3
spec:
  replicas: 2
```

The API server persists the updated object in etcd. The ReplicaSet controller subsequently observes **desired = 2, actual = 3** and requests deletion of one Pod. After deletion, **desired = 2, actual = 2**, so it does not create a replacement. The old RS simply follows its own new desired count rather than the overall Deployment replica count.

The Deployment controller then increases the new RS `spec.replicas` from 1 to 2. The ReplicaSet controller sees **desired = 2, actual = 1** and requests another v2 Pod. Scheduler and assigned kubelet/runtime take over for the new Pod's execution.

```mermaid
flowchart TD
    A["Deployment: replicas 3, image v2"] --> B["Deployment controller observes rollout"]
    B --> C["API: old RS desired 3, new RS desired 1"]
    C --> D["ReplicaSet controller creates B1"]
    D --> E{"B1 Available?"}
    E -->|"No"| F["Retain all three Available v1 Pods"]
    F --> E
    E -->|"Yes"| G["Deployment controller sets old RS desired 2 via API"]
    G --> H["RS controller: old desired 2, actual 3"]
    H --> I["Delete one old Pod via API"]
    I --> J["Old desired 2, actual 2: no replacement"]
    J --> K["Deployment controller sets new RS desired 2"]
    K --> L["RS controller creates next v2 Pod"]
    L --> M["Continue availability-based reconciliation"]
    M --> N["Old RS 0, new RS 3 Available"]
```

There is one logical ReplicaSet controller that independently reconciles the relevant objects A and B. It is not necessary to create a separate controller process for each ReplicaSet. The ReplicaSet object itself does not take action.

```mermaid
flowchart TD
    D["Deployment controller"] <-->|"Observes and updates RS desired counts"| API["kube-apiserver"]
    API <--> ET["etcd"]
    API <--> A["RS A: spec.replicas 2; status.replicas 3"]
    API <--> B["RS B: spec.replicas 2; status.replicas 1"]
    R["ReplicaSet controller"] <-->|"Watches objects; creates/deletes Pods; updates status"| API
    R -.-> X["Logical action: delete one A Pod"]
    R -.-> Y["Logical action: create one B Pod"]
```

### Round 3, Q C and Q D: direct confirmation

- Who changes RS A desired count from 3 to 2? I answered: Deployment controller. I asked whether it actually changes a separate ReplicaSet object and the ReplicaSet controller reconciles both A and B. **Yes.** That is precisely the architecture.
- Who requests deletion when desired 2 and actual 3? I answered: ReplicaSet controller. Correct.
- Does the Deployment's `spec.replicas` change from 3 to 4 due to maxSurge? I answered: No, it stays 3. Correct. The extra Pod is temporary; the two ReplicaSets' desired counts can sum to four.
- Is the updated ReplicaSet object persisted in etcd? Yes, through the API server if the update succeeds.

---
## T003.2 — Running vs Ready vs Available (my main new clarification)

### Round 3, Q B: New v2 Pod is Running but readiness fails

I originally answered **Yes**, the old RS could be reduced from 3 to 2, because the new RS already had desired = 1, actual = 1 and its Pod was Running.

That reasoning is correct only for the ReplicaSet controller's Pod-count comparison. The Deployment controller also considers availability for the rollout. A new Running Pod is not automatically Ready or Available.

| Term | What I understand now |
|---|---|
| Running (Pod phase) | Pod has been assigned to a node, containers have been created, and at least one is running or in startup/restart. It does not mean the application can serve traffic. |
| Ready (Pod condition) | The Pod satisfies readiness conditions now. A failed readiness probe can leave a Pod Running but Not Ready. |
| Available (workload status calculation) | A non-terminating Ready Pod has satisfied the continuous readiness period required by `minReadySeconds` (without container crashes). This is not a separate Pod phase or an additional probe. |

The `READY` column of `kubectl get pods` typically shows how many containers are ready out of the total (for example `0/1` or `1/1` for Employee API; `0/2`, `1/2`, `2/2` for a two-container Pod). It is not itself identical to the Pod Ready condition in all cases; additional readiness gates may apply. `STATUS` is the CLI's displayed summary, which can include values such as `Terminating` beyond Pod phases.

Example: Uvicorn is running, but the Employee API readiness endpoint returns HTTP 503 because the database connection is not established. **Illustrative output:**

```text
NAME               READY   STATUS    RESTARTS
employee-api-a1    1/1     Running   0
employee-api-a2    1/1     Running   0
employee-api-a3    1/1     Running   0
employee-api-b1    0/1     Running   0
```

| Observation | RS A (v1) | RS B (v2) |
|---|---:|---:|
| Desired Pods | 3 | 1 |
| Actual active Pods | 3 | 1 |
| Ready Pods | 3 | 0 |
| Available Pods | 3 | 0 |

**ReplicaSet controller:** Neither RS requires a Pod-count correction. It also reports status counts. It does not create a fifth Pod just because B1 is Not Ready.

**Deployment controller:** With `replicas: 3`, `maxSurge: 1`, `maxUnavailable: 0`, four active Pods already occupy the normal surge allowance, but only three are Available. Deleting an old Available Pod would reduce the available count to two, below the target of three. Therefore, in this scenario it does **not** reduce old RS A to two and cannot increase B to two yet. It waits for B1 to become Available. If B1 never becomes available, the rollout cannot complete normally (it may be reported as stalled). This is an important practical example of why passing Pod-count reconciliation is not enough for a successful rollout.

```mermaid
flowchart TD
    A["v1: 3 Available; v2: 1 Running, Not Ready"] --> B["RS controller: both counts correct"]
    A --> C["Deployment controller: total Available 3"]
    C --> D{"Would removing an old Available Pod keep 3 Available?"}
    D -->|"No"| E["Keep old RS at 3; wait for v2 availability"]
    E --> F["v2 Pod becomes Available"]
    F --> G["Total Available 4"]
    G --> H["Reduce old RS desired count to 2"]
    H --> I["RS controller requests deletion of excess old Pod"]
```

### My follow-up: why do we need Available when Ready already exists?

I understood that the Pod must remain Ready for a configured number of seconds, but asked why that is useful and whether availability is a higher-level check.

Imagine a new Employee API starts successfully. Its readiness probe succeeds, but a few seconds later the database connection fails and the Pod becomes Not Ready. Without a separate readiness-stability interval, the rollout could remove an older Pod immediately after the new Pod first becomes Ready. Requiring sustained readiness helps avoid advancing the rollout too quickly for an unstable new application. It is not a guarantee of future health or an additional endpoint/probe.

The default `minReadySeconds` is **0**, so a Ready Pod normally qualifies as Available without a further intentional waiting time (observed status can lag). To require a stability window, we might configure the following Deployment fragment:

```yaml
spec:
  replicas: 3
  minReadySeconds: 30
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
```

This is illustrative, not a change to the personal repository. The Deployment controller ensures the appropriate `minReadySeconds` is reflected in the ReplicaSet it manages.

#### Timeline 1 — stable readiness

| Time | Condition | Running | Ready | Available |
|---|---|---|---|---|
| 10:00:00 | Container commencing startup | Yes (assume phase Running) | No | No |
| 10:00:05 | Readiness succeeds | Yes | Yes | No |
| 10:00:15 | Ready for 10 seconds | Yes | Yes | No |
| 10:00:25 | Ready for 20 seconds | Yes | Yes | No |
| 10:00:35 | Ready for 30 seconds | Yes | Yes | Yes, once observed |

#### Timeline 2 — readiness fails and then recovers

| Time | Condition | Ready | Available |
|---|---|---|---|
| 10:00:05 | Readiness succeeds | Yes | No |
| 10:00:15 | Ready for 10 seconds | Yes | No |
| 10:00:20 | Readiness fails | No | No |
| 10:00:25 | Ready again | Yes | No |
| 10:00:40 | Ready continuously for 15 seconds after recovery | Yes | No |
| 10:00:55 | Ready continuously for 30 seconds after recovery | Yes | Yes, once observed |

The timer restarts after readiness is lost and regained. Kubernetes does not add previous periods of readiness together. Availability is calculated from relevant Pod conditions and time, then reflected asynchronously in workload status.

```mermaid
flowchart TD
    A["Pod Running"] --> B{"Readiness satisfied?"}
    B -->|"No"| C["Not Ready; not Available"]
    C --> B
    B -->|"Yes"| D["Ready; eligible for normal Service routing"]
    D --> E{"Continuously Ready for minReadySeconds?"}
    E -->|"Not yet"| F["Ready but not Available"]
    F --> E
    E -->|"Yes"| G["Count as Available for rollout"]
    F -->|"Readiness lost"| C
    G -->|"Readiness lost"| C
```

Final clarification question A: with `minReadySeconds: 30`, a Pod became Ready at 10:00:00, failed readiness at 10:00:20, and recovered at 10:00:25. My answer was 10:00:25 + 30 seconds = **10:00:55**. Correct; the earliest eligibility is 10:00:55, with status reporting following reconciliation.

### My follow-up: what if Ready = 1 and Available = 0?

This can happen when `minReadySeconds` is nonzero. The new Pod may already be serving fine **right now**, but has not yet met the required stability window.

| State | Old RS A | New RS B | Combined |
|---|---:|---:|---:|
| Desired | 3 | 1 | 4 |
| Actual active | 3 | 1 | 4 |
| Ready | 3 | 1 | 4 |
| Available | 3 | 0 | 3 |

Although all four Pods are Ready, only three are Available. For `maxUnavailable: 0`, the Deployment controller cannot remove an old Available Pod yet. When B1 completes its readiness period, four Pods count as Available. The Deployment controller may then reduce A's desired count to two, leaving at least three Available under normal rollout reconciliation.

### Does Available determine Service traffic? (final clarification Q B)

My answer: yes, a Ready Pod can receive normal Service traffic even before it is Available. Correct, assuming the Service selector matches, endpoint discovery and networking are functioning and no additional traffic policy prevents it.

| Property | Ready | Available |
|---|---|---|
| Current readiness condition | Yes | Required as a basis |
| Extra continuous readiness window | No | Yes, when `minReadySeconds > 0` |
| Normal Service endpoint traffic eligibility | Yes (subject to matching and routing) | Not directly |
| Controls rollout availability calculations | Basis | Yes |
| Separate health endpoint or probe | Readiness conditions/probe | No |

**Memory aid:** Ready answers whether the Pod can serve now; Available answers whether the controller can count it as stable enough for rolling-update decisions. `minReadySeconds` does not normally delay Service traffic. A special Service configuration such as `publishNotReadyAddresses`, or other routing behavior, can change normal readiness-based routing; I do not need these details yet.

### How Pod status travels to ReplicaSet and Deployment

My initial understanding: the ReplicaSet controller reports availability to the Deployment controller, which uses that information to decide when to reduce the old ReplicaSet. I was nearly correct. The controllers coordinate through **objects persisted by the API server**, not by calling each other directly. The Deployment controller also reports aggregated readiness and availability of its own Deployment, though it does not directly set individual Pod readiness.

Example ReplicaSet object fragment (illustrative):

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: employee-api-v2
spec:
  replicas: 1
  minReadySeconds: 30
status:
  replicas: 1
  readyReplicas: 1
  availableReplicas: 0
```

Example Deployment fragment at the same logical stage:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: employee-api
spec:
  replicas: 3
status:
  replicas: 4
  updatedReplicas: 1
  readyReplicas: 4
  availableReplicas: 3
```

| Field | Meaning |
|---|---|
| `spec.replicas` | Requested replica count for this specific object |
| `status.replicas` | Most recently observed count of active/non-terminating replicas |
| `status.readyReplicas` | Count of replicas with Ready Pod condition |
| `status.availableReplicas` | Count that satisfies availability criteria |
| `status.updatedReplicas` (Deployment) | Count using the desired Pod template |

`spec` and `status` can temporarily differ because actions and observations are asynchronous. Status is controller-reported observation, not a second instruction telling Kubernetes how many Pods to run.

```mermaid
flowchart TD
    P["Application / readiness result"] --> K["kubelet"]
    K -->|"Update Pod status via API server"| PS["Pod object: Ready condition"]
    PS -->|"API watch / cache"| RC["ReplicaSet controller"]
    RC -->|"Update RS status via API server"| RS["RS: readyReplicas and availableReplicas"]
    RS -->|"API watch / cache"| DC["Deployment controller"]
    DC -->|"Aggregate status via API server"| DS["Deployment status"]
    DC -->|"Evaluate strategy; update RS spec via API server"| RS
```

All accepted updates are stored through the API server in etcd. The Deployment controller observes relevant objects and reconciles according to strategy. It uses availability information from the observed ReplicaSets. The ReplicaSet controller similarly observes Pod status.

**Final clarification Q C:** I said kubelet updates Pod readiness, each ReplicaSet object updates its own replica status, and Deployment availability aggregates counts. The last two needed the terminology correction: objects are data, not executing software. The **ReplicaSet controller** updates each ReplicaSet's status; the **Deployment controller** updates its Deployment's aggregate status.

| Who updates? | What is updated? |
|---|---|
| kubelet | Status/conditions of assigned Pods (readiness also accounts for relevant readiness gates) |
| ReplicaSet controller | Each owned ReplicaSet's observed replica, Ready and Available counts |
| Deployment controller | Deployment's aggregated observed replica, rollout, Ready and Available counts |

Read-only commands for later verification in my local environment:

```powershell
kubectl get pods -n learning
kubectl get rs -n learning
kubectl get rs <replicaset-name> -n learning -o yaml
kubectl get deployment employee-api -n learning -o yaml
kubectl describe deployment employee-api -n learning
```

I did not execute these commands in this revision; inspect my current context and actual names before using them.

---

## T003.2 — Pod selection during ReplicaSet scale-down

I asked: "When the ReplicaSet controller requests Pod deletion, based on what does it select the node/Pod? Creation uses the scheduler to assign a suitable node. How does the opposite flow work?"

The key distinction is that creation starts with an unassigned Pod object, whereas deletion starts with an existing Pod (which may already have a node). The ReplicaSet controller decides which excess Pod to delete. The scheduler is **not** invoked to select a Pod to remove during ordinary ReplicaSet scale-down. The controller submits a deletion request; the kubelet on the assigned node stops the Pod's containers and cleans up with the runtime.

Example: three v1 Pods on three worker nodes; A1 and A2 Ready, A3 Not Ready. The Deployment controller sets old RS desired = 2. Observed active Pods = 3, so one must be removed. A3 is a likely candidate because Kubernetes generally prefers less-useful/less-healthy Pods during count reduction. This is a preference, not a promise about a particular Pod. An unscheduled Pending Pod often comes before assigned Pods; readiness, configured deletion-cost preferences, related-Pod distribution, and relative age can influence selection. It does not perform the scheduler's usual CPU-request fit calculation in reverse. There is no need to learn the exact sorting algorithm or deletion-cost annotation at this point; I chose to stop at this high-level understanding.

```mermaid
flowchart TD
    A["ReplicaSet desired count changes"] --> B{"Observed active vs desired"}
    B -->|"Too few"| C["ReplicaSet controller requests Pod creation"]
    C --> D["Scheduler assigns suitable node"]
    D --> E["Assigned kubelet + runtime start containers"]
    B -->|"Too many"| F["ReplicaSet controller selects excess Pod"]
    F --> G["Deletion request via API server"]
    G --> H["Assigned kubelet + runtime terminate and clean up"]
```

**Final clarification Q D:** I answered that ReplicaSet controller, not kube-scheduler, selects the Pod for deletion. Correct.

---

## T003.3 — Scheduler, CPU requests and resource limits

### Round 1, Q5: Why does the scheduler consider requests rather than limits?

My answer: better infrastructure utilization. Limits describe maximum resource consumption, but Pods may normally consume less. I gave an example of a 2000m CPU node and four Pods limited to 500m each, while each actually uses 200m. If scheduling were based only on limits, the node would appear fully allocated although only 800m is being used.

To complete the example, assume each Pod requests 200m CPU. Compare CPU-only feasibility, ignoring other resource/placement constraints:

| Calculation | Hypothetical: schedule using limits | Normal: schedule using requests |
|---|---:|---:|
| Node allocatable CPU | 2000m | 2000m |
| Per-Pod request | 200m | 200m |
| Per-Pod limit | 500m | 500m |
| Assumed per-Pod usage | 200m | 200m |
| Maximum Pods based on CPU alone | 4 | 10 |
| Sum of requests | 800m | 2000m |
| Sum of limits | 2000m | 5000m |
| Assumed actual usage | 800m | 2000m |
| Unused CPU at assumed usage | 1200m | 0m |

This explains resource overcommitment: sum of limits can exceed allocatable CPU. If all ten Pods demanded their limit simultaneously, CPU contention would occur; each is not guaranteed 500m. A Pod requesting 200m can potentially consume 400m if capacity exists and the configured limit allows it.

Requests should not be described as a universally guaranteed minimum runtime consumption. For scheduling, requests are the amount used for resource accounting; CPU requests also inform allocation under contention. Limits constrain resource use during execution, with resource-specific enforcement. The default scheduler uses requested resources for normal fit/scoring, plus other placement criteria. It does not schedule by instantaneous CPU usage.

### Round 2, Q8: Node has unused CPU but insufficient unallocated requests

```text
Node allocatable CPU:       4000m
Existing Pod CPU requests:  3500m
Existing actual CPU usage:  1200m
New Pod CPU request:        1000m
New Pod CPU limit:          1500m
```

```yaml
resources:
  requests:
    cpu: 1000m
  limits:
    cpu: 1500m
```

My answers: A. No, remaining CPU for scheduling is 500m so the request does not fit. B. The scheduler does not use actual CPU consumption; it considers total configured requests.

Both correct:

```text
Remaining scheduling capacity = 4000m - 3500m = 500m
New request 1000m > 500m  => cannot fit on this node by normal CPU fit rules
Actual unused CPU = 4000m - 1200m = 2800m (different concept)
```

The Pod can be scheduled elsewhere if a suitable node exists. If none exists, it remains unscheduled/Pending until requirements can be met; a configured autoscaler may help subject to infrastructure and scaling limits. This retains the connection to Day 45 without introducing new GKE-specific details.

```mermaid
flowchart TD
    A["New Pod requests 1000m CPU"] --> B["Node allocatable 4000m"]
    B --> C["Existing requests 3500m"]
    C --> D["Remaining for scheduling 500m"]
    D --> E{"1000m fits in 500m?"}
    E -->|"No"| F["Consider other eligible nodes; otherwise remain Pending"]
    B --> G["Actual unused CPU 2800m"]
    G --> H["Not the resource-fit input"]
```

---

## Revision closure — final recall and question coverage

I answered most of the original five questions independently and retained the API server, etcd, controller, scheduler and runtime relationships. The main remaining gap was understanding availability during a rollout. After clarifying it, I also understood `minReadySeconds`, status aggregation, reconciliation and scale-down selection. The mentor's initial informal assessments were 45/50 (first five recall questions) and 38/40 (corner scenarios 6–9); these were not formal exams. A later correction to Q B was addressed in the subsequent follow-up questions. My final understanding check confirmed the underlying concepts, with the minor terminology correction that controllers—not objects—update status.

| Revision round | Questions and status |
|---|---|
| Initial recall Q1–Q5 | GKE region/zone clarification; complete apply pipeline; Deployment vs RS; RS vs kubelet; resource requests vs limits. All preserved in relevant topic sections. |
| Corner checks Q6–Q9 | Control plane failure A–D; rolling strategy A–C; scheduler A–B; three dry-run commands. All preserved. |
| Rolling-update follow-up A–D | 5+2=7, 5−1=4; original inaccurate Yes for failed readiness corrected; separate RS objects and controllers; Deployment desired count unchanged. |
| Ready/rolling update follow-up A–C | Running but Not Ready, no new v2 or old RS reduction while unavailable in the specified example, persistence through API, RS deletion request. |
| Final check A–E | 10:00:55; traffic before availability; status owners; RS selection; observe/compare/act reconciliation. All recorded, including terminology correction. |
| My additional doubts | Non-terminating, surge terminology, Ready vs Available, Ready=1 / Available=0, status communication, actual RS object updates, reconciliation meaning, deletion selection. All explained. |

**Evidence audit:** No new practical commands or cloud resources were executed in this revision. The snippets, output, timeline, YAML and calculations are explicitly illustrative. No original screenshots were present, so this supplement contains editable Mermaid diagrams rather than invented screenshots. I do not need another Day 45 theory round now; I can reinforce this later using the Employee API in an authorized local environment.

## Official references for future verification

- [Kubernetes Deployment API and status fields, including minReadySeconds](https://kubernetes.io/docs/reference/kubernetes-api/apps/deployment-v1/)
- [Kubernetes ReplicaSet, including scale-down selection](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)
- [Kubernetes API processing and dry-run semantics](https://kubernetes.io/docs/reference/using-api/api-concepts/)
- [Google Cloud — GKE cluster configuration and regional availability](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/configuration-overview)

These references support the technical clarifications; the personal answers, examples and explanation sequence come from my Day 45 revision discussion.

**Next:** Day 46 — Kubernetes Architecture: Worker Nodes, Container Runtime and Pod Lifecycle.
