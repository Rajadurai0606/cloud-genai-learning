# Day 44 — Helm Release Management: Upgrade, Rollback, History & Uninstall

**Learning project:** fictional FastAPI Employee API (`cloud-genai-learning` / `01-python-fastapi`)  
**Environment:** Windows PowerShell, Docker Desktop Kubernetes, Helm, namespace `learning`  
**Practical starting state:** Helm release `employee-api`, Chart `employee-api-0.1.0`, application metadata `1.16.0`, image `employee-api:v16`, 3 replicas, ClusterIP Service port 8000  
**Learning rule:** These notes distinguish **observed results**, **explained concepts**, and **hypothetical examples**. I did not perform a Helm uninstall or a Pod-template-changing upgrade in Day 44. The original screenshots belong in the companion Excel workbook, not in these Markdown notes.

## My end-of-day summary

I learned how a Helm **Chart** becomes an installed **release**, how Helm stores new **release revisions** for upgrades and rollbacks, and how Kubernetes independently manages Deployments, ReplicaSets and Pods. I proved that scaling 3 → 2 → 3 Pods changed Helm revisions **1 → 2 → 3** while the **Kubernetes Deployment rollout revision stayed 1**. I inspected the installed Helm **manifest** and learned that it is the saved, rendered Kubernetes resource configuration—not a separate running application or a set of physical YAML files in a folder inside the cluster.

I also clarified production configuration management, `helm uninstall`, rolling updates, `kubectl rollout status` versus `kubectl rollout history`, and exactly how Helm submits generated resource definitions to Kubernetes.

---

## T001 — Inspect the first Helm release revision

### What I did

```powershell
helm history employee-api -n learning
```

**Actual result:**

```text
REVISION   STATUS     CHART               APP VERSION  DESCRIPTION
1          deployed   employee-api-0.1.0  1.16.0       Install complete
```

### What each field means

| Field | How I understand it |
|---|---|
| `REVISION: 1` | First recorded revision of this Helm release. |
| `STATUS: deployed` | Helm recorded the installation as deployed; it does not by itself prove the application can serve requests. |
| `CHART: employee-api-0.1.0` | Name and Chart package version from `Chart.yaml`. |
| `APP VERSION: 1.16.0` | Application version *metadata* from the starter `Chart.yaml`. |
| `DESCRIPTION: Install complete` | Helm's description of this revision. |

**A confusion I corrected:** `APP VERSION: 1.16.0` is not proof the Docker image tag is `1.16.0`. My actual application image is `employee-api:v16`, configured in `values.yaml`. Chart `version`, Chart `appVersion`, image `tag`, and Helm release `REVISION` are distinct concepts.

---

## T002 — Upgrade: changing replicas from 3 to 2

### Actual exercise

```powershell
helm upgrade employee-api .\helm\employee-api -n learning --set replicaCount=2
```

**Actual Helm response:**

```text
Release "employee-api" has been upgraded. Happy Helming!
STATUS: deployed
REVISION: 2
DESCRIPTION: Upgrade complete
```

### Command breakdown

| Part | Meaning |
|---|---|
| `helm upgrade` | Update an **existing** Helm release. |
| `employee-api` | The release name, not necessarily the Chart's name. |
| `.\helm\employee-api` | Path to my local Helm Chart. |
| `-n learning` | Namespace in which Helm manages this release. |
| `--set replicaCount=2` | Override the value from `values.yaml` **for this upgrade**. |

My local `values.yaml` still specified `replicaCount: 3`. `--set` did **not** rewrite that file. The override was used for the upgrade and recorded among the release's values. This was convenient for learning, but I recognised an important **configuration drift risk**: the checked-in file says 3, while the active Helm release says 2.

### My production question: should we edit `values.yaml` instead?

**My question:** “In real production, direct command is not recommended as values.yaml remains what it was. Better to change values.yaml and re-apply Helm, correct?”

**Clarification:** For a reproducible production deployment, I would normally maintain intended configuration in Git-reviewed values files, and use CI/CD to run **`helm upgrade`** with the selected files. That makes the deployment traceable. `--set` can still be useful in production for *controlled, recorded* dynamic values such as an image tag, but undocumented manual overrides can be confusing.

