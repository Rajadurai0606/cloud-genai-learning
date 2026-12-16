# Day 45 — Kubernetes architecture: Control plane

**Completed:** 16 December 2026 | **Project:** fictional Employee API | **Status:** theory completed; repeat labs deferred to revision.

I originally started Day 45 to understand GKE. I split the scope into Day 45 (control plane), Day 46 (worker nodes), and Day 47 (GKE managed architecture). These notes preserve my questions and corrections, not just definitions. All numerical scenarios and outputs below are illustrative; no new cluster commands were executed or cloud resources created on Day 45. Earlier labs are referenced, not claimed as new tests. Early conversation content is reconstructed from the available detailed conversation summary and retrieved context; exact wording and every original diagram cannot be independently verified. No original Day 45 screenshots were available.

## T001 — Why Kubernetes and why GKE?

I can run Kubernetes locally using Docker Desktop, on company-owned physical infrastructure, or on cloud VMs. GKE is not a prerequisite for Kubernetes. Kubernetes manages workload state; GKE operates the managed Kubernetes platform and integrates infrastructure operations. The same core resources work across environments, but networking, storage and identity configurations may differ.

My question was what GKE actually adds when Kubernetes already replaces Pods. In a fictional cluster of five microservices and 17 replicas, Kubernetes handles workload reconciliation even without GKE. If a container crashes, kubelet can restart it; if an entire managed Pod disappears, a controller requests replacement. GKE adds managed control-plane operation, upgrades, security maintenance and infrastructure integrations. Regional control planes improve resilience; self-managed teams can also build highly available control planes.

```mermaid
flowchart TD
 A[Kubernetes workloads] --> B[Self-managed cluster]
 A --> C[GKE cluster]
 B --> D[My infrastructure team operates control plane]
 C --> E[Google operates control plane]
```

If the control plane is unavailable, existing Pods can continue and kubelet can perform local restarts. New scheduling and controller-driven replacement are impaired; kubectl scale cannot succeed without an available API server. HPA cannot carry out normal scaling. My team restores a self-managed control plane; Google operates recovery in GKE. Application resilience remains our responsibility. Google handles managed control-plane patches; my team checks application compatibility and maintenance requirements.

### Capacity and autoscaling

I initially thought HPA checks node availability before increasing replicas. Correction: HPA changes the desired replica count using metrics; scheduler checks node fit. With three nodes of 8 CPU/16 GiB each, an illustrative HPA increase from 3 to 10 could leave 5 running and 5 Pending if capacity is insufficient. HPA does not create nodes. I also thought Kubernetes could create worker nodes from spare physical capacity. Core Kubernetes cannot provision VMs or physical servers itself. For a physical server of 64 CPU/128 GiB hosting three 8 CPU/16 GiB VMs, spare hardware alone does not automatically create another node. My team or an infrastructure integration must provision it and join it. Horizontal node scaling normally need not stop existing workloads; vertical resizing may require disruption.

```mermaid
flowchart TD
 H[HPA changes desired replicas] --> D[Deployment controller]
 D --> R[ReplicaSet controller creates Pod objects]
 R --> S[Scheduler checks fit]
 S -->|No fit| P[Pending Pod]
 P --> C[Cluster Autoscaler if enabled and eligible]
 C --> V[Compute Engine provisions VM]
 V --> N[New worker joins]
 N --> S
```

I initially thought the threshold was 10 Pods. It is not fixed: if 15 fit, the 16th might trigger scaling. If maximum nodes is 5 and capacity is exhausted, Pods can remain Pending. GKE Standard autoscaling requires suitable node groups, enabled autoscaling, quotas and capacity. HPA scales workload replicas; Cluster Autoscaler scales nodes; GCE supplies VMs.

## T002 — GCP, GCE, GKE and Cloud Run

GCP = Google Cloud Platform; GCE = Google Compute Engine; GKE = Google Kubernetes Engine. GCP includes GCE, GKE, Cloud Run, Artifact Registry, Secret Manager and Cloud Storage. I can use GCP and Kubernetes without using GKE: request four GCE VMs, install a control plane on one and workers on three. My team maintains Kubernetes and recovers the API server. Self-managed Kubernetes can be useful for special control-plane customisation, existing automation or cross-cloud requirements. Scaling can be manual (provision VM, install node components, join, verify `kubectl get nodes`) or automated with a supported autoscaler/cloud integration.

