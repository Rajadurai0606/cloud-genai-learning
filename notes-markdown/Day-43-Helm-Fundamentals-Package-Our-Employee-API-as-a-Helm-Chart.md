# Day 43 — Helm Fundamentals: Packaging and Installing My Employee API

**Learning status:** Completed on 9 December 2026.  
**Environment:** Windows 11 PowerShell, Docker Desktop Kubernetes (`docker-desktop`), Python FastAPI Employee API, chart folder `01-python-fastapi/helm/employee-api`, deployment namespace `learning`.  
**What I actually accomplished:** Created a Helm chart, adapted its values/templates to my existing Employee API, rendered the generated Kubernetes YAML, checked it with `helm lint`, and successfully installed the release in `learning`. **I discussed upgrades, history, rollback and uninstall, but did not execute them.**  
**Documentation convention:** First-person notes with my questions and misunderstandings, explanations that resolved them, commands, actual outputs, and editable Mermaid diagrams. Original screenshots are in the separate Excel workbook, not pasted into this Markdown. All examples are from the personal Employee API learning environment.

---

## Day 43 at a glance — what is what?

| Item | My memory aid | Example |
|---|---|---|
| `kubectl apply` | I provide Kubernetes YAML directly | `kubectl apply -f .\k8s\deployment.yaml` |
| Helm | A package/release manager for Kubernetes | `helm create`, `helm template`, `helm install` |
| Helm Chart | Reusable package containing templates, defaults and metadata | `helm/employee-api/` |
| `Chart.yaml` | **What package is this?** | Chart name `employee-api`, version `0.1.0` |
| `values.yaml` | **Which configurable settings should I use?** | `replicaCount: 3`, `image.tag: "v16"` |
| `templates/deployment.yaml` | **How do I generate a Deployment?** | `replicas: {{ .Values.replicaCount }}` |
| `templates/service.yaml` | **How do I generate a Service?** | `port: {{ .Values.service.port }}` |
| Chart name | Reusable package name | `employee-api` in `Chart.yaml` |
| Release name | Chosen name for one installation | First `employee-api` in `helm install employee-api ...` |
| Namespace | Where namespaced resources are installed | `-n learning` |
| `helm template` | Render Kubernetes YAML locally, **without deployment** | `helm template employee-api .\helm\employee-api` |
| `helm lint` | Check common Chart/templating problems; **not a live app test** | `helm lint .\helm\employee-api` |
| `helm install` | Render and submit resources to Kubernetes; track release | `helm install employee-api .\helm\employee-api -n learning` |
| `helm upgrade` | Update an existing Helm release | Discussed, not executed |
| `helm uninstall` | Remove a release and usually its managed resources | Discussed, not executed |

### Full conceptual flow (the same Kubernetes underneath)

```mermaid
flowchart TD
    A[My Helm Chart: Chart.yaml + values.yaml + templates] --> B[Helm reads metadata and values]
    B --> C[Helm evaluates template expressions]
    C --> D[Normal Kubernetes YAML: Deployment + Service + ServiceAccount]
    D --> E{Which Helm command?}
    E -->|helm template| F[Print YAML locally; no cluster changes]
    E -->|helm lint| G[Check common Chart errors; no cluster changes]
    E -->|helm install| H[Submit resources to Kubernetes API Server]
    H --> I[Deployment manages Employee API Pods]
    H --> J[Service routes requests to eligible Pods]
    H --> K[ServiceAccount identity for the Pods]
```

**Critical reminder:** Helm does **not** run the containers and does **not** replace Kubernetes. Kubernetes creates and manages the resources. Helm prepares their definitions and manages release versions.

---

## T001 — Why Helm if I can already use `kubectl apply`?

### What I already knew

I have deployed Employee API by writing plain YAML files under `k8s/` and applying them myself:

```text
01-python-fastapi/
  k8s/
    deployment.yaml
    service.yaml
    configmap.yaml
    hpa.yaml
    ingress.yaml
```

```powershell
kubectl apply -f .\k8s\deployment.yaml
kubectl apply -f .\k8s\service.yaml
```

This is a valid way to deploy Kubernetes applications; **Helm is optional**.

### Why would I use Helm?

I can share one set of Kubernetes templates and supply different values for different environments, such as one replica in development and three in production. Helm also records an installation as a *release*, with revisions to support upgrades/rollbacks.

| Example | Development | Testing | Production |
|---|---:|---:|---:|
| Replica count | 1 | 2 | 3 |
| CPU request | 100m | 200m | 500m |
| Container port | 8000 | 8000 | 8000 |

I should not assume Helm is the only possible way to manage environment-specific Kubernetes YAML. It is a useful packaging and release-management approach.

---