```powershell
# Example — using tracked configuration rather than a manual replica override
helm upgrade employee-api .\helm\employee-api -n learning -f .\helm\employee-api\values.yaml
```

This is an **illustrative command**, not one I executed in the exercise. Helm-managed resources should normally be updated via Helm rather than independently reapplying its generated manifests using `kubectl apply`.

### What did Kubernetes actually do?

Only `spec.replicas` changed: desired Pods 3 → 2. Kubernetes scaled down by removing one Pod. The remaining Pods did **not** need replacing merely because the replica count decreased.

```mermaid
flowchart TD
    A[Helm Revision 1: desired replicas 3] --> B[helm upgrade with replicaCount 2]
    B --> C[Helm Revision 2 is recorded]
    C --> D[Kubernetes Deployment spec.replicas becomes 2]
    D --> E[ReplicaSet scales down one Pod]
    E --> F[Two existing Pods remain running]
```

### Actual verification

```powershell
kubectl get deployment employee-api -n learning
kubectl get pods -n learning
```

**Observed output:** Deployment `READY 2/2`, `UP-TO-DATE 2`, `AVAILABLE 2`; two Employee API Pods were `1/1 Running`. The two Pod names retained the same ReplicaSet prefix `employee-api-677794dbd7-...`, consistent with scale-down rather than a Pod-template rollout. **Note:** In that later screenshot both surviving Pods showed `RESTARTS 1`; that count does not demonstrate the replica-change operation restarted them. Restarts can have other causes.

---

## T003 — “What if I change containerPort instead of replicas?”

**My question:** “If I change the container port, Helm submits it and all Pods restart, correct?”

**Correction:** A change to `spec.template` of a Deployment—such as the container image, declared container port, or normal Pod-template resource settings—triggers a **new Deployment rollout**. With a standard `RollingUpdate`, Kubernetes **gradually replaces** old Pods rather than restarting all at once. A new ReplicaSet is normally created.

However, changing `containerPort: 8000` to `9000` **does not make FastAPI listen on 9000**. The application process must separately be configured to listen there. Otherwise health probes or traffic may fail.

```mermaid
flowchart TD
    A[Old Deployment Pod template: image v16 / port 8000] --> B[Helm upgrade changes Pod template]
    B --> C[Kubernetes creates a new ReplicaSet]
    C --> D[Gradually starts replacement Pods]
    D --> E{New Pods pass readiness checks?}
    E -->|Yes| F[Gradually stops old Pods]
    E -->|No| G[Rollout may stall; inspect probes, events, logs]
    F --> H[Desired new Pods running]
```

| Changed value | Expected Kubernetes behaviour |
|---|---|
| `spec.replicas: 3 → 2` | Scales down a Pod; normally no new Deployment revision/ReplicaSet. |
| Deployment image `v16 → v17` | Pod-template change; creates replacement Pods through rollout. |
| Container `containerPort: 8000 → 9000` | Pod-template change; triggers rollout, **but does not reconfigure FastAPI itself**. |
| Only Kubernetes Service `port: 8000 → 9000` | Changes Service networking; existing application Pods need not be replaced. |
| Normal requests/limits change inside Deployment Pod template | Pod-template change; rolling update normally occurs (cluster features may introduce specialised behaviour). |

This was an explanation, **not an image/port upgrade I actually performed**.

---

## T004 — What exactly is a rollout? What does `rollout status` mean?

### My original confusion

I had seen the word “rollout” earlier in Kubernetes learning, and this command printed success even though we only scaled down:

```powershell
kubectl rollout status deployment/employee-api -n learning
```

**Actual output:**

```text
deployment "employee-api" successfully rolled out
```

### Correct meaning

A **Deployment rollout** is Kubernetes' process of moving a Deployment to a desired **Pod template**, usually by gradually creating replacement Pods after a template change. **`kubectl rollout status` does not start a rollout.** It observes/checks the Deployment's rollout progress and completion.

