# Zero Trust Architecture (ZTA)

> Independent study notes based on a university lecture on NIST SP 800-207. These notes summarize architectural concepts and illustrative access-control scenarios rather than a deployed security system.

## 1. Overview

Zero Trust (ZT) is a security approach that removes implicit trust based solely on network location, device ownership, or membership in an organization. Instead of treating everything inside a corporate network as trusted, a system evaluates the identity and context of a request before granting access to a protected resource.

Zero Trust Architecture (ZTA) applies these principles to the design and operation of an organization's information systems. Its goal is to reduce unauthorized access and limit the impact of compromised accounts, devices, and services.

**Core idea:** authenticate and authorize access explicitly, grant only the permissions necessary for a task, and reevaluate access as relevant conditions change.

## 2. Traditional Perimeter Security vs. Zero Trust

| Aspect | Traditional perimeter-oriented approach | Zero Trust approach |
| --- | --- | --- |
| Primary trust boundary | Network perimeter | Individual resources and access paths |
| Network location | May influence implicit trust | Insufficient by itself to establish trust |
| Access control | Often applied at the network or segment level | More granular, resource- and policy-oriented |
| Authorization | May be broad after network admission | Limited to the required resource and operation |
| Security monitoring | Often concentrated at the perimeter | Evaluates relevant activity and changes in risk |
| Compromise impact | Broad internal access may enable lateral movement | Granular authorization can limit lateral movement |

This table compares architectural tendencies, not absolute rules. Traditional networks can also implement strong internal access controls, and Zero Trust deployments can still use segmentation and network security mechanisms.

## 3. Core Concepts

### 3.1 Explicit trust evaluation

A request is not automatically considered safe because it originates from an internal IP address or an authenticated account. Relevant information may include:

- The authenticated identity of the requesting user or workload.
- Device health, compliance, and security posture.
- The sensitivity of the requested resource.
- The operation being requested.
- Relevant policy, activity, and threat information.

### 3.2 Least privilege

Least privilege means granting only the level and scope of access required to perform an authorized task. For example, a user who only needs to read a document does not necessarily need permission to modify or delete it.

### 3.3 Assume breach

A security architecture should account for the possibility that an attacker may already have compromised part of the environment. Isolation, limited permissions, and context-aware access decisions can help reduce the consequences of compromise.

### 3.4 Authentication vs. authorization

| Term | Question answered | Example |
| --- | --- | --- |
| Authentication | Who or what is requesting access? | Verify a user's credentials or a service certificate. |
| Authorization | What is that identity allowed to do? | Permit document reading but deny administrative actions. |

A valid identity is necessary for many access decisions, but does not guarantee permission to access every resource.

## 4. Logical Architecture

NIST SP 800-207 describes logical components that separate access decision-making from enforcement.

| Component | Abbreviation | Main responsibility |
| --- | --- | --- |
| Policy Engine | PE | Evaluates policy and contextual information to make an access decision. |
| Policy Administrator | PA | Coordinates the establishment or termination of the authorized communication path. |
| Policy Decision Point | PDP | Logical decision function comprising the Policy Engine and Policy Administrator. |
| Policy Enforcement Point | PEP | Enables, monitors, and terminates access to a protected resource according to the decision. |

### 4.1 Control plane and data plane

- **Control plane:** communicates security decisions and configuration between policy components.
- **Data plane:** carries the actual application traffic between a subject and a protected resource.

```mermaid
flowchart TB
    subgraph CP["Control plane"]
        I["Identity, policy, device posture, logs and threat intelligence"] --> PE["Policy Engine"]
        PE --> PA["Policy Administrator"]
    end
    subgraph DP["Data plane"]
        S["Subject / requesting system"] --> PEP["Policy Enforcement Point"]
        PEP -->|"Authorized traffic"| R["Protected resource"]
    end
    PA -. "Establish or revoke access" .-> PEP
```

The Policy Decision Point determines whether access should be allowed. The Policy Enforcement Point applies that decision to the communication path. These are logical roles; a real implementation may distribute them across multiple systems.

## 5. How Zero Trust Access Works

The following sequence is a simplified conceptual interpretation of the classroom access-flow diagram.

```mermaid
sequenceDiagram
    participant S as Subject
    participant E as PEP
    participant D as PDP
    participant R as Resource
    S->>E: Request resource access
    E->>D: Request policy evaluation
    D->>D: Evaluate identity, policy and context
    alt Authorized
        D-->>E: Allow scoped access
        E->>R: Establish authorized path
        R-->>S: Return permitted resource
    else Not authorized
        D-->>E: Deny access
        E-->>S: Reject request
    end
```

1. A subject requests access to a specific enterprise resource.
2. The enforcement point coordinates an access evaluation.
3. The decision function considers the requesting identity, device state, applicable policy, and other relevant information.
4. If approved, the system establishes an authorized access path with appropriate permissions.
5. Access can be monitored and reevaluated when risk or context changes.
6. An access path can be terminated when authorization no longer applies.

## 6. Implicit Trust Zones

An implicit trust zone is a region where entities may receive trust after passing an existing security boundary. The classroom lecture used an airport security checkpoint as an analogy: once passengers pass a checkpoint, they can enter an area with a different level of access.

The analogy illustrates why trust boundaries matter, but should not be interpreted as permission to trust all entities unconditionally. Zero Trust aims to minimize the size and scope of implicit trust zones and avoid broad trust simply because an entity passed an earlier checkpoint.

## 7. Classroom Scenario: Accessing a Shared Printer

The lecture describes how a user accesses an enterprise resource such as a printer through the decision and enforcement functions.

Consider the following illustrative policies:

| Condition | Illustrative policy decision |
| --- | --- |
| Verified employee with an authorized device and printing permission | Allow printing. |
| Verified employee without administrative permission | Deny printer administration. |
| Request from an unrecognized identity | Deny or require additional verification. |
| Device no longer satisfies the required security policy | Reevaluate or deny access. |

These are example policy outcomes for understanding the architecture, not test results. The important distinction is that authentication and network access alone do not determine whether a user can perform a specific operation.

## 8. Key Takeaways

- Zero Trust is an architectural strategy, not a single product.
- Protected resources include data, applications, services, and enterprise devices.
- Identity, policy, and context are more meaningful than network location alone.
- The PDP decides whether access is authorized, while the PEP enforces the decision.
- Least privilege helps restrict the possible impact of a compromised identity.
- Security decisions should be reevaluated as relevant conditions change.
- Workload identity frameworks such as SPIFFE/SPIRE can support Zero Trust designs, although identity alone does not constitute a complete ZTA.

## 9. References

- NIST Special Publication 800-207, *Zero Trust Architecture* (2020).
- Course lecture: *NIST Special Publication 800-207 — Zero Trust Architecture*, university independent study lecture and summary poster.

These notes are an original synthesis of the educational materials. Classroom figures have been redrawn as simplified conceptual diagrams.