## T002 — `helm create`: starter Chart, file structure, and my installation error

### What I ran and what went wrong

From `01-python-fastapi` I first ran:

```powershell
helm create .\helm\employee-api
```

Helm reported it could not find the parent `...\01-python-fastapi\helm` folder. This was **a local missing-folder error, not a Kubernetes error**. I created the parent folder and retried:

```powershell
New-Item -ItemType Directory -Path .\helm
helm create .\helm\employee-api
```

The successful command printed `Creating .\helm\employee-api`.

### Files actually generated

```text
01-python-fastapi/
├── k8s/                            # My existing handwritten YAML, unchanged
└── helm/
    └── employee-api/
        ├── Chart.yaml              # Chart metadata
        ├── values.yaml             # Default values used by templates
        ├── .helmignore             # Files omitted when packaging a Chart
        ├── charts/                 # Optional Chart dependencies
        └── templates/
            ├── _helpers.tpl        # Reusable template snippets: names, labels
            ├── deployment.yaml
            ├── service.yaml
            ├── serviceaccount.yaml
            ├── hpa.yaml
            ├── ingress.yaml
            ├── httproute.yaml
            ├── NOTES.txt           # Install-time helpful notes
            └── tests/
                └── test-connection.yaml
```

I inspected this using:

```powershell
Get-ChildItem .\helm\employee-api
Get-ChildItem .\helm\employee-api\templates
```

### My question: 'If we create the `charts` and `templates` folders ourselves, will we lose the autogenerated code?'

The solution was **not to recreate those folders or blindly overwrite the starter Chart**. `helm create` already generated them. I can inspect the generated examples and adapt only the necessary fields. The original `k8s/` YAML remains a separate, unchanged reference.

### Why does the generated Chart mention `nginx`?

When I opened `values.yaml` I initially saw:

```yaml
replicaCount: 1
image:
  repository: nginx
  pullPolicy: IfNotPresent
  tag: ""
service:
  type: ClusterIP
  port: 80
```

**The clarification I must remember:** `helm create` creates a **generic starter Chart**. Helm does not inspect my Python project and discover that it is FastAPI. The example image `nginx` is a default placeholder; `helm create` did **not** change my running Employee API or deploy Nginx.

We must replace the starter values and ensure the templates match our actual application *before* installing the Chart.

---

## T003 — Connect `values.yaml`, `Chart.yaml` and the templates

### `values.yaml` = configuration values, not a copy of `k8s/`

I found the starter settings `replicaCount: 1`, `image.repository: nginx`, `service.port: 80`, `ingress.enabled: false`, and `serviceAccount.create: true`.

**My question:** How do these values relate to my existing `k8s/deployment.yaml` or `k8s/service.yaml`?

**Answer:** They are **separate**. Helm does **not automatically import or read the existing `k8s/` YAML files**. It reads this Chart's `values.yaml` and the files under this Chart's `templates/` folder.

Example:

```yaml
# values.yaml
replicaCount: 3
```

```yaml
# templates/deployment.yaml
spec:
  replicas: {{ .Values.replicaCount }}
```

Rendered output:

```yaml
spec:
  replicas: 3
```

- `{{ ... }}` means 'evaluate a Helm template expression'.
- `.Values.replicaCount` reads the `replicaCount` setting from the values given to Helm.
- A template value must exist/be valid for its use; Helm does not automatically create `container.port` merely because I write `.Values.container.port` in a template.
- The generated YAML is normal Kubernetes configuration, not a Helm-specific Kubernetes object.

### Helper templates in `_helpers.tpl`

I noticed an expression like:

```yaml
metadata:
  name: {{ include "employee-api.fullname" . }}
```

This invokes a reusable helper defined in `_helpers.tpl`, usually used to generate consistent resource names. Related helpers generate labels/selectors. I do **not** need to memorise Helm's helper syntax yet; I need to know the resulting names and selectors can depend on the release name.

### Autoscaling template condition

The generated Deployment contained:

```gotemplate
{{- if not .Values.autoscaling.enabled }}
replicas: {{ .Values.replicaCount }}
{{- end }}
```

Meaning: if HPA/autoscaling is not enabled, render a fixed replica count. It ties back to Days 37–38, but we did not enable HPA for this Helm exercise.

---

## T004 — Use the actual Employee API image; compare service.port and targetPort

### Discovering the existing image instead of guessing

I ran:

```powershell
kubectl get deployment employee-api -n default -o jsonpath="{.spec.template.spec.containers[0].image}"
```

**Actual output:** `employee-api:v16`.

I changed only the relevant Helm values:

```yaml
replicaCount: 3
image:
  repository: employee-api
  pullPolicy: IfNotPresent
  tag: "v16"
service:
  type: ClusterIP
  port: 8000
```

