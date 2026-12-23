# SPIFFE and SPIRE: Workload Identity in Cloud-Native Systems

> Independent study notes based on the classroom SPIRE demonstration. Commands and environment details are recorded for learning reference, not as a currently verified installation guide. The example is not presented as an independently reproduced deployment.

## 1. Overview

Cloud-native applications often consist of multiple services distributed across containers, virtual machines, and Kubernetes nodes. These workloads may be created, restarted, or rescheduled, making static IP-based trust difficult to maintain.

SPIFFE provides a standard identity model for workloads. SPIRE implements the SPIFFE specifications and manages the process of proving workload identity and issuing verifiable identity documents. With a service proxy such as Envoy, this identity can be used to authenticate service-to-service connections and restrict access to specific peers.

## 2. Core Concepts

| Concept | Description |
| --- | --- |
| SPIFFE | Secure Production Identity Framework for Everyone; a standard for workload identity. |
| SPIRE | SPIFFE Runtime Environment; an implementation of the SPIFFE specifications. |
| SPIFFE ID | A URI representing the identity of a workload. |
| Trust domain | An administrative identity namespace with its own trust authority. |
| SVID | SPIFFE Verifiable Identity Document; cryptographic evidence of a SPIFFE identity. |
| Trust bundle | Verification material used to validate identities from a trusted domain. |
| Attestation | The process of verifying attributes of a node or workload before identity issuance or delivery. |
| Registration entry | A mapping of a SPIFFE identity to eligible node or workload attributes. |
| Selector | An attribute used to match a node or workload against registration entries. |

### 2.1 Example SPIFFE ID

```text
spiffe://example.org/ns/default/sa/frontend
```

- `spiffe://`: URI scheme.
- `example.org`: example trust domain.
- `/ns/default/sa/frontend`: illustrative workload identity path.

The path is determined by the identity registration policy. It can encode information such as a namespace and service account, but it does not automatically grant any permissions.

### 2.2 X.509-SVID vs. JWT-SVID

| Format | Meaning | Typical use |
| --- | --- | --- |
| X.509-SVID | X.509 certificate containing a SPIFFE ID | TLS-based service authentication, including mTLS |
| JWT-SVID | Signed JSON Web Token representing a SPIFFE ID | Token-based workload authentication for an intended audience |

The classroom Envoy demonstration focuses on X.509-SVIDs and mutual TLS.

### 2.3 Trust bundles

A trust bundle provides the cryptographic verification material used to determine whether an identity was issued by an authority that the verifier trusts. Trust material may change during key rotation. A trusted identity is still distinct from authorization to use a particular service.

## 3. SPIRE Architecture

```mermaid
flowchart TB
    R["Registration entries and selectors"] --> S["SPIRE Server"]
    S -->|"Node attestation and SVID issuance"| A1["SPIRE Agent: node 1"]
    S -->|"Node attestation and SVID issuance"| A2["SPIRE Agent: node 2"]
    A1 -->|"Workload API"| W1["Workload A"]
    A2 -->|"Workload API"| W2["Workload B"]
    W1 <-->|"Authenticated service communication"| W2
```

### SPIRE Server

- Manages trust information and registration entries.
- Verifies node identities using configured attestation mechanisms.
- Issues SVIDs for eligible identities.

### SPIRE Agent

- Runs on workload nodes.
- Establishes its identity with the SPIRE Server through node attestation.
- Observes workload attributes through workload attestation.
- Makes appropriate identity material available through the local Workload API.

## 4. How Identity Issuance Works

The course describes the distinction between node attestation and workload attestation in the X.509-SVID flow.

```mermaid
sequenceDiagram
    participant S as SPIRE Server
    participant A as SPIRE Agent
    participant W as Workload
    A->>S: Prove node identity
    S-->>A: Establish agent identity and authorized registration information
    W->>A: Request identity via Workload API
    A->>A: Attest workload and match selectors
    A-->>W: Deliver eligible SVID and trust bundle
```

This diagram simplifies the underlying certificate issuance, prefetching, caching, and renewal process. The important sequence is that the agent is first trusted as a node component, and the workload's observed attributes are then matched to permitted identities.

## 5. Mutual TLS and Service Authorization

Ordinary server-authenticated TLS allows a client to verify the server's identity and encrypt the connection. Mutual TLS (mTLS) also requires the server to authenticate the client.

When using X.509-SVIDs, the two peers can validate their presented certificates against relevant trust bundles. An additional peer identity restriction can determine whether a specific SPIFFE identity is accepted.

| Security mechanism | Purpose |
| --- | --- |
| TLS | Protect data in transit and authenticate the configured peer. |
| mTLS | Authenticate both sides of the connection. |
| SPIFFE ID validation | Identify the specific software workload. |
| Peer identity policy | Limit which authenticated workloads can connect. |

mTLS provides mutual authentication, not a complete authorization model by itself.

## 6. Classroom Demonstration Environment

The teaching slides used the following environment:

| Component | Course environment |
| --- | --- |
| Operating system | Ubuntu 22.04 LTS |
| Container runtime/tooling | Docker 28.3.3 |
| Kubernetes | Minikube and kubectl |
| Workload identity | SPIRE Server and SPIRE Agent |
| Service proxy | Envoy |
| Local service exposure | MetalLB |

