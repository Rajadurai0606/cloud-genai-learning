# Day 42 — Kubernetes Namespaces & RBAC (Role-Based Access Control)

**Learning project:** `cloud-genai-learning / 01-python-fastapi`  
**Environment:** Windows PowerShell, Docker Desktop Kubernetes (`docker-desktop`)  
**Status:** Completed, 6 December 2026  
**Documentation format:** My own learning notes, including my original confusions, how they were clarified, practical commands and verified results. Original screenshots are embedded **only in the companion Excel workbook**, not in this Markdown file.

---

## My Day 42 learning objective

I wanted to understand how resources are organised within one Kubernetes cluster and how Kubernetes decides whether an identity is allowed to read, create, update or delete resources. I already knew how to create Deployments, Pods, Services and Traefik Ingress, but RBAC introduced the questions **who am I, what may I do, and where may I do it?**

**Topics:** T001 Namespaces; T002 creating a namespace and resource scope; T003 RBAC basics; T004 ServiceAccount + Role + RoleBinding; T005 Role versus ClusterRole; T006 built-in ClusterRole `view` + RoleBinding; T007 custom ClusterRole + ClusterRoleBinding; T008 cleanup; T009 my final doubt about overlapping permissions and the meaning of *additive*. T009 was discussed after the practical cleanup; it does not introduce a new deployment.

## T001 — What is a namespace? (with my Day 41 connection)

A **Namespace** is a logical way to group namespaced Kubernetes resources inside **one** cluster. A namespace isn't a second cluster and doesn't by itself block all network traffic. I had already met namespaces in Day 41:

- Employee API Deployment, Pods and `employee-api-service` use `default`.
- The Helm-installed Traefik Deployment, Pod and Service use `traefik`.
- Kubernetes components often use `kube-system`.
- We created our own `learning` namespace for RBAC exercises.

```mermaid
flowchart TD
  K[Docker Desktop Kubernetes cluster] --> D[Namespace: default]
  K --> L[Namespace: learning]
  K --> T[Namespace: traefik]
  D --> DA[Employee API Deployment / Pods / Service]
  L --> LB[RBAC learning exercises]
  T --> TR[Traefik Deployment / Pod / Service]
```

Our first quiz: **If I create `learning`, will `kubectl get pods -n learning` show existing Employee API Pods?** I answered **No** correctly, because those Pods belong to `default`, even though the namespaces share the same cluster.

**Commands and meaning:**

```powershell
kubectl config current-context      # Confirm the cluster/context, normally docker-desktop
kubectl get namespaces              # List namespaces (the shorthand is 'ns')
kubectl get pods                     # Pods in the current namespace (usually default)
kubectl get pods -n default          # Explicitly list Pods in default
kubectl get pods -n traefik          # Pods in traefik
```

`-n` means `--namespace`. The current namespace can be changed in kubeconfig, so an unqualified `kubectl get pods` is **not guaranteed** always to mean `default`.

## T002 — Creating the learning namespace, what belongs to a namespace?

I ran:

```powershell
kubectl create namespace learning
# namespace/learning created
kubectl get namespaces
kubectl get pods -n learning
# No resources found in learning namespace.
kubectl get pods -n default
# Three employee-api Pods, each Running / Ready 1/1
```

**Actual observation:** Namespace `learning` was active and empty. Namespace `default` still contained three Employee API Pods. In my screenshot the Employee API Pods showed a restart count of 10; this was observed but wasn't investigated during RBAC learning. I should not infer the reason for those restarts from that snapshot.

### Namespaced versus cluster-scoped resources — a confusion that became important later

**Namespaced resources** belong to a particular namespace: Pods, Deployments, Services, ConfigMaps, Secrets, Roles, RoleBindings and ServiceAccounts. A Pod named `employee-api` in one namespace and a Pod with the same name in another namespace are different namespace-qualified objects.

**Cluster-scoped resources** exist at the **cluster level**, outside any namespace: Nodes, Namespaces themselves, IngressClasses, ClusterRoles, ClusterRoleBindings and PersistentVolumes. Cluster-scoped means *where the resource lives*, not *that it has unrestricted permissions*.

