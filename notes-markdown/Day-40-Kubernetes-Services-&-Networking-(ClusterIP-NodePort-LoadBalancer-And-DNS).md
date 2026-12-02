# Day 40 — Kubernetes Services & Networking

**My learning lab:** FastAPI Employee API on Docker Desktop Kubernetes, Windows 11 / PowerShell  
**What I wanted to learn:** Enough networking to understand Kubernetes Services and troubleshoot normal communication problems, without going deep into subnetting, routing protocols or the OSI model.

I first learned the networking basics, then tested three Kubernetes Service types using the same three Employee API Pods. Finally, I created a temporary BusyBox Pod and confirmed that Kubernetes DNS and in-cluster HTTP communication work.

> **Quick picture:** IP = destination address; port = application entry point; DNS = find an IP from a name; Kubernetes Service = stable address that forwards connections to eligible Pods. A LoadBalancer provides an additional entry point from outside the cluster.

**Screenshot convention:** S001–S012 refer to original screenshots in the accompanying Excel workbook. Screenshots are not pasted into this Markdown. The actual configuration and tested output are distinguished from *teaching examples*.

---

## T001 — Networking basics: IP, port and localhost

### What is a network?

A network lets computers and applications exchange information. When I open a web page, use an API, or send an MQTT message, information has to travel between programs over a network.

### What is an IP address?

An **IP address** identifies a network destination/interface used to deliver packets. For basic learning, I can think of it as the address of a computer on a network.

For example, `192.168.1.10` is an **illustrative private IPv4 address**, not one of my observed Employee API Pod addresses.

In Kubernetes, each regular Pod normally receives its own IP address. The Service also has a separate IP address. I later checked both in my actual cluster (S001).

### What is a port?

A **port** identifies which network-facing application/connection endpoint on the destination should receive traffic. For example, several applications can run on one computer:

| Example destination | Meaning |
|---|---|
| `192.168.1.10:8000` | Application listening on TCP port 8000 |
| `192.168.1.10:9000` | Another application listening on TCP port 9000 |
| `192.168.1.10:1883` | An MQTT listener, if one is configured there |

My original explanation was: *Two applications can run on the same computer/IP, but they normally use different ports. If I call port 8000, I reach the application listening on that port.* That is the correct basic idea. A useful technical qualification is that the unique binding involves **IP address + port + transport protocol**; specialised socket-sharing configurations exist, but I do not need to study them now.

**Analogy:** IP address = building address; port = room or reception counter inside the building.

### What is localhost?

`localhost` means **the computer/network environment making the request**. It commonly maps to IPv4 `127.0.0.1` and can also use IPv6 `::1`.

On my Windows computer, `http://localhost:30080/health` refers to a local Windows entry point. Inside a Pod, `localhost` refers to that Pod's network namespace, **not** Windows. Containers in the same Pod share its network namespace.

### How do I read a URL?

Example (illustrative): `http://192.168.1.10:8000/health`

| Part | Meaning |
|---|---|
| `http` | Application protocol used for the request |
| `192.168.1.10` | Destination IP address |
| `8000` | Destination TCP port |
| `/health` | Path handled by the web application |

Later, our real FastAPI health endpoint returned `{"status":"healthy","service":"new-learning-api"}`.

```mermaid
flowchart LR
    A[Client] -->|IP identifies destination| B[Computer or network endpoint]
    B -->|TCP port 8000| C[Employee API listener]
    C -->|HTTP GET /health| D[Health response]
```

---

## T002 — Client, server, TCP, HTTP, MQTT and DNS

### Client and server

A **client** initiates communication. A **server** listens for and handles requests. The same program can be a client in one interaction and a server in another.

In my lab, Windows `curl.exe` or BusyBox `wget` is the client; the FastAPI application is the HTTP server.

### TCP versus HTTP — the analogy that helped me

I originally explained:

- **TCP** — the courier service carrying the letter.
- **HTTP** — what is written in the letter.