| Requirement | Choice | Reason |
|---|---|---|
| Legacy Windows app requiring administrator access | GCE | Request general-purpose VM |
| 30 microservices requiring Kubernetes but no control-plane maintenance | GKE | Managed control plane; my initial GCE answer missed the requirement |
| Simple HTTPS container without cluster management | Cloud Run | Run container without managing Kubernetes |

I initially thought the physical server behind GCE belonged to my company. Google owns/operates its data-centre hardware, networking, power, cooling, virtualisation and GCE service. My team maintains the guest OS and self-managed Kubernetes; app team fixes Python defects. Google handles physical memory failures; my team designs fault tolerance. GCE provides a VM with selected OS image, not just bare physical hardware. This is infrastructure as a service.

```mermaid
flowchart TD
 subgraph Google[Google-managed infrastructure]
 P[Physical server] --> H[Virtualisation / hypervisor]
 H --> V[Virtual machine]
 end
 subgraph Team[Team-managed software in self-managed GCE]
 O[Guest OS] --> K[Kubernetes components] --> A[Application]
 end
 V --> O
```

### Virtualisation, host OS, source image, boot disk and guest OS

My question: is virtualisation creating VMs inside a physical server? Yes, broadly. A hypervisor provides virtual CPU, memory and devices with isolation, supported by provisioning systems. Example physical server 64 cores/256 GiB/4 TB; VM1 8 vCPU/32 GiB, VM2 4/16, VM3 16/64. Different VMs can run Ubuntu, Windows or Debian on the same underlying virtualisation infrastructure. A host OS, where applicable, is not a source image. Google's internal host implementation is not necessary for my learning.

I request `employee-api-server`, 4 vCPU, 16 GiB, 100 GB boot disk, Ubuntu 24.04 LTS. GCE creates the VM and initialises its boot disk from the chosen image. The source image is reusable stored data; the boot disk is the VM's independent storage containing OS/startup files; the guest OS is the running operating system. 100 GB describes capacity, not the OS. Installing Python or SQL Server in a VM does not modify the original image or other VMs.

```mermaid
flowchart TD
 I[Ubuntu source image] --> D1[VM1 boot disk 100 GB]
 I --> D2[VM2 boot disk 200 GB]
 D1 --> V1[VM1 running Ubuntu]
 D2 --> V2[VM2 running Ubuntu]
 V1 --> P[Python installed here only]
```

I initially thought each isolated VM needed its own source image. Correction: five VMs can reuse one source image but have five independent boot disks and guest OS instances. A Windows VM uses a Windows source image, not the physical host's OS. Laptop analogy: Windows 11 host → hosted virtualisation → VM → boot disk → Ubuntu guest. This is not an exact description of GCE internals.

Docker analogy (not identical because containers share a kernel):

```powershell
docker run -d --name employee-api-1 -p 8001:8000 employee-api:v1
docker run -d --name employee-api-2 -p 8002:8000 employee-api:v1
```

One image, two independent containers. Similarly one OS image can initialise multiple VM disks.

### Changing the OS

I asked whether my company needs to install a new hypervisor to change Ubuntu to Windows. No. Google already operates virtualisation. Prefer creating a compatible new Windows VM, migrating/testing, then removing the old VM when safe. Alternatively, where supported, stop the VM, back up, replace its boot disk with a compatible Windows disk and start it. This can cause downtime and requires compatibility checks. The new 100 GB disk does not automatically contain my Ubuntu files. A separate 200 GB data disk may simplify migration, subject to filesystem/application compatibility.

```mermaid
flowchart TD
 A[Ubuntu VM with 100 GB boot disk] --> B[Back up and stop]
 B --> C[Detach old boot disk]
 C --> D[Attach compatible Windows boot disk]
 D --> E[Start and verify]
```

My final answers: Google manages hypervisor; my infrastructure team patches Ubuntu on self-managed GCE; choose GKE to avoid control-plane maintenance while retaining Kubernetes, Helm and HPA. Standard gives more node configuration control; Autopilot manages most node operations. Detailed comparison deferred to Day 47.

## T003 — Overall Kubernetes architecture

Four independent Ubuntu VMs can become a self-managed cluster by installing the relevant components. The control plane manages cluster state; worker nodes execute workloads. Docker Desktop may combine roles on one node. GKE control-plane machines are managed separately and not normally listed as worker nodes.