### My visual reminder — what is inside a namespace and what belongs to the whole cluster?

This is the explanation that helped me understand **cluster-scoped resources**. In the *same* Docker Desktop Kubernetes cluster, `default`, `learning` and `traefik` are separate namespaces. Their Pods and Services belong to those namespaces. But Nodes, Namespace objects, IngressClasses and ClusterRoles exist **outside the individual namespaces**, at the cluster level.

```mermaid
flowchart TB
    CLUSTER["Docker Desktop Kubernetes Cluster"]
    CLUSTER --> DEFAULT["Namespace: default<br/>Employee API Pods and Services"]
    CLUSTER --> LEARNING["Namespace: learning<br/>ServiceAccount, Roles and RoleBindings"]
    CLUSTER --> TRAEFIK["Namespace: traefik<br/>Traefik Pod and Service"]
    CLUSTER --> SCOPE["Cluster-scoped resources<br/>Nodes · Namespaces · IngressClasses · ClusterRoles"]
```

**The key difference I should remember:** A Pod is namespaced, but a Node is not. A Traefik Pod belongs to `traefik`, while the Traefik **IngressClass** is cluster-scoped. The `learning` Namespace object itself is cluster-scoped, even though the resources *inside* `learning` are namespaced.

**Cluster-scoped does not mean full access.** It only tells me where the Kubernetes resource is defined. RBAC permissions are a separate question.

My practical examples:

```powershell
kubectl get pods -n learning     # A namespaced resource: specify which namespace
kubectl get nodes                # Cluster-scoped: no namespace needed
kubectl get ingressclass         # Cluster-scoped: the Traefik IngressClass from Day 41
kubectl get clusterroles         # Cluster-scoped
kubectl get clusterrolebindings  # Cluster-scoped
```

A namespace is primarily organisation and API resource scope. It is **not a complete security isolation boundary**. RBAC concerns Kubernetes API authorisation; network restrictions are a separate concern (e.g. NetworkPolicies).

## T003 — RBAC from basics: Who? What? Where?

**RBAC = Role-Based Access Control.** It defines what authenticated Kubernetes identities are allowed to do through the **Kubernetes API**. Example: Developer A may list Pods but not delete them; Developer B may have broader permissions. This is about Kubernetes control-plane actions, **not** authorising HTTP endpoints such as Employee API `/docs`.

| Resource | Meaning | Scope / key point |
|---|---|---|
| `Role` | Defines permissions such as read Pods | Belongs to one namespace |
| `RoleBinding` | Assigns a Role or ClusterRole to an identity | Grants permissions within the RoleBinding's namespace |
| `ClusterRole` | Defines permissions usable cluster-wide or reusable in namespaces | Cluster-scoped definition; **does not grant anything alone** |
| `ClusterRoleBinding` | Assigns a ClusterRole to an identity | Grants its matching permissions across the cluster |
| `ServiceAccount` | Kubernetes identity typically used by a Pod | ServiceAccount itself is namespaced |

### Easy way to remember — Who am I? What can I do? Who gives it? Where?

This is the simplest explanation I want to remember when I revisit RBAC:

> **Think of it this way:**
> - **Role:** What actions are allowed?
> - **RoleBinding:** Who receives those permissions?
> - **Namespace:** Where do those permissions apply?

Including the identity itself, my full memory aid is:

| My question | Kubernetes concept | Our Day 42 example |
|---|---|---|
| **Who am I?** | **ServiceAccount** | `learning-reader` |
| **What actions are permitted?** | **Role** | `pod-reader` allows `get`, `list`, `watch` on Pods |
| **Who receives those permissions?** | **RoleBinding** | `pod-reader-binding` grants the Role to `learning-reader` |
| **Where do those permissions apply?** | **Namespace** | The RoleBinding is in `learning`, so its grant applies there |

**Important detail:** The RoleBinding both identifies the recipient (`subjects`) and establishes the namespace scope (`metadata.namespace`). A ServiceAccount's own namespace only tells Kubernetes where that identity exists; it doesn't automatically limit every permission that identity may receive. Later in T005–T007 I revisit the same memory aid for **ClusterRole** and **ClusterRoleBinding**.