The improved version is:

- **TCP** provides a reliable, ordered byte stream between endpoints. It is the *courier/transport*.
- **HTTP** defines the *rules for the message exchange*: request methods such as `GET`, paths such as `/health`, headers, status codes such as 200, and response bodies. The body can contain JSON, HTML and other content.

The distinction matters because someone may say **"communicates over TCP"** and someone else may say **"communicates over HTTP"**. Both can be correct: they are talking about **different layers**.

| Example | Application-level protocol | Transport |
|---|---|---|
| Our Employee API, HTTP/1.1 | HTTP | TCP |
| MQTT client to broker | MQTT (topics, messages, QoS rules) | Usually TCP |
| SQL Server client | TDS | Usually TCP |
| Common OPC UA binary connection | OPC UA Binary | TCP |
| Typical DNS query | DNS | Commonly UDP; TCP is also used |

This table shows **common combinations**, not every possible transport. For example, HTTP/3 uses QUIC over UDP.

My answer to the MQTT question was essentially correct: **MQTT specifies topics and the messaging protocol, while TCP carries the data reliably.** An important correction is that MQTT does **not** prescribe my application's JSON or business payload schema; the publisher and consumer decide that content.

### Why people sometimes say "TCP communication" instead of HTTP

A device application might use a **custom command format directly on TCP**, with no HTTP API at all. In that case, TCP transports bytes and the application defines its own messages. The phrase "we use TCP" is useful but does not, by itself, describe the business message format.

```mermaid
flowchart TD
    A[HTTP request: GET /health] --> B[TCP: reliable transport]
    C[MQTT topic and message] --> B
    B --> D[IP: network addressing and packet delivery]
```

### What is DNS?

**Domain Name System (DNS)** translates a name to an IP address. I don't have to remember a numeric IP if I can use an appropriate name. Inside Kubernetes, a Pod can often use the name `employee-api-service` rather than a Pod IP. The detailed DNS exercise is in T007.

---

## T003 — Pod IP versus Service IP

### Why are there two addresses?

My Employee API Deployment runs three replicas. I observed these actual Pod IPs on Docker Desktop:

| Pod suffix | Pod IP | Node |
|---|---|---|
| `266dg` | `10.1.0.118` | `docker-desktop` |
| `sjwzn` | `10.1.0.121` | `docker-desktop` |
| `w5l7x` | `10.1.0.116` | `docker-desktop` |

The actual Service `employee-api-service` had **ClusterIP `10.105.206.127`**, **port `8000/TCP`** and selector **`app=employee-api`** (S001).

**Pod IP:** identifies one particular Pod. If Kubernetes replaces a Pod, its new IP may change.

**Service ClusterIP:** identifies the stable internal Service endpoint. It normally stays the same when Pods restart, get replaced, or the Deployment rolls out. A Service is an API resource and **does not restart like a Pod**. If the Service itself is deleted and recreated, its ClusterIP may change unless managed explicitly.

When another Pod calls `employee-api-service:8000`, it does **not need to know which Pod currently has `10.1.0.118`**.

```mermaid
flowchart TD
    A[Another Pod] -->|employee-api-service:8000| S[Service ClusterIP 10.105.206.127]
    S --> P1[Pod 10.1.0.118]
    S --> P2[Pod 10.1.0.121]
    S --> P3[Pod 10.1.0.116]
```

> **Correction I want to remember:** DNS does not select a specific Pod. DNS looks up the **Service IP**. Kubernetes Service networking uses eligible endpoints to forward the connection to a Pod. The Service does not promise one different Pod per HTTP request; connection reuse and implementation details matter.

---

## T004 — ClusterIP, Service selectors, EndpointSlices and routing

### What exactly is ClusterIP?

**ClusterIP is the default Service type in Kubernetes.** It gives a Service an internal virtual IP and port that applications inside the cluster can use. A ClusterIP is not normally directly reachable from my Windows laptop outside that cluster.