```mermaid
flowchart TD
 U[Developer / kubectl] --> API
 subgraph CP[VM1 - Control plane]
 API[kube-apiserver] <--> E[etcd]
 S[kube-scheduler] <--> API
 C[kube-controller-manager] <--> API
 CC[cloud-controller-manager where configured] <--> API
 end
 subgraph W1[VM2 - Worker]
 K1[kubelet] --> R1[container runtime] --> P1[Employee API Pod 1]
 end
 subgraph W2[VM3 - Worker]
 K2[kubelet] --> R2[container runtime] --> P2[Employee API Pod 2]
 end
 subgraph W3[VM4 - Worker]
 K3[kubelet] --> R3[container runtime] --> P3[Employee API Pod 3]
 end
 API <--> K1
 API <--> K2
 API <--> K3
```

Networking omitted for focus. kube-proxy implements conventional Service networking (alternatives exist); CNI handles Pod networking. API server is the communication hub, not a direct API→scheduler→kubelet command chain. Scheduler and kubelet observe objects via API. Cloud controller integrates cloud-specific operations where configured.

| Component | My memory aid |
|---|---|
| API server | Central API entry point |
| etcd | Kubernetes object state storage |
| Controller manager | Reconcile desired and observed state |
| Scheduler | Where a Pod should run |
| kubelet | Ensure assigned Pods run as specified |
| Runtime | Create/start/stop containers |
| Pod | Unit of deployment and container grouping |

### Pod versus runtime

I initially thought the runtime was inside each Pod. It is a node-level service, e.g. containerd, outside application Pods. One worker can have one kubelet, one runtime, three Pods and three application containers. Deleting a Pod does not delete the runtime. In another example Employee Pod (1 container), Department Pod (1), Notification Pod (2): I initially counted four Pods; actually three Pods and four application containers. A Pod is not an execution engine. It defines grouping, shared network and configured volumes. kubelet coordinates execution; runtime performs it. Containers in the same Pod can communicate via localhost, share Pod IP (illustrative 10.244.0.15) and share volumes if configured. If API container crashes, the log collector can continue; kubelet requests restart according to policy. Without a runtime kubelet cannot independently start containers.

```mermaid
flowchart TD
 subgraph Node[Worker node]
 K[kubelet] --> R[containerd]
 subgraph P[Notification Pod]
 A[API container] <-->|localhost| L[Log collector]
 A --> V[Shared configured volume]
 L --> V
 end
 R --> A
 R --> L
 end
```

```powershell
docker run -d --name employee-api -p 8000:8000 employee-api:v1
```
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: employee-api
spec:
  containers:
    - name: employee-api
      image: employee-api:v1
      ports:
        - containerPort: 8000
```

Two Pods with one Employee container and two Notification containers = two Pods, three application containers. I answered localhost, restart of failed container, and runtime dependency correctly. CRI, OCI, CNI, sandbox and namespaces deferred to later learning.

## T003.1 — API server, etcd, admission and dry run

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: employee-api
spec:
  replicas: 3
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
```powershell
kubectl apply -f deployment.yaml
kubectl get pods
kubectl scale deployment employee-api --replicas=5
```

API server receives the request, authenticates identity, authorizes action, applies admission and validation, persists the object in etcd. etcd is a distributed key-value store for Kubernetes objects and recorded state (desired and observed status), including Deployment, ReplicaSet, Pod, ConfigMap, Secret and Service. It stores image references, not image binaries, application processes or logs. At the conceptual instant of Deployment persistence, controllers have not necessarily created ReplicaSets or Pods. Work happens asynchronously. I correctly identified API server as RBAC enforcement point and etcd as storage, not an execution engine.

```mermaid
flowchart TD
 A[kubectl apply] --> B[API server: authentication]
 B -->|Allowed| C[Authorization]
 C -->|Allowed| D[Mutating admission]
 D --> E[Object validation]
 E --> F[Validating admission]
 F --> G[Persist in etcd]
 G --> H[Controllers observe via API]
 B -->|Rejected| X[Reject request]
 C -->|Rejected| X
 E -->|Invalid| X
 F -->|Policy violation| X
```

Simplified flow: decoding, defaulting and validation occur at various points. Authentication = who; authorization = can I perform operation; admission = is this particular request acceptable or should it be modified; object validation = valid structure and semantics. .NET analogy: JWT authentication, role/policy authorization, enrichment, model/business validation, database persistence; controllers resemble background processing after an API saves an order.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: learning
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
```