The Deployment template uses an expression like:

```gotemplate
image: "{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}"
```

With explicit `tag: "v16"`, the rendered image becomes `employee-api:v16`. `IfNotPresent` tells Kubernetes to use a Node-local image when it exists, otherwise attempt an image pull. It does **not** guarantee the image is usable in every container runtime.

### My question: 'The original Service has `port`, `targetPort`, and `protocol`. Where do these values come from in Helm?'

My handwritten Service from Day 40 conceptually had:

```yaml
kind: Service
metadata:
  name: employee-api-service
spec:
  type: ClusterIP
  selector:
    app: employee-api
  ports:
    - port: 8000
      targetPort: 8000
      protocol: TCP
```

The generated Helm Service template, which I **actually inspected**, instead contains:

```yaml
spec:
  type: {{ .Values.service.type }}
  ports:
    - port: {{ .Values.service.port }}
      targetPort: http
      protocol: TCP
      name: http
  selector:
    {{- include "employee-api.selectorLabels" . | nindent 4 }}
```

| Field in rendered Service | Source |
|---|---|
| `type: ClusterIP` | `.Values.service.type` |
| `port: 8000` | `.Values.service.port` |
| `targetPort: http` | Literal named-port reference in template |
| `protocol: TCP` | Literal field in template |
| Selector labels | `employee-api.selectorLabels` helper |

**Another critical misconception corrected:** `targetPort: http` is **not another Service**. It refers to a *named container port* in a Pod, not to a separate HTTP application or a second Service.

The Helm-generated Deployment had:

```yaml
ports:
  - name: http
    containerPort: 8000
    protocol: TCP
```

So the Service's `targetPort: http` resolves to the selected Pod's container port **named** `http`, which is 8000. The Service port's own `name: http` does not have to match; the essential match is **Service `targetPort` ↔ Pod container `ports[].name`**.

### My question: 'Why not just `targetPort: 8000`?'

That would work too. `port` is where clients contact the Service. `targetPort` is the destination port at the selected Pod. The Service port and target port can have different numbers. Named ports make references more flexible when the numeric Pod port is changed consistently.

```mermaid
flowchart TD
    A[Client or another Pod] -->|Connect to Service port 8000| B[Employee API ClusterIP Service]
    B -->|targetPort: http| C[Eligible selected Pod]
    C --> D[Container port name http = 8000]
    D --> E[FastAPI listens on 8000]
```

A `containerPort` declaration does **not** itself make the FastAPI process listen there; the application must actually listen on that port.

---

## T005 — My 9000 → 8000 question: separate the Service and container settings

### Initial limitation I noticed

The generated starter Deployment used:

```gotemplate
containerPort: {{ .Values.service.port }}
```

Thus one values setting drove **both** the Service port and container port. I asked: **'What if my Service should listen on 9000 but my FastAPI container listens on 8000?'**

### Solution we implemented

We introduced a second independently configurable value:

```yaml
# values.yaml — actual saved values
service:
  type: ClusterIP
  port: 8000
container:
  port: 8000
```

And changed **only** the Deployment template field:

```gotemplate
# templates/deployment.yaml
ports:
  - name: http
    containerPort: {{ .Values.container.port }}
    protocol: TCP
```

We did **not** need to change the Service template, because it continued using:

```gotemplate
port: {{ .Values.service.port }}
targetPort: http
```

**My follow-up confusion:** I initially updated `templates/deployment.yaml` without first defining `container.port` in `values.yaml`. We corrected the missing configuration and rendered the output successfully. Both the value and its use in the template must be connected.

### Actual rendering test — no cluster change

```powershell
helm template employee-api .\helm\employee-api --show-only templates/deployment.yaml
```

Confirmed `image: employee-api:v16`, `replicas: 3`, named port `http`, and `containerPort: 8000`.

We then tested the precise 9000 → 8000 scenario **without editing the file**:

```powershell
helm template employee-api .\helm\employee-api --set service.port=9000 --show-only templates/service.yaml
helm template employee-api .\helm\employee-api --set service.port=9000 --show-only templates/deployment.yaml
```

**Actual rendered results:**

```yaml
# Service
ports:
  - port: 9000
    targetPort: http
    protocol: TCP
    name: http
```

```yaml
# Deployment container
ports:
  - name: http
    containerPort: 8000
    protocol: TCP
```

```mermaid
flowchart TD
    A[Client] -->|Service port 9000| B[Employee API Service]
    B -->|targetPort: http| C[Selected Employee API Pod]
    C --> D[Named container port http = 8000]
    D --> E[FastAPI listening on port 8000]
```