My existing `employee-api-service` used:

```yaml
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

The fragment above shows the relevant Service structure and matches the configuration we discussed. I **did not create it anew on Day 40**; it already existed.

### My question: Does Service take care of everything, or are selector and EndpointSlice separate resources?

I initially assumed that creating a Service automatically handles selection and routing. That was correct. The distinction is:

| Component | Separate API resource? | Role |
|---|---|---|
| **Service** | Yes | Stable network access point and configuration |
| **Selector** | **No**; field in the Service | Matches Pod labels such as `app: employee-api` |
| **EndpointSlice** | **Yes** | Records backend addresses, ports and conditions such as readiness |
| **Service routing** | **Not another Service object** | Networking implementation that forwards connections using Service endpoint information |

For a conventional Service **with a selector**, Kubernetes automatically maintains EndpointSlices. I don't normally create EndpointSlice YAML myself. Some Services without selectors use different endpoint management and are outside this lesson.

### My real EndpointSlice check

```powershell
kubectl get endpointslices -l kubernetes.io/service-name=employee-api-service
```

Observed (S002): `employee-api-service-cwqg7`, port 8000, addresses `10.1.0.118`, `10.1.0.116`, `10.1.0.121`.

A list of endpoint IPs alone doesn't show their individual **Ready** conditions. For that I can use:

```powershell
kubectl describe endpointslices -l kubernetes.io/service-name=employee-api-service
```

### How readiness fits in

A Pod can be `Running` but **Not Ready**. For ordinary new Service traffic, its unready endpoint is normally excluded. A readiness probe controls traffic eligibility; it does not restart the container. If all endpoints become unready, the Service name and ClusterIP may still exist but have no eligible application backends.

This connects to **Day 36 (readiness probes)** and **Day 38 (HPA)**: HPA changes replica count, while Service networking chooses eligible destinations. Neither Service routing nor ordinary cloud LoadBalancers automatically picks the Pod with the least CPU utilisation.

### What does `-o wide` mean?

I asked this after seeing extra fields:

```powershell
kubectl get pods -o wide
kubectl get service employee-api-service -o wide
```

- `-o` = **output format**.
- `wide` = **extra columns**, often including Pod IP, Node, Service selector, etc.
- `-o yaml` / `-o json` show structured resource details.
- `kubectl describe` shows human-readable details and often events.

`-o wide` **only changes display**, not Kubernetes resources. S001 shows the real output.

```mermaid
flowchart TD
    A[Apply Service YAML] --> B[Service resource with selector]
    B --> C[EndpointSlice controller tracks matching Pod endpoints]
    C --> D[Service networking sends new connections to eligible Pods]
    E[Pod readiness changes] --> C
```

---

## T005 — NodePort: what it adds, what each port means and my test

### Why NodePort?

ClusterIP is for normal internal access. **NodePort** also exposes a Service through a configured port on Kubernetes Nodes, if the network allows the client to reach that Node.

In Docker Desktop, I could reach the NodePort through **Windows `localhost`**, without running a separate `kubectl port-forward` tunnel.

### What I actually saved: `k8s/nodeport-service.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: employee-api-nodeport
spec:
  type: NodePort
  selector:
    app: employee-api
  ports:
    - port: 8000
      targetPort: 8000
      nodePort: 30080
      protocol: TCP
```

See S003 for the original file.

### The three port fields — a distinction I initially found confusing

| YAML field | What it means in simple English | Actual value |
|---|---|---|
| `nodePort` | Port exposed on a Kubernetes Node for access through that Node | `30080` |
| `port` | Port on **this particular Kubernetes Service** for in-cluster clients | `8000` |
| `targetPort` | Destination port **on the selected Pod**, where FastAPI must already listen | `8000` |
| `protocol` | Transport protocol used by this Service port | `TCP` |

The two `8000` values look redundant but have **different purposes**. They are the same number only because we chose them that way.

**My clarification:** `targetPort: 8000` does **not** tell FastAPI to start listening on 8000. FastAPI/Uvicorn is already configured to listen there. The Service simply forwards the connection to that port.

### Teaching example — deliberately use different numbers

This was **never applied**. It is how I finally understood the fields:

```yaml
metadata:
  name: employee-api-nodeport