Assuming this is the only granted permission via a binding, `kubectl get pods -n learning` allowed; `kubectl apply -f deployment.yaml -n learning` rejected. Authorization to create Deployments does not mean every configuration is acceptable. Fictional admission policies could require approved registry, non-root, resource limits or reject privileged containers. Such a policy must be configured and check the relevant object/template; Pod Security Admission may reject resulting Pods rather than the Deployment itself.

Mutating admission can add defaults, e.g. a configured LimitRange on Pod creation:

```yaml
resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 500m
    memory: 256Mi
```
```mermaid
flowchart LR
 A[Submitted Pod] --> B[Mutation adds defaults] --> C[Validation] --> D[Accepted object]
```

Validation examples: replicas -3 or -5 invalid; replicas `"three"` invalid type; selector employee-api with template department-api invalid mismatch. A syntactically valid nonexistent image normally passes API validation; later runtime pull can fail (`ErrImagePull`, `ImagePullBackOff`). I initially answered yes to image existence checking but my explanation was no; corrected to no unless special policy checks it.

### Helm lint versus actual API validation

```powershell
helm lint ./helm/employee-api
helm template employee-api ./helm/employee-api
kubectl apply -f deployment.yaml --dry-run=server
```

Helm lint checks chart metadata, templates and certain manifest issues, not merely indentation. `replicas: {{ .Values.replicaCount }}` with value -3 may pass lint depending on chart/schema but fail API validation. `values.schema.json` can enforce nonnegative values. Lint passing does not imply RBAC/admission success. Server dry run uses actual server processing without persistence; returned object can contain defaults and mutations, not necessarily identical to input.

```mermaid
flowchart TD
 A[Commit] --> B[CI Helm lint] --> C[Render templates]
 C --> D[Server dry run with cluster access]
 D --> E[CD Helm upgrade/install]
 E --> F[API auth and admission / persist]
 F --> G[Controllers and scheduler]
 G --> H[kubelet and runtime]
 H --> I[Readiness and smoke test]
```

Illustrative pipeline only, not a change to our existing workflow. Lint catches template issues; API catches invalid replicas, RBAC and policy; scheduler catches capacity; runtime catches image/startup; readiness and smoke test catch application issues.

### Client versus server dry run

My confusion was what preparing a request without submitting a write means. Client parses YAML, builds the object and performs available client checks; it does not submit the resource write. It can still contact API for discovery, schema or existing objects, with authentication/authorization for those reads. Server dry run submits a write marked dry-run, checks write permissions and admission, returns processed object but does not persist. Normal apply persists and controllers can act.

```mermaid
flowchart TD
 A[Read YAML] --> B[Prepare object]
 B --> C[Client dry run: return prepared object]
 B --> D[Server dry run: API processing]
 D --> E[Return processed object without persistence]
 B --> F[Normal apply: API processing]
 F --> G[Persist and reconcile]
 C -. May use discovery/schema .-> D
```

The dotted arrow denotes possible read communication only, not a server dry-run write.

```csharp
var employee = new Employee { Name = "Employee A", Department = "Engineering" };
var json = JsonSerializer.Serialize(employee);
Console.WriteLine(json); // Prepare locally, no POST
// Fictional API implements dryRun itself; not automatic HTTP behaviour:
await httpClient.PostAsJsonAsync("/employees?dryRun=true", employee);
```

| Check | Client | Server | Normal apply |
|---|---|---|---|
| Resource write submitted | No | Dry-run | Yes |
| Write authorization/admission | No | Yes | Yes |
| Server-processed object | No | Yes | Yes |
| Persistent change | No | No | Yes |

I answered all final questions correctly: read-only developer may succeed with client dry run; server dry run create fails without create permission; server returns applicable defaults (LimitRange example applies to Pod submission); client dry run does not guarantee zero API communication.

```powershell
kubectl config current-context
kubectl apply -f deployment.yaml --dry-run=client -n learning -o yaml
kubectl apply -f deployment.yaml --dry-run=server -n learning -o yaml
```

Proposed comparison only; existing resources can influence apply output. Neither command persists a resource write.

## T003.2 — Controllers and reconciliation

kube-controller-manager hosts multiple controllers. Deployment controller manages ReplicaSets; ReplicaSet controller maintains active Pods; Node controller monitors node health/responds to failure; Job controller manages successful task completions; HPA controller adjusts workload replica count. Controllers communicate through API server, not directly with etcd. They use watches, caches and work queues, not repeated direct database queries.

