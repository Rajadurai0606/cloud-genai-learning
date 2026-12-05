# Day 41 — Kubernetes Ingress & HTTP Routing

**Learning date:** 5 December 2026  
**Environment:** Windows 11, PowerShell, VS Code, Docker Desktop Kubernetes (`docker-desktop`), FastAPI Employee API, Traefik v3.8.0, Helm v4.3.2  
**Source:** My Day 41 hands-on discussion, commands and screenshots  
**Boundary:** Generic Employee API and fictional Payroll/Orders examples only; no production information.

## My learning objective

I wanted to understand why Kubernetes needs Ingress when I already know `ClusterIP`, `NodePort` and `LoadBalancer` Services. I also wanted to install a real Ingress Controller, create a working rule for my existing Employee API and understand every part of the HTTP request. I kept asking questions until the difference between the Service selector, Ingress rule, Host header and path became clear.

## T001 — My starting point: Kubernetes Services from Day 40

This was an important misunderstanding that took a proper discussion to resolve. I must retain **my original assumption, the corrected flow, the YAML comparison, and why EndpointSlices matter**; a single line saying “Services use selectors” is not enough for revision.

### T001a — What I initially believed (incorrect)

I had previously created the Employee API `ClusterIP` Service, then created an additional `LoadBalancer` Service to reach Employee API from my Windows machine. Both YAMLs contained the same selector:

```yaml
selector:
  app: employee-api
```

Because I could reach Employee API through the LoadBalancer, I assumed the flow must be:

```text
Windows client
    ↓
employee-api-loadbalancer (LoadBalancer Service)
    ↓
employee-api-service (separate ClusterIP Service)
    ↓
Employee API Pod
```

**Why I thought this:** Both Services appeared to point to the same application, and I thought Kubernetes would automatically chain the LoadBalancer Service into the existing ClusterIP Service. That is **not** what the matching `selector` means.

### T001b — Correct understanding: two independent Services

Both Services use `selector: app: employee-api` to find **Pods whose labels** contain `app: employee-api`. The selector **does not search for Services**, and it **does not establish a connection between two Services**.

My two simplified Service definitions were:

```yaml
# service.yaml — existing internal Service
apiVersion: v1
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
```

```yaml
# loadbalancer-service.yaml — separate externally exposed Service
apiVersion: v1
kind: Service
metadata:
  name: employee-api-loadbalancer
spec:
  type: LoadBalancer
  selector:
    app: employee-api
  ports:
    - port: 8000
      targetPort: 8000
```

Both independently select the **same eligible Employee API Pods**:

```mermaid
flowchart TD
    W["Windows client"] --> LB["employee-api-loadbalancer<br/>Service type LoadBalancer"]
    LB --> LE["EndpointSlices for<br/>employee-api-loadbalancer"]
    CI["employee-api-service<br/>Service type ClusterIP"] --> CE["EndpointSlices for<br/>employee-api-service"]
    LE --> P["Eligible Employee API Pods<br/>label app: employee-api"]
    CE --> P
    I["Internal Kubernetes client"] --> CI
```

The arrows through EndpointSlices explain the **control and backend-selection information**, not literal additional network hops. An EndpointSlice is a Kubernetes API object describing backend endpoint IPs, ports and readiness; a network packet does not need to travel *through an EndpointSlice object*. A Service normally has associated EndpointSlices managed by the EndpointSlice controller. For these two Services, Kubernetes maintains **separate EndpointSlice sets associated with each Service** (even when both sets refer to the same Pods). Kubernetes networking rules/proxies use the information to forward traffic to an eligible backend Pod. A LoadBalancer may use node-level routing or other implementation mechanisms; the exact packet path depends on the cluster.

**Correct logical traffic flow for the Employee API LoadBalancer:**

```text
Windows request
   ↓
employee-api-loadbalancer Service (external entry)
   ↓
Kubernetes Service forwarding chooses an eligible backend
   ↓
Employee API Pod (matching app: employee-api)
```

The separate `employee-api-service` is **not an intermediate hop** in that flow. It is another Service that internal clients can use independently.

### T001c — How EndpointSlices identify the eligible Pods

The critical chain is:

```mermaid
flowchart TD
    A["Employee API Deployment creates Pods"] --> B["Pods have label<br/>app: employee-api"]
    S1["ClusterIP Service selector<br/>app: employee-api"] --> C["EndpointSlice controller finds matching Pods"]
    S2["LoadBalancer Service selector<br/>app: employee-api"] --> C
    B --> C
    C --> E1["EndpointSlices belonging to<br/>employee-api-service"]
    C --> E2["EndpointSlices belonging to<br/>employee-api-loadbalancer"]
    E1 --> F["Service networking selects eligible ready endpoints"]
    E2 --> F
    F --> G["Request reaches Employee API Pod"]
```