spec:
  type: NodePort
  selector:
    app: employee-api
  ports:
    - port: 9000
      targetPort: 8000
      nodePort: 30080
      protocol: TCP
```

- A Windows client could still use the NodePort entry `localhost:30080` in our supported Docker Desktop setup.
- Another Pod could use `http://employee-api-nodeport:9000/health`.
- Kubernetes would send the connection to an Employee API Pod on `:8000`.

```mermaid
flowchart TD
    X[Windows client] -->|Node IP:30080| N[NodePort entry]
    Y[In-cluster client] -->|employee-api-nodeport:9000| S[Service entry port 9000]
    N --> P[Eligible Employee API Pod:8000]
    S --> P
```

This is a **logical diagram**. NodePort traffic can be forwarded directly to an endpoint; there isn't necessarily a standalone process at each Service hop.

### My question: When I say "the Service port", which Service?

We actually have **three separate Service objects**, all selecting the same application Pods:

| Name | Service type | Internal Service port |
|---|---|---|
| `employee-api-service` | ClusterIP | `8000` |
| `employee-api-nodeport` | NodePort | `8000` |
| `employee-api-loadbalancer` | LoadBalancer | `8000` |

When I edit `metadata.name: employee-api-nodeport`, the `port:` field belongs to **that** Service. It does **not** change the separate `employee-api-service` resource. This was one of the explanations that made the three ports clear to me.

### Actual commands and results

Ran from PowerShell in `01-python-fastapi`:

```powershell
kubectl apply --dry-run=server -f .\k8s\nodeport-service.yaml
kubectl apply -f .\k8s\nodeport-service.yaml
kubectl get services -o wide
curl.exe -i http://localhost:30080/health
```

Actual observations:

1. Server dry run: `service/employee-api-nodeport created (server dry run)`.
2. Actual apply: `service/employee-api-nodeport created`.
3. Service: **NodePort**, **ClusterIP `10.98.214.239`**, **`8000:30080/TCP`**, selector `app=employee-api` (S004).
4. Windows `curl.exe` returned **HTTP/1.1 200 OK** and `{"status":"healthy","service":"new-learning-api"}` (S005).

A **NodePort Service also has a ClusterIP**. `8000:30080/TCP` displays Service port 8000 and nodePort 30080. No new Employee API Pods were created by applying the Service; the selector pointed to the existing three.

### NodePort does not mean the same Pod receives every request

NodePort uses Kubernetes Service routing and eligible endpoints too. It does not select the least busy Pod automatically. A Pod that becomes Not Ready is normally excluded from **new** ordinary Service traffic, just as with ClusterIP.

---

## T006 — LoadBalancer: what it actually adds and my practical test

### Why LoadBalancer if NodePort already exposes the application?

I initially thought a LoadBalancer was needed because NodePort might always use one Pod. That was **incorrect**. NodePort already has Service routing to eligible Pods.

The principal reason is a **stable managed external entry point that need not depend on a client knowing one specific Node address**.

Example (addresses are illustrative):

- NodePort client: `http://192.168.1.10:30080/employees` — depends on reaching that Node IP.
- LoadBalancer client: `http://34.120.10.20:8000/employees` — reaches the external load balancer's address.

I asked: *But both are IP addresses. What's the benefit?* The answer is **resilience and simpler access**, not automatically getting a memorable name. A DNS name such as `employees.example.com` can separately point to either entry point. A cloud LoadBalancer does not automatically give my application a custom domain.

### External LoadBalancer vs internal Kubernetes Service routing