My quiz: **Does creating a Role automatically give it to everybody?** I answered **No**. A Role is just a set of permission rules. A RoleBinding must connect it to an identity. An existing binding is not a restriction on other bindings.

```mermaid
flowchart LR
 SA[WHO? ServiceAccount learning-reader] --> B[RoleBinding]
 B --> R[WHAT? Role pod-reader]
 R --> V[get / list / watch Pods]
 B --> N[WHERE? learning namespace]
```

### Clarifying what `workload` means and why ServiceAccounts came up

This was one of my important confusions: I already knew **a workload is an application or task Kubernetes runs**, so saying *"a ServiceAccount is an identity for workloads"* sounded vague.

A clearer explanation is: **A Pod normally has a ServiceAccount identity that it can use if an application inside that Pod needs to call the Kubernetes API.** The workload itself isn't a person, and the ServiceAccount isn't a separate application. A Pod is the execution environment, and the ServiceAccount is a Kubernetes API identity associated with the Pod.

Our existing Employee API receives HTTP traffic through a Service/Traefik; that alone **does not require it to call the Kubernetes API**. If we added code inside Employee API to ask Kubernetes to list Pods, it would need Kubernetes API access and appropriate RBAC permissions. This was only a hypothetical illustration; we did **not** add such code. Pods normally use the `default` ServiceAccount in their namespace unless configured otherwise, but that does not mean they automatically have broad API permissions.

```mermaid
flowchart TD
 W[Workload: Employee API application] --> P[Runs in Employee API Pod]
 P -. hypothetical Kubernetes API call .-> SA[ServiceAccount identity]
 SA --> API[Kubernetes API Server]
 API --> RBAC{Authorisation: applicable RBAC permissions?}
 RBAC -->|Allowed| OK[Return requested Kubernetes data]
 RBAC -->|Not granted| NO[Forbidden]
```

**My memorable definitions:** Workload = application or task; Pod = runs the containers; ServiceAccount = API identity a Pod can use; Role = permissions; RoleBinding = who gets them and where.

## T004 — Create `learning-reader`, a `pod-reader` Role and a RoleBinding

### Step 1. Create the ServiceAccount

```powershell
kubectl create serviceaccount learning-reader -n learning
# serviceaccount/learning-reader created
```

The ServiceAccount now exists in `learning`; by itself, it is **not** permission to list Pods.

### Step 2. My saved file `k8s/pod-reader-role.yaml`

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

```powershell
kubectl apply -f .\k8s\pod-reader-role.yaml
# role.rbac.authorization.k8s.io/pod-reader created
```

The `verbs` explain which operations this Role **grants**. `get` = retrieve an individual object; `list` = retrieve a collection; `watch` = subscribe to updates. **No `delete` verb** means this Role grants no delete permission. It is **not an explicit deny** of delete if another applicable binding grants it.

### My confusion: Why is `apiGroups: [""]` empty?

Kubernetes resources belong to API groups. The **core API group** is represented by the empty string `""` in RBAC, and Pods/Services/ConfigMaps belong to it. It is **not** "any API group" and it wasn't left blank by mistake.

- Pod YAML: `apiVersion: v1` → group = core (`""`), version = `v1`.
- Deployment YAML: `apiVersion: apps/v1` → group = `apps`, version = `v1`.
- Ingress: `networking.k8s.io/v1` → group = `networking.k8s.io`.
- RBAC Role: `rbac.authorization.k8s.io/v1` → group = `rbac.authorization.k8s.io`.

If the Role were about Deployments, a suitable rule would be:

```yaml
rules:
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "list", "watch"]
```

| Resource | RBAC `apiGroups` |
|---|---|
| Pods, Services, ConfigMaps | `[""]` |
| Deployments | `["apps"]` |
| Ingress | `["networking.k8s.io"]` |
| Roles | `["rbac.authorization.k8s.io"]` |

### Step 3. My saved file `k8s/pod-reader-binding.yaml`

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: pod-reader-binding
  namespace: learning
subjects:
  - kind: ServiceAccount
    name: learning-reader
    namespace: learning
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

```powershell
kubectl apply -f .\k8s\pod-reader-binding.yaml
# rolebinding.rbac.authorization.k8s.io/pod-reader-binding created
```