```csharp
builder.Services.AddHostedService<DeploymentController>();
builder.Services.AddHostedService<ReplicaSetController>();
builder.Services.AddHostedService<NodeController>();
builder.Services.AddHostedService<JobController>();
```

Conceptual .NET Worker Service analogy only; Kubernetes controllers are not .NET BackgroundServices.

```mermaid
flowchart TD
 API[kube-apiserver] <--> E[etcd]
 subgraph CM[kube-controller-manager]
 D[Deployment controller]
 R[ReplicaSet controller]
 N[Node controller]
 J[Job controller]
 H[HPA controller]
 end
 D <--> API
 R <--> API
 N <--> API
 J <--> API
 H <--> API
```
```mermaid
flowchart TD
 A[Observe objects] --> B[Compare desired and observed state]
 B --> C{Match?}
 C -->|Yes| A
 C -->|No| D[Correct through API server]
 D --> A
```

My answers: manager hosts multiple controllers; no direct etcd access; desired 5/observed 3 means request two more; scheduler not ReplicaSet selects node; ImagePullBackOff does not trigger a fourth Pod if three active Pods exist. My reasoning was another Pod would not fix root cause; technical reason is active count already matches desired count.

### Deployment controller versus ReplicaSet controller

I asked why both descriptions sound identical. They manage different objects. Deployment controller observes Deployment, creates/updates ReplicaSets and coordinates rollout; ReplicaSet controller observes ReplicaSets and creates/deletes Pod objects. All requests go through API. One ReplicaSet controller reconciles many ReplicaSet objects independently, not one controller process per ReplicaSet.

```mermaid
flowchart TD
 D[Deployment employee-api] --> DC[Deployment controller]
 DC --> RS[ReplicaSet employee-api-abc123]
 RS --> RC[ReplicaSet controller]
 RC --> P1[Pod 1]
 RC --> P2[Pod 2]
 RC --> P3[Pod 3]
```

Initial desired 3/observed 0: create 3 Pod objects. Delete one Pod: desired 3/observed 2, create one replacement using existing ReplicaSet. Scale down desired 2/observed 3: delete one. Scale Deployment 3→5 without template change: Deployment controller updates existing ReplicaSet; no new ReplicaSet required. Image v1→v2 changes template, creates or reuses matching ReplicaSet. Rollback coordinates appropriate ReplicaSets. Old ReplicaSets may remain at zero according to revision history configuration.

```powershell
kubectl delete pod <pod-name>
kubectl scale deployment employee-api --replicas=5
kubectl rollout history deployment employee-api
kubectl rollout undo deployment employee-api
```

### Rolling update: why old ReplicaSet does not recreate deleted Pods

My question: won't old ReplicaSet think a Pod disappeared and create another? Deployment controller first reduces its desired count, then ReplicaSet controller deletes excess Pods. If an old Pod disappears unexpectedly before its desired count is reduced, replacement may still be appropriate.

```yaml
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
```

I initially thought maxUnavailable 0 means minimum one running. Correction: minimum available = desired − maxUnavailable = 3. Available means Ready for minReadySeconds, not just Running. Maximum rollout desired count = desired + maxSurge = 4; terminating Pods can temporarily increase actual count beyond this. These are rollout constraints, not absolute availability guarantees.

| Desired | maxUnavailable | Minimum available | maxSurge | Maximum rollout count |
|---:|---:|---:|---:|---:|
|3|0|3|1|4|
|3|1|2|0|3|
|3|2|1|2|5|
|5|0|5|1|6|
|5|2|3|2|7|

| Stage | Old RS desired | New RS desired | Total |
|---|---:|---:|---:|
|Initial|3|0|3|
|Create new|3|1|4|
|New available, reduce old|2|1|3|
|Create new|2|2|4|
|Reduce old|1|2|3|
|Create new|1|3|4|
|Finish|0|3|3|

```mermaid
flowchart TD
 A[3 available v1 Pods] --> B[Create 1 v2 Pod]
 B --> C{v2 available?}
 C -->|No| D[Keep 3 old Pods] --> C
 C -->|Yes| E[Deployment controller reduces old desired to 2]
 E --> F[ReplicaSet controller sees desired 2 / observed 3]
 F --> G[Delete one old Pod]
 G --> H[Desired 2 / observed 2: no replacement]
 H --> I[Continue rollout]
```
```mermaid
flowchart TD
 DC[Deployment controller] --> A[Old RS v1]
 DC --> B[New RS v2]
 RC[One ReplicaSet controller] <--> A
 RC <--> B
 A --> P1[Old Pods]
 B --> P2[New Pods]
```