These can be two stages of traffic handling, depending on the platform:

1. **External LoadBalancer:** receives outside connections and chooses an available backend, often a healthy Node (some implementations target Pods directly).
2. **Kubernetes Service routing:** sends connections to eligible application Pod endpoints.
3. **HPA:** a separate controller that changes how many application Pods are requested based on metrics; it is not a request router.

```mermaid
flowchart TD
    A[External client] --> B[Cloud LoadBalancer entry IP]
    B --> C[Healthy Node or direct backend]
    C --> D[Service routing where used]
    D --> E[Ready Employee API Pod]
    H[HPA] -.controls number of replicas.-> E
```

**Ready doesn't mean least busy.** A ready Pod using 80% CPU might still receive connections while another ready Pod uses 20%. Different load-balancing implementations may apply different distribution algorithms; the default Service does not simply measure each Pod's free CPU.

### What happens if a Node goes down?

I asked: *If all three Pods are on one Node, what can the external LoadBalancer do when that Node fails?*

**It cannot make an unavailable application available by itself.**

- **Scenario A — 3 Pods all on Node 1:** If Node 1 fails, all 3 Pods become unavailable. The LB has no working app backend. Kubernetes might later schedule replacement Pods on another available suitable Node.
- **Scenario B — Pods spread over Nodes 1, 2 and 3:** If Node 1 fails, Pods on Nodes 2 and 3 can continue serving requests. A properly configured LB or Service networking routes to the surviving healthy backends.

```mermaid
flowchart LR
    LB[LoadBalancer] --> N1[Node 1 DOWN: Pod 1 lost]
    LB --> N2[Node 2 UP: Pod 2 Ready]
    LB --> N3[Node 3 UP: Pod 3 Ready]
```

This is **high availability**, not something a LoadBalancer can guarantee alone. For critical production-style applications, spreading replicas across Nodes (sometimes zones) is common. Kubernetes supports topology spread constraints / anti-affinity. My Docker Desktop lab has **one Node**, so three replicas here do not survive that Node failing. I did not configure multi-node scheduling in this exercise.

### My actual `k8s/loadbalancer-service.yaml`

```yaml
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
      protocol: TCP
```

See S006. We intentionally omitted `nodePort`: Kubernetes can allocate one automatically for a LoadBalancer Service when configured to do so.

### Actual implementation and result

```powershell
kubectl apply --dry-run=server -f .\k8s\loadbalancer-service.yaml
kubectl apply -f .\k8s\loadbalancer-service.yaml
kubectl get services -o wide
curl.exe -i http://localhost:8000/health
```

Observed (S007–S009):

- Dry run and real apply both succeeded, creating `employee-api-loadbalancer`.
- Type `LoadBalancer`, **ClusterIP `10.98.195.150`**, **EXTERNAL-IP `localhost`**.
- `PORT(S)` showed **`8000:31490/TCP`**. Kubernetes automatically assigned additional NodePort `31490` for this LoadBalancer Service.
- Windows `curl.exe -i http://localhost:8000/health` returned **HTTP 200** with the same Employee API health JSON.

**Important:** Docker Desktop's `localhost` exposure is for local development, not a public GCP external IP. If the local implementation didn't support LoadBalancer Services, `EXTERNAL-IP` could stay `<pending>`.

### My key confusion: How does `localhost` know whether I want NodePort or LoadBalancer?

`localhost` is just the **Windows computer's own destination address**, not a Kubernetes Service name. The **port on the Windows entry point** distinguishes these tests:

| URL in Windows | What we tested | Which Service it maps to in our setup |
|---|---|---|
| `http://localhost:30080/health` | NodePort access | `employee-api-nodeport` |
| `http://localhost:8000/health` | Docker Desktop LoadBalancer access | `employee-api-loadbalancer` |