Here “eligible” generally means backend endpoints considered ready to receive traffic, subject to Service settings and implementation details. The EndpointSlice controller records endpoint readiness; kube-proxy (or an alternative dataplane) uses Service and EndpointSlice information to set up forwarding. **The Pods have labels; the Services have selectors; the EndpointSlices have backend endpoint information.**

Commands I can use to verify the two distinct Services and their EndpointSlices:

```powershell
kubectl get services -n default
kubectl get pods -n default -l app=employee-api -o wide
kubectl get endpointslices -n default -l kubernetes.io/service-name=employee-api-service
kubectl get endpointslices -n default -l kubernetes.io/service-name=employee-api-loadbalancer
```

These are **verification commands to rerun**, not claims that I captured their output during Day 41. The `kubernetes.io/service-name` label associates EndpointSlices with the specific Service. A ClusterIP Service and a LoadBalancer Service usually each get a ClusterIP internally; `type: LoadBalancer` adds external exposure and does not make it a reference to the other ClusterIP Service.

### T001d — Don't mix up these Services with Traefik's own LoadBalancer

Later in Day 41 I installed **another**, completely separate LoadBalancer Service named `traefik` in the `traefik` namespace. Its selector targets **Traefik Pods**, not Employee API Pods. The new architecture looks like:

```mermaid
flowchart TD
    A["Windows client<br/>localhost:80 + Host: employee.local"] --> B["Traefik LoadBalancer Service<br/>namespace: traefik"]
    B --> C["Traefik Pod<br/>Ingress Controller"]
    R["Ingress employee-api-ingress<br/>host/path → employee-api-service:8000"] -. "routing rules" .-> C
    C --> D["Employee API backend Service name<br/>namespace: default"]
    D --> E["Eligible Employee API Pod endpoints"]
    X["Old employee-api-loadbalancer"] -. "Separate direct entry route<br/>not used in this exercise" .-> E
```

This diagram shows **logical configuration and routing**, not guaranteed physical packet hops: Traefik may send backend traffic directly to Pod endpoint IPs depending on its provider configuration. The major distinction is that Traefik uses the **Ingress backend Service name**, whereas each Kubernetes Service uses **its own selector** to determine eligible Pods. Also, a normal Ingress backend Service must be in the **same namespace as the Ingress**; Traefik can run in a different namespace.

**My revision sentence:** *A LoadBalancer Service does not automatically call a separate ClusterIP Service. They can both select the same Pods independently, and Kubernetes tracks their backends through separate associated EndpointSlices. Traefik is different: its Ingress rule names a backend Service to route HTTP traffic.*

## T002 — Why I need an Ingress Controller

If I have Employee, Payroll and Orders APIs, I could give each application its own externally accessible LoadBalancer. But I can instead use a single shared entry point and route HTTP traffic by **hostname** or **path**. Ingress gives HTTP routing rules; it does not execute those rules on its own.

- **Ingress resource**: Kubernetes configuration describing the HTTP hostname/path and target Service.
- **Ingress Controller**: Running software that observes appropriate Ingress resources and actually handles incoming HTTP requests.
- **Traefik**: An existing application developed by others; in my exercise it acts as the Ingress Controller. It runs in a Pod just like my Employee API runs in Pods.
- **Traefik Service**: Exposes the Traefik Pod to traffic. My installed Chart made it a `LoadBalancer` Service.
- **Employee API Service**: Remains my existing `ClusterIP` backend, not replaced by Traefik.

```text
HTTP client --> Traefik LoadBalancer Service --> Traefik Pod
                                             --> inspect HTTP Host + path against Ingress rules
                                             --> employee-api-service (backend)
                                             --> Employee API Pod
```

The diagram is the *logical* route: Traefik may contact endpoint Pod IPs directly rather than passing every packet through the ClusterIP, depending on its configuration. I should not confuse an Ingress resource with an Ingress Controller Pod.

### T002a — The three easily-confused Kubernetes objects (my detailed explanation)

I originally grouped **Ingress**, **Ingress Controller**, and **IngressClass** together. I now separate them by what each one actually does:

| Item | Is it running software? | What does it do? | My concrete example |
|---|---|---|---|
| **Ingress** | **No.** It is a Kubernetes API resource/configuration. | Describes *which hostname and path should go to which backend Service*. | `employee-api-ingress` contains `host: employee.local`, `path: /docs`, `backend.service.name: employee-api-service`. |
| **Ingress Controller** | **Yes.** It is the software that implements the routing. | Watches eligible Ingress resources, configures itself, receives HTTP requests, and sends matching requests to backends. | My Traefik application runs in a Kubernetes Pod, managed by a Deployment. |
| **IngressClass** | **No.** It is another Kubernetes API resource. | Identifies the *kind of controller* intended to process an Ingress. | `IngressClass` named `traefik`, with controller `traefik.io/ingress-controller`; `ingressClassName: traefik` on my Ingress chooses it. |

**My own analogy:** The *Ingress* is the routing instruction sheet, the *IngressClass* identifies who should follow that sheet, and the *Traefik Ingress Controller* is the running application that reads the sheet and routes the actual requests.

The **Traefik LoadBalancer Service** is a fourth, different resource: it exposes the Traefik Pods to my computer. I do **not** need to replace my existing `employee-api-service` with a LoadBalancer; that ClusterIP remains a backend.

```mermaid
flowchart TD
    A["Windows / Thunder Client<br/>localhost:80 + Host: employee.local"] --> B["Traefik Service<br/>type: LoadBalancer"]
    B --> C["Traefik Pod<br/>running Ingress Controller"]
    I["IngressClass: traefik<br/>identifies controller"] -. "class selection" .-> C
    R["Ingress: employee-api-ingress<br/>host/path + backend Service"] -. "routing configuration" .-> C
    C --> D["employee-api-service<br/>ClusterIP, namespace default"]
    D --> E["Employee API Pods<br/>label app: employee-api"]
```

**Why not just use `LoadBalancer`?** My earlier `employee-api-loadbalancer` already exposes the Employee API directly. But if I have many APIs, Traefik can provide *one shared HTTP entry point*, then use hosts and paths to select different backend Services. Ingress does not itself supply a public IP or listen on a port; the running controller and its exposure Service do that.

**Important distinction when troubleshooting:** A configured Ingress resource is *not* the same thing as an Ingress Controller installed and running. I first installed Traefik; I still had to create `employee-api-ingress` before my app received requests.

## T003 — Helm and Charts: the comparison that initially confused me

I asked, “What template does a Helm Chart contain? We never used Helm for Employee API.” My corrected understanding:

| My Employee API | Installing Traefik |
|---|---|
| I wrote `deployment.yaml`, `service.yaml`, `configmap.yaml` and other YAML myself | Traefik maintainers already prepared a Chart containing Kubernetes manifest templates and values |
| I directly specified e.g. `replicas: 3` | A reusable template can contain a placeholder such as `{{ .Values.replicaCount }}` |
| I ran `kubectl apply -f ...` | I ran `helm install ...` |
| Kubernetes created my Deployment, Service and Pods | Kubernetes created the corresponding Traefik resources after Helm submitted the generated manifests |

Helm prepares a Chart by filling placeholders with its values and produces Kubernetes resources. In a simplified **illustrative** (not actual Traefik chart) example:

```yaml
# Template before Helm fills it in
spec:
  replicas: {{ .Values.replicaCount }}

# Example values configuration
replicaCount: 3

# Resulting manifest fragment
spec:
  replicas: 3
```

**Analogy I settled on:** We manually filled out the final forms for Employee API; Helm starts with reusable forms, fills the necessary details, and submits them to Kubernetes. **Kubernetes still creates and manages the Pods**. Helm is not sitting on the live HTTP request path.

I also asked whether `helm repo add` was like cloning my `cloud-genai-learning` Git repository. It is **not**. My repository stores source code, Dockerfile, YAML and notes; a Helm Chart repository is a place Helm can find packaged application installation configurations. `helm repo add` registers the repository; it does not clone application source code into my project.

### T003a — The installation flowchart I asked to preserve (with Employee API comparison)

Initially, a diagram saying "Helm CLI → Chart → Kubernetes → Traefik Deployment and Pod" confused me because I had never used Helm for Employee API. Here is my corrected step-by-step comparison, with **no Helm anywhere in the Employee API side**.