Sequence illustrative and asynchronous. I correctly answered new RS created by Deployment controller, additional Pods by ReplicaSet controller, deleted Pod handled by existing RS, scale alone does not create new RS.

### Job controller

I asked what Job it completes. Employee API continuously serves requests (Deployment); report generator, database migration or data importer of 1,000 records performs finite task and exits (Job). The application does the work, not the controller. Job controller creates Pods and tracks successful completions, subject to retry and other limits.

```python
print("Generating employee report...")
# Generate report
print("Employee report generated successfully.")
```
```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: employee-report-job
spec:
  completions: 1
  parallelism: 1
  backoffLimit: 3
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: report-generator
          image: employee-report:v1
```

Fictional image. completions 1 = one successful completion; parallelism 1 = normally one active Job Pod; backoffLimit 3 limits retries; Never = no failed container restart within same Pod. Job can retry and does not guarantee exactly-once business execution. Deployment containers normally restart on successful exit; Job success counts towards completion.

```mermaid
flowchart TD
 J[Job object] --> C[Job controller requests Pod]
 C --> S[Scheduler] --> K[kubelet/runtime] --> A[Application executes]
 A --> B{Success?}
 B -->|Yes| D[Record completion]
 B -->|No| E{Retry allowed?}
 E -->|Yes| C
 E -->|No| F[Job failed]
```

### ReplicaSet controller versus kubelet — observations to retain

I asked who creates a Pod because both seem to monitor Pods. ReplicaSet controller creates/deletes API Pod objects across cluster. kubelet on selected worker prepares execution environment and coordinates containers through runtime/networking. Scheduler assigns node; API server persists object. A Pod can exist without any running container (unscheduled Pending, image failure, crash).

**Scenario A: container crashes but Pod remains active.**

```text
ReplicaSet controller's observation:
Desired Pods: 3
Observed active Pods: 3
No additional Pod required.

kubelet's observation:
Pod 2 assigned to my worker node.
Expected container: Running
Observed container: Terminated
Request container restart according to restart policy.
```

```mermaid
flowchart TD
 A[Container crashes] --> R[ReplicaSet controller: 3 desired / 3 active]
 R --> N[No new Pod]
 A --> K[kubelet: expected Running / observed Terminated]
 K --> C[Runtime restarts container according to policy]
```

Pod name can stay the same while RESTARTS increases. ImagePullBackOff also counts as active Pod; kubelet/runtime retry image pull.

**Scenario B: entire Pod deleted.**

```text
ReplicaSet controller's observation:
Desired Pods: 3
Observed active Pods: 2
Request one replacement Pod object.

kubelet's observation:
Deleted Pod: terminate and clean up local containers.
Replacement Pod assigned to my node (if selected): prepare environment and start containers.
```
```mermaid
flowchart TD
 A[Pod deleted] --> R[ReplicaSet controller: 3 desired / 2 active]
 R --> P[Request replacement through API]
 P --> S[Scheduler selects node]
 S --> K[kubelet observes assignment]
 K --> C[Runtime starts containers]
```

Replacement can run on a different node. Scale down: controller selects excess Pod and requests deletion through API; hosting kubelet handles termination and cleanup. My final answers A–E correct: Deployment controller coordinates RS counts; ReplicaSet deletes excess; kubelet restarts container; ReplicaSet requests replacement, scheduler selects node, kubelet coordinates runtime; Pod object can exist without running container.

## T003.3 — Scheduler, filtering and scoring

Scheduler observes unscheduled Pods, filters unsuitable nodes, scores eligible nodes and records assignment through API. It does not start containers. I mistakenly answered Deployment controller creates Pod objects in one quiz; correction ReplicaSet controller does so for Deployment-managed Pods.

| Node | Remaining CPU for scheduling | Remaining memory | Fits request 500m/256Mi? |
|---|---:|---:|---|
|1|2000m|4096Mi|Yes|
|2|500m|1024Mi|Yes|
|3|100m|128Mi|No|