**My question:** “Does `kubectl rollout status` always return the recent rollout status?”

**Correction:** It checks or watches the **current/latest Deployment rollout**, **not a historical list**. If the desired state is already met, it can print `successfully rolled out`, even though I did not just recreate any Pods. If the rollout is in progress it may watch/wait, and a failed/stalled rollout can report a problem. By default it follows the latest revision if a newer rollout starts while watching; `--revision=N` allows watching a specific Deployment revision.

### Commands that sound similar but mean different things

| Command | Meaning |
|---|---|
| `kubectl rollout status deployment/employee-api -n learning` | Is the Deployment's current/latest rollout complete? |
| `kubectl rollout history deployment/employee-api -n learning` | Which **Deployment Pod-template revisions** are recorded? |
| `kubectl rollout restart deployment/employee-api -n learning` | Intentionally trigger a rolling restart of Pods. **Not executed Day 44.** |
| `helm history employee-api -n learning` | Which **Helm release revisions** are recorded? |

### Why the history numbers differ

I ran:

```powershell
kubectl rollout history deployment/employee-api -n learning
helm history employee-api -n learning
```

**Observed:**

```text
# Kubernetes Deployment history
REVISION  CHANGE-CAUSE
1         <none>

# Helm history at this point
REVISION  STATUS       DESCRIPTION
1         superseded   Install complete
2         deployed     Upgrade complete
```

The Deployment revision remained **1** because the **Pod template hadn't changed**. Helm moved to **revision 2** because a Helm upgrade happened. `CHANGE-CAUSE: <none>` means the Deployment has no recorded change-cause annotation; it does *not* mean there were no scaling/configuration changes.

```mermaid
flowchart TD
    A[Install: Helm revision 1 / Deployment revision 1 / 3 Pods] --> B[Upgrade replicas 3 to 2]
    B --> C[Helm revision 2]
    C --> D[Deployment revision stays 1]
    D --> E[Two ready Pods]
```

**Memory aid:** Helm revision tracks **release operations**; Kubernetes Deployment revision tracks **Pod-template changes**. The counters do not need to match.

---

## T005 — Helm rollback: return to the earlier configuration

### Actual exercise

I ran:

```powershell
helm rollback employee-api 1 -n learning
helm history employee-api -n learning
kubectl get deployment employee-api -n learning
kubectl rollout history deployment/employee-api -n learning
```

**Observed:**

```text
Rollback was a success! Happy Helming!

HELM REVISION  STATUS       DESCRIPTION
1              superseded   Install complete
2              superseded   Upgrade complete
3              deployed     Rollback to 1

# Deployment after rollback
READY  2/3    UP-TO-DATE 3    AVAILABLE 2

# Kubernetes Deployment rollout history
REVISION  CHANGE-CAUSE
1         <none>
```

### An important observation about `2/3`

In the screenshot immediately after rollback, the desired number had become **3**, but only **2 Pods were Ready at that instant**. Kubernetes had not yet finished making the third Pod ready. It would be inaccurate to claim the screenshot proved 3/3 Ready. A later `kubectl get deployment` or `kubectl rollout status` check would be needed to confirm that final readiness.

### How I understand rollback

`helm rollback employee-api 1 -n learning` uses the saved configuration from revision 1 and creates a **new revision 3**. It does **not** turn the old revision 1 into the current revision. Helm history moves forward.

### My follow-up: “What if revision 3 itself is Rollback to 1?”

I asked whether revision 3 merely points back to revision 1. The correction: **Helm records a new release revision with the restored configuration**. It is not a live pointer to revision 1.

Hypothetical example (not executed):

| Revision | How created | Replicas |
|---:|---|---:|
| 1 | Initial install | 3 |
| 2 | Upgrade | 2 |
| 3 | Rollback to 1 | 3 |
| 4 | New upgrade with `--set replicaCount=5` | 5 |
| 5 | Rollback to revision 3 | 3 |

Hypothetical commands:

```powershell
helm upgrade employee-api .\helm\employee-api -n learning --set replicaCount=5
helm rollback employee-api 3 -n learning
```