```mermaid
flowchart TD
  subgraph EMP["What I did for Employee API — manually written YAML"]
    E1["I wrote deployment.yaml and service.yaml"] --> E2["kubectl apply -f ..."]
    E2 --> E3["Kubernetes API receives finished manifests"]
    E3 --> E4["Deployment created → Employee API Pods run"]
    E3 --> E5["ClusterIP Service created → selects Employee Pods"]
  end
  subgraph TRAE["What Helm did for Traefik — reusable chart"]
    T1["I run helm install traefik traefik/traefik"] --> T2["Helm loads Traefik Chart<br/>templates + values"]
    T2 --> T3["Helm fills placeholders<br/>produces ordinary Kubernetes YAML"]
    T3 --> T4["Helm submits resource definitions to Kubernetes API"]
    T4 --> T5["Traefik Deployment created → Traefik Pod runs"]
    T4 --> T6["Traefik LoadBalancer Service created"]
    T4 --> T7["Traefik IngressClass created"]
  end
```

When I said, "Helm prepares Kubernetes resources — what is the Employee API equivalent?", the best answer is **I had already prepared my own finished YAML by hand**. Helm performs the *template-filling step only for the Traefik installation*. Both paths meet at the Kubernetes API; Kubernetes then creates/manages Deployments, Pods and Services.

A **Helm Chart** is not a copy of my Git repository or the source code for Traefik. It is a packaged set of reusable Kubernetes resource templates, default values and metadata. **`helm repo add`** makes that Chart source known to Helm; **`helm repo update`** refreshes the index; **`helm search repo`** displays available Charts; **`helm install`** actually deploys its rendered resources. Helm does **not** route the incoming HTTP traffic after Traefik starts.

### T003b — The actual YAML-template example I found confusing

My Employee API file already has a final value:

```yaml
# Employee API (written manually; kubectl apply)
metadata:
  name: employee-api
spec:
  replicas: 3
```

A *simplified illustration* of a generic Helm Deployment template (not a verbatim Traefik template) is:

```yaml
# A reusable template shipped in a Chart
metadata:
  name: {{ .Release.Name }}
spec:
  replicas: {{ .Values.replicaCount }}
```

If the release name is `traefik` and the values say `replicaCount: 1`, Helm fills the placeholders and produces finished YAML like `name: traefik`, `replicas: 1`. It then sends the resulting Kubernetes resources to the Kubernetes API. **The Kubernetes Deployment controller creates/maintains Pods**, not Helm itself. This was the missing link in the earlier diagram.

## T004 — Windows Helm installation troubleshooting

I installed Helm 4.3.2 with WinGet (installation confirmed), but `helm version` initially failed because PowerShell could not find the executable. I learned that *installed* and *discoverable through PATH* are different.

### Read-only checks I ran

```powershell
winget list --id Helm.Helm
where.exe helm
Get-ChildItem "$env:LOCALAPPDATA\Microsoft\WinGet\Links" -Filter "helm*"
$env:Path -split ';' | Select-String 'WinGet'
Get-ChildItem "$env:LOCALAPPDATA\Microsoft\WinGet\Packages" -Directory -Filter "*Helm*" -ErrorAction SilentlyContinue
Get-ChildItem "$env:LOCALAPPDATA\Microsoft\WinGet\Packages" -Filter "helm.exe" -Recurse
```

- `winget list` confirmed package `Helm.Helm` version **4.3.2** was installed.
- `where.exe helm` did not find a command on PATH.
- The WinGet `Links` folder check and PATH search returned no matching output.
- The packages directory contained `Helm.Helm_Microsoft.WinGet.Source_8wekyb3d8bbwe`.
- Recursive search found `helm.exe` under that package's `windows-amd64` folder.

### Temporary fix I tested successfully

```powershell
$helmDir = "$env:LOCALAPPDATA\Microsoft\WinGet\Packages\Helm.Helm_Microsoft.WinGet.Source_8wekyb3d8bbwe\windows-amd64"
$env:Path += ";$helmDir"
helm version
```

PowerShell printed `Version: v4.3.2`. `$helmDir` is a variable holding a directory path; `$env:Path` is a semicolon-separated list of directories searched for commands. `+=` appends the Helm directory to **this terminal session**. `helm version` verified the binary could now be executed. I did **not** establish a permanent user PATH fix during this exercise. A newly opened terminal might not inherit this temporary change.

## T005 — Inspect cluster and install Traefik with Helm

I confirmed my target before installing:

```powershell
kubectl config current-context  # docker-desktop
helm version                    # v4.3.2
```

My installation commands:

```powershell
helm repo add traefik https://traefik.github.io/charts
helm repo update
helm search repo traefik/traefik
helm install traefik traefik/traefik --namespace traefik --create-namespace
```