```yaml
resources:
  requests:
    cpu: 500m
    memory: 256Mi
  limits:
    cpu: 1000m
    memory: 512Mi
```
```mermaid
flowchart TD
 A[Unscheduled Pod] --> F[Filter]
 F --> N1[Node 1 eligible]
 F --> N2[Node 2 eligible]
 F --> N3[Node 3 excluded]
 N1 --> S[Score eligible nodes]
 N2 --> S
 S --> B[Record assignment via API]
 B --> K[kubelet/runtime]
```

Scoring does not automatically select node with most free resources. Resource scoring normally uses requests, and other criteria include affinity/topology. Custom plugins can differ. My question: shouldn't scheduler consider maximum limit? No, limit is not reservation. Example node1 remaining requests 600m, node2 500m, both fit 500m request despite 1000m limit. If application really needs 1000m accounted for, set request 1000m (neither fits). CPU request influences scheduling and CPU weight; CPU limit caps consumption, not guaranteed CPU. Memory request is scheduling accounting; memory limit can cause OOM termination if exceeded. QoS classes: BestEffort (not bestfit), Burstable, Guaranteed; CPU and memory requests and limits must be equal and specified for every container for conventional container-level Guaranteed QoS.

### Remaining scheduling capacity versus unused CPU

Node2 allocatable 4000m; existing requests 3500m; remaining scheduling capacity 500m. Actual existing usage 1500m, unused capacity 2500m (simplified ignoring overhead). New Employee API can consume 800m with 500m request and 1000m limit if CPU available.

| App | Request | Actual usage | Peak demand |
|---|---:|---:|---:|
|Department|1000|400|1000|
|Notification|1000|300|1000|
|Report|1000|500|1000|
|User|500|300|500|
|Employee|500|800|1000|
|Total|4000|2300|4500|

After scheduling, remaining requests 0, unused actual capacity 1700m. At peak demand 4500m versus 4000m, CPU contention occurs; OS distributes CPU time using weights influenced by requests. Employee may receive less than 1000m. No automatic rescheduling or restart solely due to CPU contention. CPU quota throttling differs from contention: quota exhausted versus competing for capacity.

```mermaid
flowchart TD
 N[Node allocatable 4000m] --> R[Requests: 3500 + 500 = 4000m]
 N --> U[Usage: 1500 + 800 = 2300m]
 R --> A[No remaining scheduling capacity]
 U --> B[1700m currently unused]
```

Why not schedule limits? Four apps each request 500m, limit 1000m, actual usage 200/300/200/300 = 1000m. Total requests 2000m, limits 4000m; scheduling by limits would block more apps even though requests leave 2000m. Overcommit allows total limits beyond capacity, with performance tradeoffs. Final quiz four Pods each request 500m, limit 1500m on 4000m node: requests 2000m, limits 6000m, remaining 2000m, allowed. If all need peak at once, capacity cannot satisfy all.

### Scheduling checks and Pending

4000m allocatable, requests 3500m, usage 800m, new request 1000m: cannot fit (500m remaining). Quiz: 4000m − 3000m = 1000m, new 1500m cannot fit even with usage 500m. Final quiz: 4000m − 3500m = 500m, new 500m fits; 900m actual usage allowed if spare CPU; 1000m limit not guaranteed; fully requested 4000m cannot fit another 100m even if usage 1200m. All final answers correct, assuming other constraints pass and no preemption.

```mermaid
flowchart TD
 P[Pod object] --> S[Scheduler filters nodes]
 S --> F{Suitable node?}
 F -->|Yes| A[Assign node]
 F -->|No| N[Pending / unscheduled]
 N --> R[Retry as appropriate] --> S
 N --> C[Eligible autoscaler may add node]
```
```powershell
kubectl get pods -n learning
kubectl describe pod employee-api-abc123 -n learning
```
Illustrative output only:
```text
NAME                   READY   STATUS    RESTARTS
employee-api-abc123    0/1     Pending   0
Warning  FailedScheduling
0/3 nodes are available: 3 Insufficient cpu.
```

Pending can also mean a scheduled Pod is still preparing containers; inspect node assignment/events. Autoscaler may add nodes if enabled and eligible; no guarantee.

## T004 — Practical experiments: deferred, not executed today

I decided with my mentor not to repeat familiar labs immediately. Previous learning included ownership, Pod replacement, scaling, rolling updates, scheduling, dry runs and resource usage. Revisit in weekly troubleshooting revision; no automation change was made today. Read-only starting commands proposed:

```powershell
kubectl config current-context
kubectl get deployments -n learning
kubectl get replicasets -n learning
kubectl get pods -n learning -o wide
kubectl top pods -n learning
```

Verify local context before any mutation. No actual output collected today. Seven labs: ownership; delete Pod; scale; rolling update; unschedulable Pod; client/server dry run; requests vs actual CPU. All deferred, not marked as newly tested. No GCP charges incurred by this documentation session.

## T005 — Consolidated end-to-end architecture and troubleshooting

```mermaid
flowchart TD
 U[kubectl apply Deployment] --> API[kube-apiserver: auth / admission / validation]
 API <--> E[etcd: objects and status]
 API <--> DC[Deployment controller]
 DC -->|Request ReplicaSet| API
 API <--> RC[ReplicaSet controller]
 RC -->|Request Pod objects| API
 API <--> S[Scheduler: filter / score / bind]
 API <--> K[kubelet on assigned node]
 K --> R[Runtime and networking]
 R --> P[Pod environment and application containers]
 K -->|Report status| API
```

| Symptom | First responsibility to investigate |
|---|---|
| Unauthorized/Forbidden | API authentication/RBAC |
| Invalid replicas or policy denial | API validation/admission |
| Deployment exists but no ReplicaSet | Deployment controller/events |
| ReplicaSet count mismatch | ReplicaSet controller/events |
| Unscheduled Pending | Scheduler constraints; autoscaler if applicable |
| ImagePullBackOff | kubelet/runtime, registry/image credentials |
| Container crash, same Pod | kubelet/runtime and application logs |
| Entire Pod missing | ReplicaSet controller |
| Rollout stalled | Deployment controller, readiness, capacity |
| CPU slowdown | Runtime/OS quota, contention, app resource configuration |
| Control plane unavailable | Self-managed infrastructure team or GKE operations |

## Coverage audit and screenshot manifest

| Audit ID | Question / confusion / evidence | Location | Status |
|---|---|---|---|
|A01|Kubernetes without GKE; failure, upgrades, scaling and ownership|T001|Covered|
|A02|HPA checks capacity? Kubernetes creates nodes? fixed threshold? max nodes?|T001|Covered|
|A03|GCP/GCE/GKE terminology, self-managed GCE, manual/automatic scale|T002|Covered|
|A04|Physical server ownership, hardware/OS/app responsibility|T002|Covered|
|A05|Hypervisor, guest OS, changing OS, boot disk capacity, source image reuse|T002|Covered|
|A06|Three service selection scenarios and corrected GKE choice|T002|Covered|
|A07|Overall architecture, API hub, runtime outside Pod, counts, shared localhost|T003|Covered|
|A08|API/etcd object persistence, image references, RBAC|T003.1|Covered|
|A09|Admission vs validation, mutation, invalid replicas/selector, image check|T003.1|Covered|
|A10|Helm lint, render, CI/CD validation stages|T003.1|Covered|
|A11|Client/server dry run, authentication nuance, .NET analogy, four answers|T003.1|Covered|
|A12|Controller manager, watches/caches/queues, reconciliation, five answers|T003.2|Covered|
|A13|Deployment vs ReplicaSet, initial/scale/delete/upgrade/rollback|T003.2|Covered|
|A14|Job confusion, finite task, YAML and five answers|T003.2|Covered|
|A15|Old RS recreation concern, same controller, maxSurge/maxUnavailable|T003.2|Covered|
|A16|ReplicaSet vs kubelet, both observations, Pod object vs execution, final five answers|T003.2|Covered|
|A17|Scheduler filtering/scoring, requests vs limits, initial quiz correction|T003.3|Covered|
|A18|600m/500m example, 4000m node, contention/overcommit, final five answers/QoS|T003.3|Covered|
|A19|Pending events, autoscaler, seven labs deferred|T003.3/T004|Covered|
|A20|Consolidated flow, responsibilities, day split|T005|Covered|
|S00|Original Day 45 screenshots|Excel manifest|None available; no fabricated screenshots|

Audit is against the available conversation and detailed summary, not an independently retrieved verbatim transcript. Diagrams are editable Mermaid reconstructions, not original screenshots. Day 46: worker node, kubelet, runtime/CRI, Pod lifecycle, image pulls, node controller and high-level networking. Day 47: GKE Standard/Autopilot, node pools, autoscaling, availability, upgrades, cost and responsibilities. Detailed networking remains separate. No production data included.