Here revision **5** restores the configuration saved in revision **3**. Since revision 3 had restored revision 1's configuration, the replica count becomes **3**. Revision 5 is still a new record.

```mermaid
flowchart TD
    A[Revision 1: 3 Pods] --> B[Revision 2: 2 Pods]
    B --> C[Revision 3: rollback to 1, 3 Pods]
    C --> D[Revision 4: upgrade to 5 Pods - hypothetical]
    D --> E[Revision 5: rollback to 3, 3 Pods - hypothetical]
    A -. config copied .-> C
    C -. config copied .-> E
```

**My own final explanation:** “It copies configuration and stores it with a new revision.” That is the central point I want to remember.

---

## T006 — Uninstall: what gets removed?

I asked: “If I delete Helm, what happens to the Deployment, Service, Pods and ServiceAccount it created?”

The current command is:

```powershell
helm uninstall employee-api -n learning
```

**I did not run it in Day 44**; we intentionally kept the working Helm release for future learning.

**Expected ordinary result:** Helm removes the installed release and the **resources owned by that release**. For our Chart, it normally deletes the `Deployment`, `Service`, and `ServiceAccount` in `learning`; Kubernetes then terminates Pods owned by the Deployment via its controllers. The namespace `learning` was created separately and remains; the original Employee API resources in `default` remain; the local Chart in Git remains.

There are exceptions, for example resources explicitly annotated with Helm keep policies and some persistent-storage lifecycle behaviours. I should not assume every PVC or external object will disappear merely because the release is uninstalled.

```mermaid
flowchart TD
    A[helm uninstall employee-api -n learning - NOT EXECUTED] --> B[Delete Helm release-managed resources]
    B --> C[Deployment deleted]
    B --> D[Service deleted]
    B --> E[ServiceAccount deleted]
    C --> F[ReplicaSet and Pods cleaned up by Kubernetes]
    B --> G[learning namespace remains]
    B --> H[Original default namespace Employee API remains]
```

**Additional clarification:** Helm's manifest has resource definitions for `Deployment`, `Service` and `ServiceAccount`, **not three separately created Pod manifests**. Helm manages the Deployment resource; the Kubernetes Deployment controller manages a ReplicaSet, and the ReplicaSet manages Pods.

---

## T007 — What does `helm get manifest` show?

### Actual exercise

```powershell
helm get manifest employee-api -n learning
```

I viewed the saved rendered YAML for the active release. The output contained, in this order:

1. **`kind: ServiceAccount`** — `name: employee-api`, `automountServiceAccountToken: false`.
2. **`kind: Service`** — `type: ClusterIP`, `port: 8000`, `targetPort: http`, `protocol: TCP`, labels/selector for this Helm release.
3. **`kind: Deployment`** — `name: employee-api`, desired `replicas: 3`, container `employee-api:v16`, named port `http` mapped to `8000`, liveness/readiness HTTP `/health`, CPU limits `500m`, memory limits `256Mi`, requests `100m` and `128Mi`.

**Actual screenshot limitation:** The screenshots show these three resource kinds and their relevant settings. They do not prove that three Pods were all Ready after the rollback.

### Commands comparison

| Command | What it displays | Is it live cluster state? |
|---|---|---|
| `helm template employee-api .\helm\employee-api` | Fresh YAML rendered from **my local Chart and the values I supply now**. | No; doesn't deploy. |
| `helm get manifest employee-api -n learning` | The rendered manifest **saved with the installed release revision**. | No; saved Helm record. |
| `kubectl get deployment employee-api -n learning -o yaml` | The **actual Deployment object** currently stored in Kubernetes. | Yes. |

The saved Helm manifest does not automatically change just because someone changes a live resource directly with `kubectl`. Likewise, editing local files alone does not update the installed release.

---

## T008 — My explanation of Helm Chart → Kubernetes, and the two corrections

### How I first described it