| Command | What I now understand |
|---|---|
| `helm repo add traefik URL` | Give the official Helm Chart repository the local alias `traefik` |
| `helm repo update` | Refresh metadata about available Chart packages |
| `helm search repo traefik/traefik` | Confirm that the Traefik Chart is available, without installing it |
| `helm install traefik traefik/traefik ...` | Install a release named `traefik` using the `traefik` Chart in the `traefik` repository |
| `--namespace traefik` | Target the Kubernetes namespace `traefik` for namespaced resources |
| `--create-namespace` | Create the `traefik` namespace if missing |

My search output identified **Traefik Chart `43.1.0`**, app version **`v3.8.0`**; `helm install` returned release `traefik`, namespace `traefik`, `STATUS: deployed`, revision 1. The Chart and application versions differ because the Chart packages and configures the application; they aren't the same thing.

### T005a — Namespace question

I asked whether `traefik` is another namespace like `default`. **Yes**. My Employee API is in `default`, while the Traefik Deployment, Pods and namespaced Service were installed in `traefik`. They are still in the **same** Docker Desktop cluster. An Ingress resource in `default` can be reconciled by Traefik even though the controller itself runs in `traefik`. The Ingress backend Service referenced by a normal Kubernetes Ingress must be in the Ingress's namespace.

```text
Docker Desktop Kubernetes cluster
├── Namespace: default
│   ├── Employee API Deployment + Pods
│   ├── employee-api-service (ClusterIP)
│   └── employee-api-ingress (Ingress)
└── Namespace: traefik
    ├── Traefik Deployment + Pod
    └── traefik Service (LoadBalancer)

IngressClass traefik = cluster-scoped (neither namespace)
```

### T005b — Verify everything actually exists

```powershell
helm list -n traefik
kubectl get pods -n traefik
kubectl get services -n traefik
kubectl get ingressclass
kubectl get namespace
```

My observations: the Helm release was `deployed`; the Traefik Pod was `1/1 Running`; Traefik Service was of type `LoadBalancer` with ClusterIP `10.103.174.147`, external `localhost`, and port mappings `80:31693/TCP` and `443:31141/TCP`; IngressClass was named `traefik` with controller `traefik.io/ingress-controller` and marked `(default)`. The namespace `traefik` appeared as `Active`.

I asked why IngressClass was already associated with Traefik despite me never writing its YAML. **The Chart's installation supplied that Kubernetes resource**. `ingressClassName: traefik` tells Kubernetes/Traefik which controller handles an Ingress; it does not select Employee API.

### T005c — Namespace, IngressClass and the default IngressClass (my confusion)

`--namespace traefik --create-namespace` really created a **new Kubernetes namespace** named `traefik` alongside `default`. It is not a new cluster. I confirmed this with `kubectl get namespace`. The Traefik Pod and Service are in `traefik`; Employee API and my Ingress are in `default`; `IngressClass` is **cluster-scoped**, so it is not inside either namespace.

I noticed that `kubectl get ingressclass` already showed **`traefik (default)`** after `helm install`, even though I hadn't made an IngressClass YAML file. That happened because the **Traefik Helm Chart installed the IngressClass for me**. The `(default)` annotation means Kubernetes can use it as the default class when an Ingress omits the class, subject to cluster configuration. I still set `ingressClassName: traefik` explicitly so the intended controller is easy to see.

**Class is not backend:** `ingressClassName: traefik` selects which controller should interpret my Ingress. It does *not* select Employee API Pods or name an Employee API Service; the `backend` section of the Ingress does that.

## T006 — How exactly does Traefik find Employee API?

I questioned what replaces `selector: app: employee-api` for the Traefik → Employee API step.

The answer is **the Ingress's backend Service name**, not another selector:

```yaml
backend:
  service:
    name: employee-api-service
    port:
      number: 8000
```

The Ingress controller takes a matching HTTP request and uses that backend Service declaration. Then the Employee API Service (using its selector) identifies its application Pods. `ingressClassName: traefik` identifies the controller; `backend.service.name` identifies the backend.

### T006a — Three different destination-selection mechanisms, side by side

I compared two Services with the same `selector: app: employee-api` and assumed the LoadBalancer Service must reach the ClusterIP Service through matching selectors. **That was incorrect.** Both Kubernetes Services separately match **Employee API Pod labels**. Neither Service uses the other's selector to find it. **I documented the complete original mistaken flow, separate EndpointSlice sets, corrected routing and verification commands in T001a–T001d.**