`subjects` = who receives access (`learning-reader` SA); `roleRef` = the permissions definition (`pod-reader` Role); **RoleBinding `metadata.namespace: learning`** = the namespace in which this grant applies.

### Step 4. Test with `kubectl auth can-i` — my confusion about every argument

```powershell
kubectl auth can-i list pods -n learning --as=system:serviceaccount:learning:learning-reader
# yes
kubectl auth can-i delete pods -n learning --as=system:serviceaccount:learning:learning-reader
# no
kubectl auth can-i list pods -n default --as=system:serviceaccount:learning:learning-reader
# no
```

Breakdown of the first command:

| Part | Meaning |
|---|---|
| `kubectl` | CLI talking to Kubernetes API |
| `auth` | Auth-related commands |
| `can-i` | Ask whether the action would be authorised; **does not execute that action** |
| `list` | Verb being checked |
| `pods` | Resource being checked |
| `-n learning` | **Target namespace** of the requested operation |
| `--as=` | Impersonate an identity for the authorisation check; my own kubectl credentials must be allowed to impersonate |
| `system:serviceaccount:learning:learning-reader` | Exact Kubernetes username of this ServiceAccount |

The ServiceAccount username is formatted:

```text
system:serviceaccount:<serviceaccount-namespace>:<serviceaccount-name>
                    learning                     learning-reader
```

**Two different namespace concepts:** `--as=system:serviceaccount:learning:learning-reader` says **who** I am pretending to be (SA lives in `learning`), whereas `-n default` or `-n learning` says **where I want to perform the action**. The same ServiceAccount could receive permissions in a different namespace if an appropriate binding were created there.

The checks returned `yes` for listing Pods in `learning`, `no` for deleting Pods in `learning`, and `no` for listing Pods in `default`. These were verified in my PowerShell screenshot.

```mermaid
flowchart TD
 C[kubectl auth can-i list pods -n learning --as=...] --> API[Kubernetes API Server]
 API --> WHO[Identify the impersonated learning-reader SA]
 WHO --> B[Find applicable role bindings]
 B --> R[pod-reader Role grants get/list/watch pods]
 R --> Q{Does rule grant list pods in learning?}
 Q -->|yes| Y[Return yes]
 Q -->|not granted| N[Return no]
```

## T005 — Role vs ClusterRole; RoleBinding vs ClusterRoleBinding

My quiz: **If a ClusterRole is used through a RoleBinding in `learning`, can it list Pods in `default`?** I answered **No** correctly. A ClusterRole is a **cluster-scoped definition**, but a **RoleBinding limits the effective grant to its namespace**.

| Combination | What it grants |
|---|---|
| `Role` + `RoleBinding` in `learning` | Applicable namespaced permissions in `learning` |
| `ClusterRole` + `RoleBinding` in `learning` | Applicable namespaced permissions in `learning` only |
| `ClusterRole` + `ClusterRoleBinding` | Permissions across the cluster for all matching namespaces; applicable cluster-scoped rules too |

**Across the cluster** was another doubt: it means **all namespaces in one Kubernetes cluster**, not multiple clusters. For cluster-scoped resources such as Nodes, there is no namespace at all. If a ClusterRole grants `list nodes`, that needs a ClusterRoleBinding for an effective cluster-level grant; a namespaced RoleBinding does not give node-level access.

**Important correction:** A ClusterRole does **not** automatically mean more permissions or more resource types than a Role. It could define only `get/list/watch` on Pods, just like our namespaced `pod-reader`. The built-in `view` ClusterRole happens to define many permissions because of its contents, not merely because it is a ClusterRole.

My read-only inspection commands and observations:

```powershell
kubectl get clusterroles
kubectl get clusterrolebindings
kubectl describe clusterrole view
```

My screenshot showed multiple existing ClusterRoles/ClusterRoleBindings, including many system-managed entries. I did not modify these. The `view` ClusterRole showed resource rows such as `configmaps`, `endpoints`, `events`, `pods`, and others with `[get list watch]`. It generally does not grant Secret reads. Some cluster-scoped resource entries in a ClusterRole may be ineffective through a namespace-limited RoleBinding.