`--set service.port=9000` is an **override for that Helm command**. The saved `values.yaml` still has `service.port: 8000`. Neither the test nor `helm template` installed new Pods or modified the existing Service.

### Handy command breakdown

| Command part | Meaning |
|---|---|
| `helm template` | Produce rendered Kubernetes YAML only |
| `employee-api` | A release name used for rendering |
| `.\helm\employee-api` | Chart directory |
| `--set service.port=9000` | Temporarily override that configuration value |
| `--show-only templates/service.yaml` | Print the rendered Service template only |

---

## T006 — What is `Chart.yaml` and what does `helm lint` check?

### My question about Chart metadata

I opened the autogenerated `Chart.yaml`:

```yaml
apiVersion: v2
name: employee-api
description: A Helm chart for Kubernetes
type: application
version: 0.1.0
appVersion: "1.16.0"
```

I asked why `Chart.yaml` exists, how it relates to the other files, and whether `helm lint` checks templates such as `service.yaml` too.

| Field | Meaning |
|---|---|
| `apiVersion: v2` | Version of Helm's Chart format, **not** Kubernetes `apiVersion` |
| `name: employee-api` | Package/Chart name |
| `description` | Human-readable Chart description |
| `type: application` | Chart that packages deployable application resources |
| `version: 0.1.0` | Chart package version, changed when I update the Chart |
| `appVersion: "1.16.0"` | Autogenerated application-version metadata; **not automatically my image tag** |

The starter `appVersion` did not automatically become `v16`. I set `image.tag: "v16"` in `values.yaml`, so the generated container uses the actual image `employee-api:v16`.

```mermaid
flowchart TD
    A[Chart.yaml: Chart name/version and appVersion] --> D[Helm]
    B[values.yaml: replicas/image/ports/resources] --> D
    C[templates/: Deployment/Service/ServiceAccount] --> D
    D --> E[Generated standard Kubernetes YAML]
```

### `helm lint`: checks metadata, values and templates — but not application behaviour

I ran:

```powershell
helm lint .\helm\employee-api
```

**Actual output:**

```text
==> Linting .\helm\employee-api
[INFO] Chart.yaml: icon is recommended

1 chart(s) linted, 0 chart(s) failed
```

- `Chart.yaml: icon is recommended` is **informational**, not a failure. An optional Chart icon URL is useful in catalogues; I do not need one for our learning Chart.
- `1 chart(s) linted` = one Chart was checked.
- `0 chart(s) failed` = none failed Helm's checks.
- `helm lint` can catch invalid Chart metadata, malformed values, bad template expressions or rendering errors across active templates, including `templates/service.yaml`.
- It is **not a Python compilation step** and not a guarantee that the Kubernetes Deployment will function. A valid-looking Service selector that matches no Pods, nonexistent Docker image, or HTTP probe path not implemented by FastAPI can still cause runtime problems.
- A failure from a missing key depends on how the template uses it and whether the resulting YAML is invalid; lint is not a comprehensive application validator.

| Tool | Main purpose | Creates Kubernetes resources? |
|---|---|---|
| `helm create` | Generate starter Chart files | No |
| `helm template` | Render full/specific YAML | No |
| `helm lint` | Validate common Chart errors | No |
| `helm install` | Install a Chart as a release | **Yes** |

---

## T007 — Health checks: the starter `/` probe vs my `/health` endpoint

### What we found

The Helm starter Chart defined:

```yaml
livenessProbe:
  httpGet:
    path: /
    port: http
readinessProbe:
  httpGet:
    path: /
    port: http
```

Helm can render and lint this fine even if that endpoint is not the desired health endpoint. We already learned probes in Day 35. For our Employee API we changed the Helm `values.yaml` to:

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: http
readinessProbe:
  httpGet:
    path: /health
    port: http
```

We rendered `templates/deployment.yaml` again and **actually observed** both paths as `/health` and both ports as the named port `http`. That resolves to container port 8000.

| Probe | Reason | If it fails repeatedly |
|---|---|---|
| Liveness | Is this container still functioning? | Kubernetes may restart container after its threshold |
| Readiness | Can this Pod receive Service traffic? | Pod excluded from ready Service endpoints until it recovers |

In our simple learning API both can use `/health`; production readiness can depend on dependencies while liveness should not necessarily fail because an external system is down.

**Lesson:** Rendering a probe is not evidence the HTTP endpoint actually works. Later, three Helm-deployed Pods becoming Ready was the practical confirmation that the configured startup/readiness path worked in this exercise.

---

## T008 — CPU/memory resources and Helm's `toYaml` / `nindent`

### Starter Chart behaviour

The generated `values.yaml` had `resources: {}`, i.e. no explicit container resource requests or limits from that configuration.

I reused our Day 37 resource exercise values:

```yaml
resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 500m
    memory: 256Mi