> **Helm Chart — Local files:** `Chart.yaml` + `values.yaml` + `templates/`. We have them locally.  
> **Helm renders Kubernetes YAML:** It generates YAML using the Chart, values and templates and saves it in the Helm revision.  
> **Kubernetes resources:** Kubernetes detects the changes and applies them, creating Deployment, Service and ServiceAccount.

### What was right, and what I corrected

1. **Right:** Our Chart files are maintained locally and can be version-controlled in Git.
2. **Clarification:** Helm renders the templates into normal Kubernetes resource definitions; during install/upgrade it stores the rendered result in the **Helm release record**. This doesn't necessarily mean `.yaml` files are written to a physical cluster folder.
3. **Correction:** Kubernetes does **not** spontaneously detect local Helm Chart edits. **Helm sends** the resource definitions to the **Kubernetes API Server**. Kubernetes then creates/updates stored resources and its controllers reconcile actual state.

```mermaid
flowchart TD
    A[Local Helm Chart: Chart.yaml + values.yaml + templates/] --> B[helm install / helm upgrade]
    B --> C[Helm renders Kubernetes YAML definitions]
    C --> D[Helm submits definitions to Kubernetes API Server]
    D --> E[Kubernetes creates or updates Deployment / Service / ServiceAccount]
    E --> F[Deployment controller / ReplicaSet reconcile Pods]
    C --> G[Helm release record saved in cluster]
    G --> H[Revision history and saved rendered manifest]
```

**My memory sentence:** Helm **prepares and submits** Kubernetes configuration; Kubernetes **stores and manages** the actual resources; Helm **records the release revision**.

---

## T009 — What are a manifest and a rendered manifest?

I asked: “You mean those Kubernetes YAML files are saved in the cluster? Is the manifest the data of YAML?”

### Manifest

A **Kubernetes manifest** is a **Kubernetes resource definition**; it can be represented in YAML (or JSON). It is not an extra Kubernetes resource type.

Example:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: employee-api
spec:
  replicas: 3
```

### Helm template versus rendered manifest

**Template** — Contains Helm expressions, which Kubernetes cannot directly interpret:

```yaml
spec:
  replicas: {{ .Values.replicaCount }}
```

**Values** — The configured input:

```yaml
replicaCount: 3
```

**Rendered manifest** — What Helm produces after replacing template expressions:

```yaml
spec:
  replicas: 3
```

A real rendered manifest contains full Kubernetes resource definitions, not only this small snippet.

```mermaid
flowchart TD
    A[Helm template: replicas using .Values.replicaCount] --> C[Helm renderer]
    B[values.yaml: replicaCount equals 3] --> C
    C --> D[Rendered Kubernetes manifest: replicas equals 3]
```

### Are the generated definitions actually stored in the cluster?

**Yes, in two different forms/roles:**

- Kubernetes stores the **actual resource objects**—for example a Deployment and Service—in its cluster data store.
- Helm saves the **release record**, including its rendered manifest and release information, in Kubernetes. With Helm's normal default storage driver, this is stored as Kubernetes **Secrets** in the release namespace (not as individual physical `.yaml` files in a cluster directory).

A saved Helm release record can also contain Chart/values/revision/status information. It is not the same thing as the actual live resource objects.

```mermaid
flowchart TD
    A[Local Chart + values + templates] --> B[Helm renders templates]
    B --> C[Rendered Kubernetes manifests]
    C --> D[Send to Kubernetes API]
    D --> E[Live Kubernetes resource objects]
    C --> F[Save as part of Helm release record in cluster]
    F --> G[Release revision, metadata, values, rendered manifest]