## T006 — Built-in `view` ClusterRole + RoleBinding in `learning`

First I tested:

```powershell
kubectl auth can-i list deployments -n learning --as=system:serviceaccount:learning:learning-reader
# no
```

This made sense: my original `pod-reader` Role only covers Pods, not Deployments (`apps` API group).

Then I ran:

```powershell
kubectl create rolebinding learning-view-binding --clusterrole=view --serviceaccount=learning:learning-reader -n learning
# rolebinding.rbac.authorization.k8s.io/learning-view-binding created
```

**My own explanation, confirmed:** The existing ClusterRole is `kind: ClusterRole`, `metadata.name: view`. Its rules include multiple resources, often with `get/list/watch`. Our `pod-reader` is `kind: Role`, `metadata.name: pod-reader`, with only `resources: ["pods"]`. We used a **RoleBinding**, not ClusterRoleBinding, so the `view` rights granted through this new binding are effective in **`learning` only**.

Command breakdown:

| Fragment | Meaning |
|---|---|
| `kubectl create rolebinding` | Create a namespace-scoped binding |
| `learning-view-binding` | Binding name |
| `--clusterrole=view` | Use the **existing** cluster-scoped permission definition named `view` |
| `--serviceaccount=learning:learning-reader` | Assign to SA `learning-reader`, which lives in namespace `learning` |
| `-n learning` | Put the RoleBinding in `learning`; grant its namespaced permissions there |

```mermaid
flowchart LR
 SA[ServiceAccount: learning-reader] --> B[RoleBinding: learning-view-binding in learning]
 B --> R[ClusterRole: view]
 R --> V[read Pods / Deployments / ConfigMaps / etc.]
 B --> N[Effective grant: learning only]
```

**Before and after:**

| Check as `learning-reader` | Before binding | After binding |
|---|---|---|
| `list pods` in learning | yes | yes |
| `list deployments` in learning | **no** | **yes** (observed) |
| `list deployments` in default | no | expected no unless another grant (not shown as a fresh test in T006 screenshot) |
| `delete deployments` in learning | no | **no** (observed) |

My screenshot confirmed the new RoleBinding created; `list deployments -n learning` returned **yes**; `delete deployments -n learning` returned **no**. The `pod-reader-binding` wasn't replaced — the grants combine.

## T007 — Custom ClusterRole + ClusterRoleBinding (saved YAML for Git)

I asked to create both resources **using YAML rather than imperative kubectl create**, so I could commit the definitions to my learning repository and revisit them. We used our existing `learning-reader` ServiceAccount.

**Before this exercise**, the ServiceAccount couldn't list Pods in `default` based on the previous check. We wanted it to read Pods in `default`, `learning` and `traefik` without gaining delete permission.

### `k8s/global-pod-reader-role.yaml`

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: global-pod-reader

rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
```

This ClusterRole has **no** `metadata.namespace` because ClusterRole is cluster-scoped. It only defines rules; without a binding it grants no rights.

### `k8s/global-pod-reader-binding.yaml`

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: global-pod-reader-binding

subjects:
  - kind: ServiceAccount
    name: learning-reader
    namespace: learning

roleRef:
  kind: ClusterRole
  name: global-pod-reader
  apiGroup: rbac.authorization.k8s.io
```

My important clarification: the `namespace: learning` **inside `subjects`** identifies where `learning-reader` exists. It **does not limit the ClusterRoleBinding to that namespace**. A ClusterRoleBinding itself has no namespace.

```powershell
kubectl apply -f .\k8s\global-pod-reader-role.yaml
# clusterrole.rbac.authorization.k8s.io/global-pod-reader created
kubectl apply -f .\k8s\global-pod-reader-binding.yaml
# clusterrolebinding.rbac.authorization.k8s.io/global-pod-reader-binding created

kubectl auth can-i list pods -n default --as=system:serviceaccount:learning:learning-reader
# yes
kubectl auth can-i list pods -n traefik --as=system:serviceaccount:learning:learning-reader
# yes
kubectl auth can-i delete pods -n default --as=system:serviceaccount:learning:learning-reader
# no
```