```

- CPU request `100m` = 0.1 CPU core; limit `500m` = 0.5 CPU core.
- Memory request `128Mi`, limit `256Mi`.

The Deployment template already included a resource rendering block, so I did **not** have to rewrite it:

```gotemplate
{{- with .Values.resources }}
resources:
  {{- toYaml . | nindent 12 }}
{{- end }}
```

**My memory aid:** `toYaml` turns the nested settings into YAML text; `nindent 12` puts that text at the correct indentation in the container's Kubernetes YAML. `with` renders the block only when the values exist/are nonempty.

**Verified rendered output:**

```yaml
resources:
  limits:
    cpu: 500m
    memory: 256Mi
  requests:
    cpu: 100m
    memory: 128Mi
```

The order of `limits` and `requests` is not semantically important. The output also retained image `employee-api:v16`, three replicas, containerPort 8000 and `/health` probes.

---

## T009 — ServiceAccount, RBAC, mounted token, rotation, and non-Helm alternative

This section is intentionally detailed because I repeatedly connected Day 42 knowledge to the Helm-generated ServiceAccount.

### Why did `helm create` generate a ServiceAccount?

The starter `values.yaml` contained:

```yaml
serviceAccount:
  create: true
  automount: true
  annotations: {}
  name: ""
```

- `create: true`: Helm renders a ServiceAccount resource for the application.
- `automount: true`: automatic ServiceAccount API credential mounting is enabled at the ServiceAccount level.
- `annotations: {}`: no custom annotations.
- `name: ""`: Helm's helper derives the default ServiceAccount name.

The rendered Deployment named `serviceAccountName: employee-api`.

**My question:** 'How do we know the verbs (`get`, `list`, `watch`) and RoleBinding permissions for this ServiceAccount?'

**Important correction:** The ServiceAccount **identity** does not itself define those verbs. **Roles/ClusterRoles** define permissions and **RoleBindings/ClusterRoleBindings** grant them. Our Helm starter Chart generated a ServiceAccount but did not add our custom Pod-reader Role or RoleBinding to it. Its actual effective permissions could additionally come from other applicable existing RBAC grants, so check permissions rather than guessing.

### Memory aid linking to Day 42

| Term | Easy question |
|---|---|
| ServiceAccount | **Who am I?** |
| ServiceAccount token | **How do I prove that identity to the Kubernetes API?** |
| Role / ClusterRole | **What actions are allowed?** |
| RoleBinding / ClusterRoleBinding | **Who receives those permissions, and at what scope?** |
| Namespace | **Where does a namespaced grant apply?** |

Our `learning-reader` ServiceAccount from Day 42 and the Helm-created `employee-api` ServiceAccount are **different identities**. The earlier learning RoleBindings do not automatically grant access to `employee-api`.

### My misunderstanding: 'Are ServiceAccount API credentials a password placed inside Pods?'

Not a password hardcoded in `deployment.yaml`. For a typical modern Kubernetes Pod with ServiceAccount token automounting enabled, Kubernetes can mount a **short-lived, projected token** into a file in the container, commonly:

```text
/var/run/secrets/kubernetes.io/serviceaccount/token
```

The Pod can use that token to identify itself to the Kubernetes API Server. **Having credentials does not automatically mean it is authorised to list/delete Pods.** RBAC still determines the allowed actions.

### Token rotation question: 'When the token expires, is a new token generated?'

Yes, with the normal projected ServiceAccount token mechanism, **kubelet refreshes/rotates the token** as needed. The token string can change while the ServiceAccount identity remains `employee-api`. Kubernetes-aware client libraries generally support refreshed credentials; code that reads a token once and caches it indefinitely may later use an expired token. Token mounting/rotation concerns authentication, not permission changes.

```mermaid
flowchart TD
    A[Employee API Pod starts with automount enabled] --> B[Kubelet projects token into container file]
    B --> C[Application/client reads token to call Kubernetes API]
    C --> D[Token nears expiration]
    D --> E[Kubelet rotates projected token]
    E --> F[Client reads current token; identity remains employee-api]
```

### Why set `automount: false`?

Our current FastAPI API only needs to handle HTTP requests; it does **not** need to call the Kubernetes API to list Pods. We changed the Helm values to:

```yaml
serviceAccount:
  create: true
  automount: false
  annotations: {}
  name: ""
```

We initially rendered `automountServiceAccountToken: true`, spotted it, changed the value and re-rendered. **Actual final rendered result:**

```yaml
kind: ServiceAccount
metadata:
  name: employee-api