Those are **different listening/forwarding entry points**. Docker Desktop makes the relevant local traffic reachable into its Kubernetes environment. It is possible for a separate local listener (for example, an active port-forward) to use or conflict with `localhost:8000`. In my successful LoadBalancer test, the output and configuration support the intended path, but an HTTP response by itself only proves that I reached the Employee API—it does not give a complete network trace identifying the exact ingress implementation.

```mermaid
flowchart TD
    A[Windows localhost] --> B{Destination TCP port?}
    B -->|30080| C[NodePort entry]
    B -->|8000| D[Docker Desktop LoadBalancer entry]
    C --> E[employee-api-nodeport]
    D --> F[employee-api-loadbalancer]
    E --> G[Same eligible Employee API Pods]
    F --> G
```

### `kubectl port-forward` versus NodePort / LoadBalancer

The older command `kubectl port-forward service/employee-api-service 8000:8000` creates a **temporary tunnel** bound to a local port for as long as the command stays active. NodePort and LoadBalancer entries do **not require that tunnel**. We should stop an old tunnel before testing the LoadBalancer on the same local port.

---

## T007 — Kubernetes DNS and Service discovery: practical exercise

### What DNS name do I actually call?

Our Service is `employee-api-service` in namespace `default`. The common full DNS name is:

`employee-api-service.default.svc.cluster.local`

| Part | Meaning |
|---|---|
| `employee-api-service` | Service resource name |
| `default` | Namespace containing the Service |
| `svc` | DNS area for Kubernetes Services |
| `cluster.local` | Cluster DNS domain in this lab |

A Pod in the **same namespace** can normally use the short name `employee-api-service`; from another namespace it can use `employee-api-service.default`, or the full name.

Kubernetes DNS name lookup is separate from Service routing: DNS supplies the Service address, and Service networking forwards the connection to a Pod.

### The temporary BusyBox Pod

Ran from Windows PowerShell:

```powershell
kubectl run dns-test --image=busybox:1.36 --restart=Never --command -- sleep 3600
```

Each part:

| Command part | Meaning |
|---|---|
| `kubectl run dns-test` | Create a **standalone Pod** named `dns-test` |
| `--image=busybox:1.36` | Use BusyBox, pulling it if not locally present |
| `--restart=Never` | Do not restart the container after it exits |
| `--command -- sleep 3600` | Run `sleep 3600` as the main process: about 1 hour |

This Pod does not contain our Employee API. It is a temporary **client inside Kubernetes** for DNS and HTTP tests.

### My question: What does `Completed` mean after one hour?

After `sleep 3600` exits successfully, the Pod can show `Completed` in `kubectl get pods` (underlying Pod phase `Succeeded`). It still exists as a Pod object but the container is not running, so I cannot normally exec new commands inside it.

**Completed does not mean Deleted.** Because this Pod has `restartPolicy: Never`, Kubernetes does not start the process again. To repeat the lab, I can delete the standalone Pod and create a new Pod with the same name:

```powershell
kubectl delete pod dns-test
kubectl run dns-test --image=busybox:1.36 --restart=Never --command -- sleep 3600
```

A Deployment is different: it maintains its desired number of Pods. `kubectl rollout restart deployment/employee-api` is an example of triggering a new Deployment rollout. I discussed it but **did not run it** for the DNS exercise.

### My question: Why `wget`, not Windows `curl`?

I executed `kubectl` **from PowerShell on Windows**, but `kubectl exec ... -- command` runs `command` **inside the BusyBox Linux container**. BusyBox includes `wget` and `nslookup` for this test. Linux can use curl too **if installed**; the tool depends on the container image, not merely the operating system.

- `kubectl exec dns-test --` — run the following program in the Pod.
- `wget -qO-` — fetch the URL quietly (`-q`) and print its response body to standard output (`-O-`).
- `nslookup` — **Name Server Lookup**, asks DNS to resolve a name; it does not call the HTTP API.

### First test — `nslookup`

```powershell
kubectl exec dns-test -- nslookup employee-api-service
```