All three actual results matched the plan. The cluster-wide grant gave **Pod read**, **not delete**.

```mermaid
flowchart TD
 SA[SA learning-reader in learning] --> B[ClusterRoleBinding global-pod-reader-binding]
 B --> R[ClusterRole global-pod-reader]
 R --> RULE[Pods: get, list, watch]
 RULE --> D[default namespace]
 RULE --> L[learning namespace]
 RULE --> T[traefik namespace]
```

### Three bindings coexisted at this point

| Binding | Role referenced | Grant |
|---|---|---|
| `pod-reader-binding` | Namespaced `Role/pod-reader` | Pod reads in `learning` |
| `learning-view-binding` | Built-in `ClusterRole/view` | Reads of supported namespaced resources in `learning` |
| `global-pod-reader-binding` | Custom `ClusterRole/global-pod-reader` | Pod reads in all namespaces |

Kubernetes did not choose one binding over another. **Applicable grants accumulate.**

## T008 — Cleanup of temporary cluster-wide privilege

To avoid leaving unnecessary privileges in the local cluster, I deleted only the temporary **ClusterRoleBinding**:

```powershell
kubectl delete clusterrolebinding global-pod-reader-binding
# clusterrolebinding.rbac.authorization.k8s.io "global-pod-reader-binding" deleted
kubectl auth can-i list pods -n default --as=system:serviceaccount:learning:learning-reader
# no
kubectl auth can-i list deployments -n learning --as=system:serviceaccount:learning:learning-reader
# yes
```

**Observed and verified:** cluster-wide Pod listing in `default` changed to **no**, while namespace-level Deployment listing in `learning` remained **yes**. That proves revoking one grant does not remove different grants from other bindings.

The custom `ClusterRole/global-pod-reader` remains as a defined (non-granting) resource; only its binding was deleted. Both YAML files stay in Git for learning. **Caution:** If I re-apply `global-pod-reader-binding.yaml` later, I will grant cluster-wide Pod-read access again.

## T009 — My last confusion: “Contradictory” bindings and additive permissions

I asked: *What if `pod-reader` doesn't grant delete, but a different ClusterRoleBinding refers to `global-pod-delete`? Which permission wins?* I guessed the cluster-wide grant would apply. That was **correct**, but my key confusion was the meaning of **"additive"**.

**Additive means that all applicable allowed permissions are combined.** Kubernetes standard RBAC is **allow-only**: omitting a verb from one Role doesn't create an explicit deny against a different Role that grants it.

**This was a hypothetical discussion; we did NOT create a global Pod-delete ClusterRole or ClusterRoleBinding.**

```yaml
# Hypothetical namespaced Role rule:
resources: ["pods"]
verbs: ["get", "list", "watch"]

# Hypothetical, separate cluster-wide ClusterRole rule:
resources: ["pods"]
verbs: ["delete"]
```

If both are granted to the same SA (the first via a RoleBinding in `learning`, second via ClusterRoleBinding), then:

| Requested operation | Grant from local reader | Grant from global deleter | Effective result |
|---|---|---|---|
| List Pods in `learning` | Yes | No additional grant | **Allowed** |
| Delete Pods in `learning` | No grant | Yes | **Allowed** |
| Delete Pods in `default` | No grant | Yes | **Allowed** |
| List Pods in `default` | No grant | No grant | **Not allowed** (assuming no other bindings) |

```mermaid
flowchart TD
 SA[learning-reader asks: delete Pod in default] --> RBAC[Kubernetes RBAC evaluates applicable bindings]
 RBAC --> LOCAL[RoleBinding pod-reader in learning: does not grant delete]
 RBAC --> GLOBAL[Hypothetical ClusterRoleBinding global-pod-delete: grants delete pods cluster-wide]
 LOCAL --> COMBINE[Combine grants; absence of grant is NOT denial]
 GLOBAL --> COMBINE
 COMBINE --> YES[Allowed by the global grant]
```

My simple memory aid: **Permission card A grants READ; permission card B grants DELETE; holding both grants READ + DELETE.** One card does not cancel the other. This is why granting `delete` through a ClusterRoleBinding must be done carefully.