| Where traffic is being routed | Which configuration supplies the destination? | Example |
|---|---|---|
| LoadBalancer Service → Employee API Pods | `Service.spec.selector` matches **Pod labels** | `app: employee-api` |
| ClusterIP Service → Employee API Pods | `Service.spec.selector` matches **Pod labels** | `app: employee-api` |
| Traefik controller → Employee API backend | Ingress **backend Service name + port** | `name: employee-api-service`, `port: 8000` |
| Ingress resource → correct controller | **IngressClass name** | `ingressClassName: traefik` |

```mermaid
flowchart LR
  L["employee-api-loadbalancer<br/>selector app: employee-api"] --> P["Employee Pods<br/>label app: employee-api"]
  S["employee-api-service<br/>ClusterIP; same selector"] --> P
  T["Traefik Pod"] --> R["Ingress backend:<br/>employee-api-service:8000"] --> S
```

This is a logical diagram: with its usual Kubernetes provider configuration Traefik can send requests directly to healthy backend Pod endpoints, rather than always forwarding to the Service's ClusterIP. The **Ingress backend still names the Service**, and the Service/EndpointSlices define eligible endpoints.

## T007 — My first working Ingress YAML (host-based rule)

I created `01-python-fastapi/k8s/ingress.yaml`:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: employee-api-ingress
  namespace: default
spec:
  ingressClassName: traefik
  rules:
    - host: employee.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: employee-api-service
                port:
                  number: 8000
```

Interpretation:

- `host: employee.local`: match HTTP requests addressed to that hostname (not any hostname merely *starting with* that string).
- `path: /`: `/` is the start of the URL **path after the hostname and any port**, not the string after `http://`.
- `pathType: Prefix`: match `/` and normal paths under it such as `/docs`, `/health`, `/employees/123`.
- `backend.service.name`: point to the existing ClusterIP `employee-api-service` in the `default` namespace.
- `port.number: 8000`: point to the **Service port**, not a NodePort.

I initially asked if I could choose just `employee` rather than `employee.local` in both the Ingress hostname and HTTP header. For a local matching exercise a single-label hostname can work; suffix `.local` is not required by Traefik. Since `.local` has mDNS meaning, `.test` is a clearer reserved suffix for illustrative future local examples. I kept `employee.local` because it was already working. **A hostname used in an Ingress is not automatically a DNS record.**

## T008 — URL breakdown, Host header and Thunder Client

I had trouble separating the address I connect to from the HTTP hostname Traefik matches. This example made it clear:

```text
http://employee.local/docs
└http┘ └── hostname ──┘└path┘

Actual local test URL: http://localhost/docs
HTTP header override: Host: employee.local
```

- `http://` is the protocol.
- `employee.local` is a hostname.
- `/docs` is the URL path.
- The `Host` HTTP request header tells the server which hostname the client intends to access.
- `Host: employee.local` is a normal header *name/value pair*, but not JSON. HTTP itself gives `Host` standard semantics.
- `Accept` says which response format the client accepts; `User-Agent` identifies the client software; a custom header does not automatically become an Ingress routing key.

My test command:

```powershell
curl.exe -i -H "Host: employee.local" http://localhost/docs
```

Breakdown: `curl.exe` sends an HTTP request; `-i` includes response headers; `-H` overrides/adds the Host header; `http://localhost/docs` connects to Traefik through Docker Desktop's local exposed LoadBalancer and requests `/docs`. **`localhost` is the destination for the connection, but `employee.local` is the logical HTTP host used by Ingress matching.**

I tried Thunder Client instead:

```text
GET http://localhost/docs
Headers tab:
  Host = employee.local    [enabled]
```

I expected Thunder Client to show an automatically added Host header, but it didn't. I learned the client normally derives the Host header from the URL internally, yet its Headers UI need not show auto-generated headers. After manually adding `Host: employee.local`, Thunder Client's request log showed that header. In a browser, reaching `http://employee.local/docs` directly would require appropriate hostname resolution to the Traefik endpoint, not merely an Ingress YAML entry.

## T009 — Why my first requests returned 404 (a real error I fixed)

My terminal was initially at `PS C:\Users\Admin>`, where I ran:

```powershell
kubectl apply -f .\k8s\ingress.yaml
# error: the path ".\\k8s\\ingress.yaml" does not exist
```

I mistakenly assumed the YAML path was independent of the current folder. The relative path `./k8s/ingress.yaml` is resolved **relative to PowerShell's current working directory**. From `C:\Users\Admin`, Kubernetes could not load the file and **no Ingress had been created**.

Traefik was reachable from Thunder Client but returned `404 page not found` because no matching route had yet been installed. Manually adding the correct HTTP Host header alone was not enough.

After switching to my real project folder:

```text
C:\Raja\Learning\python\new learning\01-python-fastapi
```

I ran:

```powershell
kubectl apply -f .\k8s\ingress.yaml
# ingress.networking.k8s.io/employee-api-ingress created
```

Thunder Client with `Host: employee.local` and URL `http://localhost/docs` then returned **HTTP 200 OK**, including Swagger HTML from my app. This demonstrated that **Traefik controller installation alone does not create application routes**; an Ingress rule has to exist and match the request.

## T010 — Prefix vs Exact, and how path matching works

I initially thought `path: /` meant directly after the `http://` part; I corrected this: the path starts after the hostname and optional port. Under Kubernetes `pathType: Prefix`, matching is based on path segments:

| Ingress path | Request path | Match? | Explanation |
|---|---|---|---|
| `/` Prefix | `/docs` | Yes | Root prefix matches normal paths |
| `/employees` Prefix | `/employees` | Yes | Exact segment |
| `/employees` Prefix | `/employees/123` | Yes | Child segment |
| `/employees` Prefix | `/employeesXYZ` | No | Not a whole path segment |
| `/docs` Exact | `/docs` | Yes | Entire path matches |
| `/docs` Exact | `/docs/extra` | No | Exact means no extra path |

Ingress normally forwards the original path; a path match **doesn't automatically strip or rewrite** the URL. So if a route forwards `/employees/123`, the receiving application must support that path (unless rewriting has been explicitly configured).

## T011 — My final tested Ingress: two Exact paths

Instead of building a second Payroll API just to repeat the same deployment concepts, I updated the existing `ingress.yaml` to test **two paths on the same service**:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: employee-api-ingress
  namespace: default
spec:
  ingressClassName: traefik
  rules:
    - host: employee.local
      http:
        paths:
          - path: /docs
            pathType: Exact
            backend:
              service:
                name: employee-api-service
                port:
                  number: 8000
          - path: /openapi.json
            pathType: Exact
            backend:
              service:
                name: employee-api-service
                port:
                  number: 8000
```

I applied the update:

```powershell
kubectl apply -f .\k8s\ingress.yaml
# ingress.networking.k8s.io/employee-api-ingress configured
```

`configured` means **an existing resource was updated**, whereas `created` means it didn't exist previously.

I tested these through Thunder Client, with `Host: employee.local` enabled:

| URL | Result seen | My explanation |
|---|---|---|
| `http://localhost/docs` | **200 OK**, Swagger HTML | `/docs` Exact rule matched and Employee API served it |
| `http://localhost/openapi.json` | **200 OK**, OpenAPI JSON | `/openapi.json` Exact rule matched and Employee API served it |
| `http://localhost/health` | **404 Not Found**, `404 page not found` | No `/health` Ingress rule; Traefik did not route it to the backend |

This distinction matters: the first 404 before applying YAML and the `/health` 404 after limiting paths are both Ingress routing issues, but for different reasons. A 404 coming **from an application** after successful routing is a separate scenario. The body and routing configuration help diagnose which layer responded.

```text
Thunder Client: localhost:80, Host=employee.local
   |
   v
Traefik LoadBalancer --> Traefik Pod --> Ingress rule check
                                          |-- /docs (Exact) --------> employee-api-service --> Pod --> 200
                                          |-- /openapi.json (Exact) -> employee-api-service --> Pod --> 200
                                          '-- /health (no match) ----> Traefik 404
```

## T012 — What one shared Ingress can do (concept only)

We discussed future applications but did **not** deploy Payroll or Orders APIs:

```text
https://api.example.test/employees --> Employee Service --> Employee Pods
https://api.example.test/payroll   --> Payroll Service  --> Payroll Pods
https://api.example.test/orders    --> Orders Service   --> Orders Pods
                         ^
                     Traefik shared entry point
```

A single Traefik entry point can choose different Services based on host/path rules. If I deploy more microservices later, this same pattern will be useful. No need to create a second fictional API now simply to repeat concepts.

## T013 — Practical command reference

```powershell
# Validate the cluster and Helm
kubectl config current-context
helm version

# Manage/retrieve Chart metadata
helm repo add traefik https://traefik.github.io/charts
helm repo update
helm search repo traefik/traefik

# Install Traefik chart
helm install traefik traefik/traefik --namespace traefik --create-namespace

# Inspect controller, namespace and ingress class
helm list -n traefik
kubectl get namespace
kubectl get pods -n traefik
kubectl get services -n traefik
kubectl get ingressclass

# From 01-python-fastapi folder: install/update own Ingress
Test-Path .\k8s\ingress.yaml
kubectl apply -f .\k8s\ingress.yaml
kubectl get ingress -n default

# Send request to local Traefik with HTTP hostname override
curl.exe -i -H "Host: employee.local" http://localhost/docs
curl.exe -i -H "Host: employee.local" http://localhost/openapi.json
curl.exe -i -H "Host: employee.local" http://localhost/health
```