automountServiceAccountToken: false
```

This prevents automatic token mounting for Pods using this ServiceAccount unless overridden in the Pod specification. It does not prevent the ServiceAccount resource from existing or Employee API from receiving ordinary HTTP requests through its Service. Even with token mounting enabled, no custom RoleBinding had been granted to this identity in our Chart.

### Explicit flowchart requested: How Kubernetes checks an API request

```mermaid
flowchart TD
    A[Employee API tries to list Pods] --> B{Valid Kubernetes API credentials?}
    B -->|No| C[Authentication fails]
    B -->|Yes| D[Kubernetes identifies the ServiceAccount]
    D --> E{RBAC or another authoriser permits list Pods?}
    E -->|No| F[403 Forbidden]
    E -->|Yes| G[Return Pod list]
```

**My follow-up question:** 'We created a ServiceAccount but never granted `list` permission. If Employee API tried to run `kubectl get pods -n learning`, would it work?'

Our Windows `kubectl` uses *my local kubeconfig identity*. It is **not** automatically available as an executable or credential inside my FastAPI container. An application can use an appropriate Kubernetes client/library to call the API, but it needs usable credentials, permissions, and corresponding application code. In this exercise, we disabled automatic token mounting and did not grant the `employee-api` identity Pod-list permissions. Therefore it would not be able to use those absent credentials to list Pods by default.

**Three useful cases:**

1. Identity exists, `automount: false` → no automatically mounted ServiceAccount token for in-cluster API authentication.
2. Token mounted, but Pod-list access not granted → can authenticate; listing Pods ordinarily returns `403 Forbidden`.
3. Token available **and** appropriate RoleBinding/ClusterRoleBinding grants Pod-list permission → Kubernetes authorises the request.

### My other question: 'How would we give Employee API Pod-list access *without Helm*? Just high level; don't implement.'

We would use ordinary Kubernetes YAML under `k8s/`, exactly like Day 42, and `kubectl apply` it. These are **illustrations, NOT changes performed during Day 43**.

**Step 1 — ServiceAccount:**

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: employee-api-reader
  namespace: default
```

**Step 2 — Role with read-only Pods permissions:**

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: employee-pod-reader
  namespace: default
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
```

**Step 3 — RoleBinding connects who receives those rules:**

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: employee-pod-reader-binding
  namespace: default
subjects:
  - kind: ServiceAccount
    name: employee-api-reader
    namespace: default
roleRef:
  kind: Role
  name: employee-pod-reader
  apiGroup: rbac.authorization.k8s.io
```

**Deployment configuration:** Under `spec.template.spec`, set `serviceAccountName: employee-api-reader`, and allow usable token credentials if the application needs them. The application would also need code to call the Kubernetes API; giving it an identity does not magically make it list Pods.

```mermaid
flowchart TD
    A[Employee API Pod] --> B[serviceAccountName: employee-api-reader]
    B --> C[Mounted API credentials when enabled]
    C --> D[Kubernetes API Server]
    D --> E[RoleBinding: employee-pod-reader-binding]
    E --> F[Role: get/list/watch Pods in default]
```

**With Helm:** we can template those resources; **without Helm:** we write/apply them directly. The Kubernetes authentication and RBAC semantics do not change.

---

## T010 — Chart name, release name, installation, validation, and real results

### My question: 'In `helm install employee-api .\helm\employee-api -n learning`, is the first `employee-api` taken from `Chart.yaml`?'

**No.** The first `employee-api` is the **release name I chose**. I happened to choose the same name as the Chart's metadata name.

```powershell
helm install employee-api .\helm\employee-api -n learning
```

| Segment | Meaning |
|---|---|
| `helm install` | Install a Chart as a managed release |
| First `employee-api` | **Release name chosen by me** |
| `.\helm\employee-api` | Folder containing the Chart |
| `-n learning` | Namespace for the installation's namespaced resources |

I could have used `helm install my-employee .\helm\employee-api -n learning`; the Chart would still be named `employee-api`, but the release name would be `my-employee`. Some generated resource names/labels might then differ because Chart helpers use the release name.

### Why does the Chart folder contain exactly `Chart.yaml`?

Helm recognises the Chart directory by its **standard `Chart.yaml` filename**. It then reads the default `values.yaml`, templates, helpers, etc. I do not specify `Chart.yaml` separately in the install command.

Adding another file called `chart1.yaml` beside `Chart.yaml` **would not** automatically create another Chart or combine its arbitrary settings with the Chart. To generate an extra Kubernetes resource, add a proper template under `templates/`; to define another independent Chart, make another folder with its own `Chart.yaml`.

This follows from `helm create .\helm\employee-api`, which built one Chart in that directory, not multiple installed applications.

### Pre-install checks actually executed