Actual output (S011), simplified:

```text
Server:  10.96.0.10
Address: 10.96.0.10:53

Name:    employee-api-service.default.svc.cluster.local
Address: 10.105.206.127

** server can't find employee-api-service.cluster.local: NXDOMAIN
** server can't find employee-api-service.svc.cluster.local: NXDOMAIN
command terminated with exit code 1
```

**Two different IPs:**

- `10.96.0.10` — the **Kubernetes DNS server** that answered the query, typically via CoreDNS Service.
- `10.105.206.127` — the **Employee API Service ClusterIP** that DNS returned.

### My confusion: I typed only `employee-api-service`. Why did it try other names and return NXDOMAIN?

The Pod has **DNS search domains**. The resolver/tool may append candidate suffixes to a short name, such as:

- `employee-api-service.default.svc.cluster.local` — **valid**, because `default` is the Service's namespace.
- `employee-api-service.svc.cluster.local` — **not the usual Service FQDN**, because the namespace component is missing.
- `employee-api-service.cluster.local` — also **not the usual Service FQDN**.

**NXDOMAIN means DNS had no record for that particular candidate name.** It does not mean the successful, fully qualified Service address is missing.

BusyBox's `nslookup` implementation printed several failed search candidates and exited with code 1, **despite showing one successful resolution**. This is an important nuance: we should not call the entire output a clean success, nor say Kubernetes DNS is broken. We observed a valid answer **and** other candidate lookups failing. The HTTP test below independently verified actual service discovery and communication.

For a more targeted lookup, we can try:

```powershell
kubectl exec dns-test -- nslookup employee-api-service.default.svc.cluster.local
```

This was **suggested as a cleaner check; it was not shown as executed** in this lab.

### Second test — actual HTTP communication through the Service name

```powershell
kubectl exec dns-test -- wget -qO- http://employee-api-service:8000/health
```

Observed S012:

```json
{"status":"healthy","service":"new-learning-api"}
```

This proves a different, stronger point than `nslookup`: **another Pod successfully reached the Employee API by Service name on port 8000 and received its health response**.

```mermaid
flowchart TD
    A[dns-test BusyBox Pod] -->|DNS request| B[DNS server 10.96.0.10]
    B -->|Service address| C[employee-api-service ClusterIP 10.105.206.127]
    A -->|HTTP GET /health to employee-api-service:8000| C
    C --> D[Eligible Employee API Pod:8000]
    D -->|HTTP health response| A
```

**Useful distinction:** DNS can return an IP even if no backends are Ready. `nslookup` checks the name; `wget` checks whether an HTTP request can actually reach and receive a response from the app.

---

## T008 — Verification, temporary resources and what still needs doing

### What I verified during Day 40

| Exercise | Evidence | Actual result |
|---|---|---|
| Existing Pod IPs and ClusterIP | S001 | 3 Running Employee API Pods, Service IP `10.105.206.127` |
| Automatically managed EndpointSlice | S002 | EndpointSlice listed the 3 current Pod IPs |
| NodePort YAML and apply | S003–S004 | NodePort `employee-api-nodeport` created, port `30080` |
| NodePort HTTP test | S005 | HTTP 200 via `localhost:30080` |
| LoadBalancer YAML and apply | S006–S008 | `EXTERNAL-IP localhost`, port `8000`, auto NodePort `31490` |
| LoadBalancer HTTP test | S009 | HTTP 200 via `localhost:8000` |
| Revisit NodePort 3 ports | S010 | Actual `8000/8000/30080` YAML; discussed separate teaching example `9000/8000/30080` |
| BusyBox DNS lookup | S011 | Service FQDN resolved; extra candidates returned NXDOMAIN; exit 1 |
| BusyBox HTTP through DNS name | S012 | Correct Employee API JSON response |

### Planned cleanup — **not confirmed as executed**