```

### Vocabulary I want to keep separate

| Term | Easy meaning |
|---|---|
| Chart | Reusable package of Helm metadata, values, templates and optional extra files. |
| Template | Kubernetes YAML blueprint containing Helm expressions. |
| Values | Configuration inputs that fill the Helm expressions. |
| Manifest | Kubernetes resource definition, usually YAML. |
| Rendered manifest | Manifest produced after Helm resolves the template expressions. |
| Release | A Helm-managed installation of a Chart. |
| Release revision | A recorded Helm install, upgrade or rollback state. |
| Live Kubernetes resource | The actual Deployment/Service/etc currently held in Kubernetes. |

---

## T010 — Final state, practical audit and precautions

### Actions I actually performed

| Exercise | Command(s) | Verified outcome |
|---|---|---|
| Baseline history | `helm history employee-api -n learning` | One installed revision (1). |
| Upgrade | `helm upgrade employee-api .\helm\employee-api -n learning --set replicaCount=2` | Helm revision 2, deployed. |
| Inspect workload | `kubectl get deployment ...`; `kubectl get pods ...` | 2/2 ready; two running Pods. |
| Check status | `kubectl rollout status deployment/employee-api -n learning` | “successfully rolled out” at that time. |
| Compare histories | `kubectl rollout history ...`; `helm history ...` | Deployment revision 1 vs Helm revisions 1 and 2. |
| Rollback | `helm rollback employee-api 1 -n learning` | Helm revision 3, deployed, rollback to 1. |
| Immediate post-rollback check | `kubectl get deployment ...` | Desired 3, but screenshot displayed 2/3 Ready at that moment. |
| Post-rollback Deployment history | `kubectl rollout history ...` | Still Deployment revision 1. |
| Inspect release manifest | `helm get manifest employee-api -n learning` | ServiceAccount, Service and Deployment saved configurations. |

### Explained but **not** implemented

- Hypothetical upgrade to **5 replicas** and rollback to revision **3**, creating revision **5**.
- Upgrading an image or container port to create a Pod-template rolling update.
- `helm uninstall employee-api -n learning` and the cleanup it would perform.
- A CI/CD production deployment using reviewed environment values files.

### Remaining verification caveat

The last observed Deployment state after rollback was **2/3 Ready** while the third replica was being restored. I did **not** capture a later screenshot showing 3/3, so I will not claim this was verified. The Helm manifest confirmed desired `replicas: 3`, not actual readiness.

### Quick revision — 10 things I should be able to answer

1. Why does Helm upgrade create revision 2 even if only replicas changed?
2. Why can Kubernetes Deployment rollout history remain at revision 1?
3. What exactly does `kubectl rollout status` check?
4. What causes a Deployment's Pods to be gradually replaced?
5. Why shouldn't I change `containerPort` alone and expect FastAPI to listen on the new port?
6. Why does `helm rollback ... 1` create a **new** revision 3?
7. Can a rollback-created revision be used as a future rollback target? **Yes: it contains a saved configuration.**
8. What is removed by `helm uninstall`, and what remains?
9. What is a **rendered manifest**, and how does it differ from a template?
10. How do `helm template`, `helm get manifest` and `kubectl get -o yaml` differ?

---

## Screenshot-to-topic audit (originals are in the Excel workbook)

| Screenshot filename | Discussion documented |
|---|---|
| `image(20261212-083212).png` | T001 — Initial Helm revision 1 history. |
| `image(20261212-083550).png` | T002 — Helm upgrade to revision 2 using replica override. |
| `image(20261212-084645).png` | T002/T004 — Two Pods, 2/2 Deployment, restarts shown. |
| `image(20261212-084715).png` | T004 — `kubectl rollout status` success. |
| `image(20261212-085931).png` | T004 — Deployment history revision 1 versus Helm history 1 and 2. |
| `image(20261212-090219).png` | T005 — Rollback to revision 1 creates Helm revision 3; immediate readiness 2/3. |
| `image(20261212-091525).png` | T007 — Helm manifest ServiceAccount with automount false. |
| `image(20261212-091537).png` | T007 — Saved Service manifest and Deployment beginning. |
| `image(20261212-091552).png` | T007 — Saved Deployment replicas, labels, ports and health checks. |
| `image(20261212-091607).png` | T007 — Saved Deployment CPU/memory settings. |

**Coverage note:** Concepts T003, T006, T008 and T009 were taught in discussion and are recorded in this Markdown, but no separate terminal screenshots exist for those hypothetical or conceptual explanations. The Excel workbook indexes the ten original Day 44 screenshots without inventing replacements.