1. **Rendered ServiceAccount:** `helm template employee-api .\helm\employee-api --show-only templates/serviceaccount.yaml` → `automountServiceAccountToken: false`.
2. **Image check:** `docker image inspect employee-api:v16 --format "{{.RepoTags}}"` → tags included `employee-api:v16` and a separate registry tag. The local image existed; this alone did not prove runtime availability on every possible Kubernetes Node.
3. **Lint:** `helm lint .\helm\employee-api` → `1 chart(s) linted, 0 chart(s) failed`, plus optional icon recommendation.
4. **Namespace:** `kubectl get namespace learning` → `learning Active`.

We kept the existing Employee API in the `default` namespace unchanged; we installed a second instance in `learning`.

### Actual install command and Helm result

```powershell
helm install employee-api .\helm\employee-api -n learning
```

**Actual visible output (9 December 2026):**

```text
NAME: employee-api
NAMESPACE: learning
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete
```

The autogenerated install `NOTES` also displayed a Pod port-forward example using bash syntax (`export ...`), even though we are in Windows PowerShell. Those notes came from `templates/NOTES.txt` and were not themselves executed. We can use a simpler PowerShell-compatible Service port-forward later, if needed: `kubectl port-forward service/employee-api 8080:8000 -n learning` (not tested during Day 43).

### Actual verification

```powershell
helm list -n learning
kubectl get deployments -n learning
kubectl get pods -n learning
kubectl get services -n learning
kubectl get serviceaccounts -n learning
```

| Check | Actual outcome |
|---|---|
| Helm release | `employee-api`, status `deployed`, revision `1`, chart `employee-api-0.1.0`, appVersion `1.16.0` |
| Deployment | `employee-api` → `3/3 READY`, `3 UP-TO-DATE`, `3 AVAILABLE` |
| Pods | 3 `employee-api-677794dbd7-...` Pods → each `1/1 Running`, `0` restarts |
| Service | `employee-api`, type `ClusterIP`, IP `10.101.104.48`, port `8000/TCP` |
| ServiceAccounts | `default`, `employee-api`, earlier `learning-reader` all listed in `learning` |

```mermaid
flowchart TD
    A[Helm release: employee-api, revision 1] --> B[Kubernetes namespace: learning]
    B --> C[Deployment: employee-api]
    C --> D[3 Employee API Pods: Ready 1/1]
    B --> E[Service: employee-api ClusterIP :8000]
    E --> D
    B --> F[ServiceAccount: employee-api]
    G[Existing Employee API in default namespace] -. remains separate .- B
```

**Clarification:** `STATUS: deployed` confirms Helm's release-install state. Our additional `kubectl` output gives stronger evidence that the application actually started and all three replicas were Ready.

---

## T011 — My two final questions: how to change or delete a release? (Explained, not executed)

### Q1. 'After `helm install`, if I modify values/templates, should I run `helm install` again?'

**No.** Use `helm upgrade` on the *existing release*:

```powershell
helm upgrade employee-api .\helm\employee-api -n learning
```

A successful upgrade ordinarily creates the next release revision (e.g. 1 → 2). The Chart is rendered again using the current values and Helm updates managed Kubernetes resources. Running `helm install` again with the same active release name in the same namespace normally fails because that release name already exists.

We discussed (but did **not execute**) a simple example:

```powershell
helm upgrade employee-api .\helm\employee-api -n learning --set replicaCount=2
```

Here `--set replicaCount=2` overrides the value for this operation, without editing the local `values.yaml`. Helm would request two Pods; Kubernetes would reconcile the Deployment accordingly. A subsequent `helm upgrade` using the saved file with three replicas would request three again. We did not perform or verify those changes.

- `helm list -n learning`: display active release(s).
- `helm history employee-api -n learning`: inspect release revisions.
- `helm rollback employee-api <revision> -n learning`: roll back to a specified previous revision (not practised).

### Q2. 'How do I delete this Helm release? Does it leave its Deployment and Service behind?'

The modern command is **`helm uninstall`**:

```powershell
helm uninstall employee-api -n learning
```

By default, Helm removes the release and Kubernetes objects **managed by that release**, such as its Deployment, Service and ServiceAccount; the Deployment's Pods are then removed. This is different from deleting only the Helm command-line executable or deleting the source YAML files on disk.

| Item | Expected outcome if uninstalled normally |
|---|---|
| Helm `employee-api` release in `learning` | Removed |
| Its Helm-managed Deployment/Pods | Deleted/terminated |
| Its Helm-managed Service | Deleted |
| Its Helm-managed ServiceAccount | Deleted |
| Namespace `learning` | Remains — created separately during Day 42 |
| Older `learning-reader` identity | Remains — not managed by this Helm release |
| Existing Employee API in `default` | Unaffected |
| Local `helm/employee-api/` files | Remain on disk and in Git |