I agreed we should keep the YAML files in Git for reference and remove only the temporary objects:

```powershell
kubectl delete pod dns-test
kubectl delete service employee-api-nodeport employee-api-loadbalancer
kubectl get pods
kubectl get services
```

**I have not yet shared output proving these deletions were executed.** If I execute them later, my intended final state is the original `employee-api-service`, the Employee API Deployment/Pods and all my YAML files preserved locally. Removing the NodePort and LoadBalancer Service resources does not delete the existing Deployment or Employee API Pods.

### Git commit — also pending confirmation

Keep the two reference files:

- `k8s/nodeport-service.yaml`
- `k8s/loadbalancer-service.yaml`

A short possible commit message is:

`Day 40 - Explore Kubernetes Services, NodePort, LoadBalancer and DNS`

The documentation itself does not claim the commit has been made.

### Important separation: actual changes vs examples

- **Actually saved/applied:** NodePort YAML with `port: 8000`, `targetPort: 8000`, `nodePort: 30080`; LoadBalancer YAML with `port: 8000`, `targetPort: 8000`; standalone BusyBox Pod created with `kubectl run`.
- **Already existed:** Original ClusterIP Service `employee-api-service` and Employee API three-replica Deployment.
- **Explained but not applied:** NodePort with Service port `9000`; multiple production Nodes; real public LoadBalancer IP; DNS name `employees.example.com`; rollout restart of Employee API; standalone Pod recreate after `Completed`.
- **Suggested but not verified:** Full-name `nslookup`, cleanup commands and Git commit.

---

## Quick recall — what I want to remember after a year

| Question | My short answer |
|---|---|
| What is an IP? | Network address used to reach the destination. |
| What is a port? | Identifies the listening application endpoint at that destination. |
| What is `localhost`? | The network environment where the client runs; on Windows it means my Windows computer. |
| TCP versus HTTP? | TCP reliably carries bytes; HTTP defines web requests and responses. |
| MQTT versus TCP? | MQTT defines messaging topics/rules; TCP usually transports its bytes. |
| DNS? | Converts a name to an IP. It does **not** select a Pod. |
| Pod IP versus Service IP? | Pods can be replaced and change IP; Service address is stable while the Service exists. |
| ClusterIP? | Internal Service access point inside Kubernetes. |
| Is a selector another resource? | No, it is a field on a Service. |
| Is EndpointSlice another resource? | Yes, automatically maintained for ordinary selector-based Services. |
| `port` vs `targetPort`? | `port` belongs to the **specific Service**; `targetPort` points to the **application's Pod port**. |
| `nodePort`? | Entry port through a Kubernetes Node. |
| LoadBalancer versus NodePort? | LoadBalancer adds a managed external entry point; NodePort exposes via reachable Node addresses. |
| Do they pick the least busy Pod? | No, not automatically; they normally route using eligible endpoints and networking rules. |
| LoadBalancer versus HPA? | LoadBalancer handles traffic entry/routing; HPA changes replica count. |
| Will 3 Pods on one Node survive that Node failing? | No; high availability needs healthy instances across failure boundaries. |
| Why did `nslookup` print NXDOMAIN? | Some search-expanded candidate names did not exist, although the correct Service FQDN did resolve. |
| `nslookup` vs `wget`? | `nslookup` tests DNS; `wget` makes an HTTP request. |
| Completed versus Deleted Pod? | Completed means main process exited successfully; Pod object remains until deleted. |

**Practical rule I will remember:** For a Kubernetes network problem I check (1) client address/port, (2) DNS name lookup, (3) Service type/selector/ports, (4) EndpointSlice readiness, (5) Pod status/app listener, and (6) an actual HTTP request. This helps identify *where* communication fails without guessing.

**Excel companion:** S001–S012 are original Day 40 screenshots embedded in chronological order, with captions and topic references. I keep diagrams and detailed explanations in this Markdown and screenshots in Excel for quick visual revision.