## T014 — My lessons and common mistakes to avoid

1. I must verify `kubectl config current-context` before installing Kubernetes resources. I used `docker-desktop`, not any other cluster.
2. `Service.selector` matches Pod labels. My LoadBalancer and ClusterIP Services were **not chained together**: each had its own associated EndpointSlices and could independently select the same Pods. I preserved my original wrong assumption and the corrected diagrams in T001.
3. Ingress `backend.service.name` identifies a Service; it is not the same kind of selector as Service-to-Pod routing.
4. Ingress YAML defines rules; Traefik's running Pod acts on them. Installing Traefik alone does not automatically route to Employee API.
5. Helm Charts are ready-made *templates and values* for Kubernetes resources. **We did not use Helm for Employee API**; we applied handwritten YAML.
6. Namespace `traefik` contains controller workloads; namespace `default` contains Employee API and its Ingress; IngressClass is cluster-scoped.
7. `Host: employee.local` is a standard HTTP request header and ordinary name/value pair, not a JSON object. Thunder Client need not show automatically generated Host headers in its editor.
8. Sending to `localhost` gets the request to Traefik. Setting Host to `employee.local` lets Traefik match the hostname in the rule; it does not configure DNS.
9. `path: /` starts at the URL path after hostname; `Prefix` handles segments, while `Exact` accepts only the specified path.
10. A path can reach Traefik but still return 404 when no Ingress rule matches. An app-level 404 is different.
11. A relative PowerShell file path is resolved against the current working directory. My initial `kubectl apply` failure was due to running it from `C:\Users\Admin`.
12. I learned the practical meaning of `created` versus `configured` when applying resources.
13. Helm installation success and shell `PATH` setup are different. I fixed Helm for **one PowerShell session**, not permanently.
14. Deploying Payroll just to prove another backend is **not required yet**. We can build on this when we work with multiple applications later.

## T014a — Specific doubts I raised, and where I wrote the resolutions

| My question or confusion | Where I answered it in these notes |
|---|---|
| What is an Ingress? What is an Ingress Controller? What is Traefik? | T002 and detailed T002a table/diagram |
| What is IngressClass, and why did Helm create it automatically? | T002a and T005c |
| Why did I think LoadBalancer routes *through* the separate ClusterIP Service, and what corrected this? | **T001a–T001d (original mistaken diagram, separate EndpointSlices, corrected flow, commands)** and T006a |
| How does Traefik know which backend Service to use? | T006, T006a and T007 backend YAML |
| What is a Helm Chart, and what YAML does it contain? | T003 and T003b |
| We never used Helm for Employee API; why compare them? | T003a flowchart, T003b example |
| How do `helm repo add/update/search/install` differ? Is it like my Git repo? | T003, T003a and T005 |
| Is `traefik` a new namespace like `default`? | T005a and T005c |
| What do LoadBalancer port 80 and `localhost` mean? | T005b, T002a and T008 |
| What exactly is the HTTP Host header? Is it a key/value? | T008 |
| Why does Thunder Client not show Host automatically? | T008 |
| Why `localhost` in request URL but `employee.local` in Host? | T008 |
| Can I use `employee` instead of `employee.local`? | T007 |
| Does `path: /` mean after `http://`? What is `Prefix`/`Exact`? | T007 and T010 |
| Why did I initially get 404 despite setting Host? | T009 incorrect working directory and unapplied YAML |
| Why were `/docs` and `/openapi.json` 200, but `/health` 404? | T011 test results and flow |
| Do we need to deploy Payroll API today? | T012; we decided no |

## T015 — Screenshot coverage and audit

My Excel workbook is the *visual review resource*: it embeds the available original Day 41 screenshots under their learning topics and provides a screenshot index. Markdown intentionally contains **no pasted original screenshots**. The workbook covers Helm troubleshooting, repository/chart retrieval, successful controller installation, namespace/IngressClass output, YAML editing and apply errors, Thunder Client Host header setup, first HTTP 200, updated Exact path rules and all three final HTTP tests. I have not invented a screenshot for any topic. The screenshot index documents all available images and their source filenames.

**Day 41 completed.** My final verified test results were `/docs` → 200, `/openapi.json` → 200, and `/health` → 404 through Traefik with `Host: employee.local`.