**Exceptions:** Helm `keep` annotations and some storage/PVC retention behaviour can leave certain objects behind. Never presume all persistent data disappears on uninstall. We did **not** run `helm uninstall` during Day 43; our successful release remains installed at revision 1 based on the last verification.

```mermaid
flowchart TD
    A[Hypothetical: helm uninstall employee-api -n learning] --> B[Helm removes its managed Kubernetes resources]
    B --> C[Deployment removed; its Pods terminate]
    B --> D[Service removed]
    B --> E[Chart-created ServiceAccount removed]
    C --> F[Namespace learning remains]
    D --> F
    E --> F
    G[Existing default namespace application] -. unaffected .- F
```

**I chose not to practise upgrade/uninstall** because I understood the concepts and did not want unnecessary exercises. The commands above are revision references, not completed test outputs.

---

## Final end-to-end mental model

```mermaid
flowchart TD
    A[Chart.yaml: name employee-api, Chart version 0.1.0] --> D[Helm release: employee-api]
    B[values.yaml: image v16, replicas 3, service/container port 8000] --> D
    C[templates: Deployment + Service + ServiceAccount + helpers] --> D
    D --> E[Helm renders actual Kubernetes YAML]
    E --> F[helm template = preview; helm lint = basic checks]
    E --> G[helm install -n learning = submit resources]
    G --> H[Deployment creates 3 Pods]
    G --> I[Service provides stable ClusterIP and forwards to eligible Pods]
    G --> J[ServiceAccount provides Pod identity; token automount disabled]
    H --> K[Actual test: 3/3 Ready, 0 restarts]
```

### Questions I asked — completeness audit against this document

| My question / initial confusion | Where I should find the explanation |
|---|---|
| Why Helm if direct `kubectl apply` works? | T001 |
| Missing `helm` parent folder error | T002 |
| Will modifying the generated folders lose starter code? | T002 |
| Why does Helm generate `nginx`, not FastAPI? | T002 |
| What do Chart.yaml, values.yaml and templates do? | T003, T006 |
| What does `{{ ... }}`, `.Values`, `include`, helpers mean? | T003 |
| Why does `values.yaml` not automatically read existing `k8s/service.yaml`? | T004 |
| What do Service port/targetPort/protocol mean? | T004 |
| Is `targetPort: http` another Service? | T004 |
| Service port 9000 but container port 8000 — how? | T005 |
| Why introduce `container.port` and edit the Deployment template? | T005 |
| I edited the template but had not yet supplied its value | T005 |
| What is `--set service.port=9000`? | T005 |
| Does lint check template errors in service.yaml, and what is icon recommendation? | T006 |
| What is `Chart.yaml` and what is `appVersion` vs image tag? | T006 |
| Why do `/` probes need to become `/health`? | T007 |
| What are resources / `toYaml` / `nindent`? | T008 |
| Where are ServiceAccount permissions and RoleBindings? | T009 |
| Does token automount mean a password is put into the Pod? | T009 |
| Token file location; does kubelet rotate expiring tokens? | T009 |
| Why does identity alone not allow listing Pods? | T009 |
| Kubernetes authentication/authorisation flowchart | T009 |
| How to allow Employee API to list Pods without Helm? | T009 (3 resource YAML steps + Deployment) |
| First `employee-api` in helm install: Chart name or release name? | T010 |
| Does Helm automatically discover Chart.yaml? What about chart1.yaml? | T010 |
| What happens to resources after installing the Chart? | T010 |
| Can I run `helm install` again after editing, or should I upgrade? | T011 |
| Will `helm uninstall` delete my Deployment, Service, Pods, namespace, source YAML? | T011 |
| Why is revision 1 shown? How do history/rollback work? | T010–T011 |

### Coverage and evidence rules

- The Markdown contains editable **Mermaid diagrams**, not screenshots.
- The separate Excel workbook embeds the original, recoverable Day 43 screenshots, in concept order.
- **Actual tests:** `helm create`, `helm template`, `helm lint`, `docker image inspect`, namespace check, `helm install`, release listing, Deployment/Pods/Service/ServiceAccounts inspection.
- **Illustrations only:** 9000 → 8000 was a Helm **render-only** test; non-Helm Pod-list RBAC was explained but **not implemented**; no Helm upgrade, rollback, uninstall or port-forward was actually run.
- No production logs, company resources or work identifiers are used in these notes.

**Day 43 final outcome:** I successfully packaged and installed my learning Employee API using my own Helm Chart. The last verified Helm release was `employee-api`, namespace `learning`, revision 1, with a healthy 3/3 Deployment and three running Pods. I understand how values, templates, release metadata, names, named ports, RBAC identity, and upgrades/uninstall fit together.