The cleanup in T008 is another proof of additive permissions in reverse: remove the global reader binding and its permissions disappear; the separate namespace `view` grant stays.

## End-of-day quick revision: what I should remember in six months

**RBAC memory aid:** ServiceAccount = **Who am I?** Role = **What actions are permitted?** RoleBinding = **Who receives those permissions?** Namespace = **Where do those permissions apply?** (For a ClusterRoleBinding, permissions can apply across the cluster rather than only one namespace.)

1. **Namespace** = logical group inside one cluster, not a second cluster or automatic network firewall.
2. **Cluster-scoped resource** = exists outside any namespace (Node, Namespace, IngressClass, ClusterRole, ClusterRoleBinding); scope doesn't mean unlimited authority.
3. **Workload / Pod / ServiceAccount** = application/task / runs containers / identity Pod may use for Kubernetes API calls.
4. **Core API group** in RBAC is `apiGroups: [""]`, not "all groups".
5. **Role** = permission rules in one namespace; **ClusterRole** = cluster-scoped rules, optionally reusable in namespaces.
6. **RoleBinding** = grants Role/ClusterRole permissions **within its own namespace**; **ClusterRoleBinding** = cluster-wide grant of matching ClusterRole rules.
7. **`subjects.namespace` in ClusterRoleBinding** = where the ServiceAccount lives, **not** an access restriction.
8. **`kubectl auth can-i`** = permission check only; `--as` = impersonate identity; `-n` = target namespace.
9. **Additive** = grants combine across all applicable bindings; a missing verb isn't a deny.
10. **Least privilege** = grant only necessary verbs/resources/scope, and remove temporary broad bindings after testing.

### Real-world-shaped but generic examples (no production identifiers)

- A namespace-local development application might only need a `RoleBinding` to a read-only ClusterRole in its namespace.
- A generic observability agent that lists Pods in all namespaces might require a carefully limited ClusterRole + ClusterRoleBinding.
- Merely running a normal web API inside Kubernetes does **not** mean it needs to query the Kubernetes API.

## Commands inventory: what I actually executed vs hypothetical examples

**Executed and observed:** `kubectl create namespace learning`, `kubectl get namespaces`, `kubectl get pods -n learning`, `kubectl get pods -n default`, `kubectl create serviceaccount learning-reader -n learning`, `kubectl apply -f .\k8s\pod-reader-role.yaml`, `kubectl apply -f .\k8s\pod-reader-binding.yaml`, `kubectl auth can-i ...` (Pod checks), `kubectl get clusterroles`, `kubectl get clusterrolebindings`, `kubectl describe clusterrole view`, `kubectl auth can-i list deployments ...` (before = no), `kubectl create rolebinding learning-view-binding --clusterrole=view --serviceaccount=learning:learning-reader -n learning`, `kubectl auth can-i list deployments ...` (after = yes), `kubectl auth can-i delete deployments ...` (no), `kubectl apply -f .\k8s\global-pod-reader-role.yaml`, `kubectl apply -f .\k8s\global-pod-reader-binding.yaml`, global Pod read permission tests (`yes`, `yes`, `no`), `kubectl delete clusterrolebinding global-pod-reader-binding`, post-cleanup tests (`no`, `yes`).

**Explained but not executed in screenshots:** A hypothetical `global-pod-delete` ClusterRoleBinding and its effective additive permissions; hypothetical Employee API code calling Kubernetes API; generic cross-namespace access scenarios. I should not present any of these as actual changes we made.

---

## Topic / screenshot audit

The companion Excel file contains **18 recoverable original Day 42 screenshots**, grouped by topic with brief visual captions. Images are **not embedded in this Markdown** as agreed. Screenshots cover namespace creation/Pod isolation; SA + Role + RoleBinding YAML and creation; first three permission checks; existing ClusterRole/ClusterRoleBinding lists and `view`; `view` binding checks; cluster-wide YAML, creation and checks; final cleanup. Explanations and hypotheticals that arose without accompanying screenshots are preserved in the Markdown and indexed in Excel's Coverage Audit.

**Caveat on exact commands:** Screen captures establish the actual outputs shown. Some commands discussed in chat were expectations rather than executed checks; the notes distinguish them explicitly.