The commands in the following sections are selected from the lecture workflow. Tutorial manifests, software versions, privileges, network configuration, and working directories may differ on another system. The commands have not been rerun for these notes.

## 7. Classroom Demonstration: SPIRE on Kubernetes

### 7.1 Inspect the cluster

```bash
kubectl config use-context minikube
kubectl cluster-info
kubectl get nodes
```

These commands help identify the active cluster and node status.

### 7.2 Open the official tutorial materials

```bash
git clone https://github.com/spiffe/spire-tutorials
cd spire-tutorials/k8s/quickstart
```

The quickstart introduces Kubernetes resources used to configure the SPIRE Server and Agent. The classroom workflow used a separate namespace for the SPIRE deployment.

### 7.3 Understand the Kubernetes resources

| Kubernetes resource | Role in the classroom deployment |
| --- | --- |
| Namespace | Organizes SPIRE resources in a dedicated scope. |
| ServiceAccount | Supplies an identity for a Kubernetes component. |
| RBAC | Defines permitted operations against Kubernetes resources. |
| ConfigMap | Stores configuration and, in the example, trust information. |
| StatefulSet | Runs the server using the deployment defined in the tutorial. |
| DaemonSet | Runs an agent on each applicable node. |

Selected inspection commands after applying the appropriate tutorial manifests:

```bash
kubectl get namespaces
kubectl get statefulset -n spire
kubectl get pods -n spire
kubectl get services -n spire
```

### 7.4 Request workload identity material

The classroom tutorial deployed a client workload and demonstrated a call to the agent's Workload API using a Unix socket. The exact pod name is taken from its Kubernetes label.

```bash
kubectl exec -it "$(kubectl get pods -l app=client -o jsonpath='{.items[0].metadata.name}')" -- \
  /opt/spire/bin/spire-agent api fetch \
  -socketPath /run/spire/sockets/agent.sock
```

This example illustrates the difference between manually placing a long-lived credential in a container and obtaining workload identity through an identity system. Actual success depends on the deployed tutorial resources and valid registration entries.

## 8. Classroom Demonstration: Envoy and X.509

### 8.1 Architecture

The course also demonstrated two frontend services communicating with one backend through Envoy proxies.

```mermaid
flowchart LR
    A1["SPIRE Agent"] -->|"SDS"| E1["Frontend 1 Envoy"]
    A2["SPIRE Agent"] -->|"SDS"| E2["Frontend 2 Envoy"]
    AB["SPIRE Agent"] -->|"SDS"| EB["Backend Envoy"]
    E1 <-->|"mTLS"| EB
    E2 <-->|"mTLS"| EB
    EB --> B["Backend service"]
```

Envoy uses Secret Discovery Service (SDS) integration to obtain identity material and trust bundles. The diagram represents logical relationships; multiple proxies may use an agent on the same node.

### 8.2 Deployment and policy inspection

With the tutorial's prerequisites and manifests in place, the lecture workflow includes:

```bash
# Run from the tutorial's k8s/envoy-x509 directory.
kubectl apply -k k8s/.
bash create-registration-entries.sh
kubectl get services
```

For the policy-change demonstration:

```bash
kubectl apply -f backend-envoy-configmap-update.yaml
kubectl rollout restart deployment backend
kubectl get pods
```

The configuration file controls the backend Envoy's validation settings. The lecture changes its peer identity validation configuration so that a selected frontend identity is no longer accepted. The backend deployment is restarted to load the demonstrated configuration.

### 8.3 Access policy scenarios

| Scenario | Frontend 1 | Frontend 2 |
| --- | --- | --- |
| Initial policy | Allowed | Allowed |
| Restrict the accepted peer identity list | Intended to remain allowed | Rejected in the lecture demonstration |
| Restore both identities | Allowed | Allowed |

The table records the classroom demonstration described in the supplied slides, not a new test performed for this repository.

The example illustrates an important distinction: a frontend that has an identity issued by SPIRE may still be rejected by a backend if its identity is not included in the backend's allowed peer policy.

## 9. Key Takeaways

- Workload identities reduce reliance on static IP addresses as security identities.
- SPIFFE is the identity standard, while SPIRE implements its identity infrastructure.
- Attestation connects observed workload attributes to registered identities.
- SVIDs provide verifiable identity material; trust bundles enable verification.
- Envoy can use dynamically supplied certificates to establish mTLS connections.
- Authentication and authorization remain separate security functions.
- SPIRE can contribute to a Zero Trust architecture, but broader policies, resource protection, and risk monitoring are still necessary.

## 10. References

- [SPIFFE and SPIRE documentation](https://spiffe.io/).
- [SPIFFE Kubernetes getting started tutorial](https://spiffe.io/docs/latest/try/getting-started-k8s/).
- [SPIFFE Envoy X.509 example](https://spiffe.io/docs/latest/microservices/envoy-x509/readme/).
- [SPIRE tutorial repository](https://github.com/spiffe/spire-tutorials).
- Course lecture material: *SPIFFE Runtime Environment (SPIRE)*, classroom demonstration slides.

The diagrams and explanations are original summaries of the teaching material; the referenced tutorial software belongs to its respective maintainers.
