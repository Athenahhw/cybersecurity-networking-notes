# Satellite Network Simulation with ns-3 and SNS-3

> Independent study notes based on the classroom NS-3 / SNS3 satellite simulation lecture. The configurations and commands are study references from the course; no new simulation results are claimed.

## 1. Overview

ns-3 is a discrete-event network simulator used to study networking systems and protocols. SNS-3 (Satellite Network Simulator 3) extends ns-3 with models for satellite communication networks.

The course introduced satellite network topology, simulation workflows, medium access, demand-based capacity allocation, and adaptive transmission mechanisms. The lecture examples use a geostationary satellite reference scenario to demonstrate how network parameters and offered load can affect communication performance.

## 2. Satellite Communication Fundamentals

### 2.1 Orbit types

| Orbit | Full name | General characteristics |
| --- | --- | --- |
| GEO | Geostationary Earth Orbit | Approximately 35,786 km above Earth; a geostationary satellite appears fixed relative to an observer on Earth's surface. |
| LEO | Low Earth Orbit | Much closer to Earth; satellites move rapidly relative to the ground, making mobility and handover important considerations. |

The specific examples in these notes use the GEO reference scenario covered in the lecture.

### 2.2 Network components

| Component | Role |
| --- | --- |
| End user | Application or device generating and receiving network traffic. |
| User Terminal (UT) | Ground terminal communicating with the satellite system. |
| Satellite | Relays or processes traffic according to the modeled payload. |
| Gateway (GW) | Connects the satellite system to terrestrial network infrastructure. |
| Spot beam | A directional satellite coverage area serving a geographic region. |
| Network Control Center (NCC) | Coordinates relevant satellite network control functions. |

### 2.3 Forward link and return link

```mermaid
flowchart LR
    U["End user"] <-->|"Local access"| UT["User terminal"]
    UT <-->|"User link"| S["Satellite"]
    S <-->|"Feeder link"| G["Gateway"]
    G <-->|"Terrestrial connection"| N["Network"]
```

- **Return link:** traffic flows from the end-user side toward the gateway side.
- **Forward link:** traffic flows from the gateway side toward the end-user side.

The course reference system uses the `geo-33E` scenario. The lecture describes a transparent GEO multi-spot-beam satellite architecture with 72 user beams and five gateways. These values describe that reference scenario, not all satellite networks.

### 2.4 Beam reuse and mobility

Spot beams allow multiple geographical regions to be served separately. Frequency reuse can improve utilization of available spectrum, while interference must still be managed. The lecture also introduces mobility models and handover as mechanisms for maintaining connectivity when a terminal changes position or service coverage.

## 3. Simulation Environment and Workflow

The lecture documented this software environment:

| Component | Course version |
| --- | --- |
| OS | Ubuntu 24.04.4 LTS |
| ns-3 | 3.43 |
| SNS-3 satellite module | Version aligned with ns-3.43 |
| g++ | 13.3.0 |
| CMake | 3.28.3 |
| Ninja | 1.11.1 |

### 3.1 Source code organization

The course setup places satellite-related extensions inside the ns-3 workspace:

```text
ns-3.43/
├── contrib/
│   ├── satellite/
│   ├── traffic/
│   └── magister-stats/
├── scratch/
└── ns3
```

This is a simplified learning diagram, not a complete listing of the installed source tree.

### 3.2 Classroom setup commands

The following selected commands preserve the course's version-specific workflow. They have not been independently rerun for this repository, and installation prerequisites or repository layout may change.

```bash
git clone https://gitlab.com/nsnam/ns-3-dev.git ns-3.43
cd ns-3.43
git checkout ns-3.43

cd contrib
git clone https://github.com/sns3/sns3-satellite.git satellite
git clone https://github.com/sns3/traffic.git traffic
git clone https://github.com/sns3/stats.git magister-stats
```

The lecture then aligned the three add-on modules with the `3.43` version and initialized the satellite module's submodules.

```bash
git -C satellite checkout 3.43
git -C traffic checkout 3.43
git -C magister-stats checkout 3.43
git -C satellite submodule update --init --recursive

cd ..
./ns3 configure --build-profile=optimized --enable-examples --enable-tests
./ns3 build
```

The purpose is to understand version compatibility, dependency management, configuration, compilation, and invocation of simulation examples. These notes are not a guarantee that the commands still work in a different environment.

### 3.3 General simulation workflow

```mermaid
flowchart LR
    A["Select reference scenario"] --> B["Configure UTs, beams and traffic"]
    B --> C["Run simulation"]
    C --> D["Collect statistics"]
    D --> E["Interpret and compare metrics"]
```

SNS-3 provides a SimulationHelper that simplifies common configuration tasks, including terminal counts, enabled beams, simulation duration, and statistics collection.

## 4. Network Performance Metrics

| Metric | Interpretation |
| --- | --- |
| Throughput | Successfully delivered data per unit time. |
| Delay | Time required for data to travel from source to destination. |
| SINR | Signal-to-interference-plus-noise ratio, indicating reception quality. |
| Packet error rate | Fraction of packets that experience errors under the chosen model. |
| Per-UT throughput | Traffic delivered for a particular user terminal. |
| Per-beam throughput | Aggregate traffic associated with a particular beam. |
| Frame symbol load | Fraction of transmission symbols allocated within a frame. |
| Waveform usage | Distribution of selected modulation and coding waveforms. |

Throughput alone does not fully represent performance. Delay, errors, utilization, and the distribution of service across users are also important.

## 5. Classroom Example 1: Basic Satellite Scenario

**Example source:** `sat-training-example.cc`

The introductory training example demonstrates how to load a GEO scenario, configure users and traffic, run a simulation, and produce statistics.

### Parameters covered

- Scenario: `geo-33E`.
- UDP On-Off application traffic.
- Example packet size: 1,280 bytes.
- Example application data rate: 128,000 bps.
- Simulation duration: 10 seconds in the classroom comparison.
- UTs per beam: 1, 3, and 5.

On-Off traffic alternates between transmitting and silent periods. In the lecture example, the period lengths use exponential random variables to represent varying application activity.

### Selected classroom commands

```bash
./ns3 build sat-training-example
./ns3 run "sat-training-example --utsPerBeam=1 --simDurationInSeconds=10"
./ns3 run "sat-training-example --utsPerBeam=3 --simDurationInSeconds=10"
./ns3 run "sat-training-example --utsPerBeam=5 --simDurationInSeconds=10"
```

### What to examine

| Statistic | Learning question |
| --- | --- |
| Global return-link throughput | How does the aggregate delivered traffic change? |
| Per-gateway throughput | How is traffic distributed across gateways? |
| Per-beam throughput | How is traffic distributed across active beams? |
| Average application delay | Does a change in offered load affect latency? |

The lecture identifies statistic files under the example's simulation output directory, including names such as `stat-global-rtn-app-throughput-scalar.txt` and `stat-per-beam-rtn-app-throughput-scalar.txt`. Exact output paths depend on the configured simulation and version.

## 6. Classroom Example 2: Random Access

**Example source:** `sat-random-access-example.cc`

Random Access (RA) allows multiple terminals to compete for common transmission opportunities. It is relevant for bursty traffic, short messages, initial access, and other situations where dedicated resources may not yet be assigned.

In a basic contention model, overlapping transmissions may cause collisions. The particular random-access protocol determines whether transmissions can be recovered and how retransmissions or waiting are handled.

```mermaid
flowchart TB
    A["Terminal has data"] --> B["Select transmission opportunity"]
    B --> C["Attempt transmission"]
    C --> D{"Successfully received?"}
    D -->|"Yes"| E["Complete delivery"]
    D -->|"No"| F["Protocol-dependent recovery or retry"]
    F --> B
```

The lecture introduced Slotted ALOHA, CRDSA (Contention Resolution Diversity Slotted ALOHA), and MARSALA (Multi-Replica Decoding using Correlation-based Localisation) as random-access approaches. More advanced schemes can use packet replicas and interference cancellation to recover transmissions.

### Selected classroom commands

```bash
./ns3 run "sat-random-access-example --utsPerBeam=1"
./ns3 run "sat-random-access-example --utsPerBeam=60"
./ns3 run "sat-random-access-example --utsPerBeam=100"
```

The comparison changes the number of terminals per beam while observing global and per-terminal throughput.

### Interpretation

Under low offered load, additional users may increase aggregate throughput. High contention can lead to saturation, packet loss or uneven per-terminal service. These are possible behaviors to investigate, not results measured in this repository. The outcome depends on the configured access mechanism, traffic model and other parameters.

## 7. Classroom Example 3: DAMA and ACM

**Example source:** `sat-dama-verification-sim.cc`

### 7.1 Demand Assignment Multiple Access (DAMA)

DAMA allocates satellite return-link transmission resources according to terminal demand. Rather than permanently assigning identical capacity to every user, the scheduler can allocate resources based on traffic requirements and capacity request information.

The course introduced these capacity categories:

| Category | Full name | Meaning |
| --- | --- | --- |
| CRA | Constant Rate Assignment | Allocates a configured fixed rate. |
| RBDC | Rate-Based Dynamic Capacity | Requests capacity based on a rate requirement. |
| VBDC | Volume-Based Dynamic Capacity | Requests capacity based on queued data volume. |

### 7.2 Adaptive Coding and Modulation (ACM)

ACM adjusts modulation and coding based on channel quality. Robust configurations can be preferable in challenging channel conditions, while favorable conditions can support more efficient transmission options.

The lecture discussed examples such as QPSK, 8PSK, and 16QAM. The selected waveform also depends on coding rate and the modeled frame configuration.

```mermaid
flowchart LR
    A["Terminal traffic demand"] --> D["DAMA scheduler"]
    B["SINR / channel quality"] --> C["ACM selection"]
    D --> T["Assigned transmission resources"]
    C --> T
    T --> R["Return-link transmission"]
```

DAMA determines the allocation of resources, while ACM determines suitable transmission parameters. Both can influence performance, but they solve different problems.

### 7.3 Selected classroom commands

```bash
./ns3 run "sat-dama-verification-sim --utsPerBeam=10 --packetSize=1280"
./ns3 run "sat-dama-verification-sim --utsPerBeam=50 --packetSize=1280"
./ns3 run "sat-dama-verification-sim --utsPerBeam=100 --packetSize=1280"
```

The main observation targets are:

- Global return-link application throughput.
- Frame symbol allocation.
- Waveform usage.
- Transmission errors.

### 7.4 Reading a sample statistic

The lecture provides the following sample frame-symbol allocation ratios:

| Frame identifier | Allocation ratio | As a percentage |
| --- | ---: | ---: |
| 0_2 | 0.87007 | 87.0% |
| 0_1 | 0.123947 | 12.4% |
| 0_0 | 0 | 0% |

An allocation ratio of 0.87007 means that approximately 87% of the transmission symbols in the applicable frame were allocated. It does not directly establish packet delivery rate or throughput.

The values are included solely to illustrate how to read the lecture's statistic format. They are not newly generated measurements or a comparison between terminal counts.

## 8. Key Takeaways

- Satellite network models include terrestrial endpoints, user terminals, satellites, gateways, and coverage beams.
- Simulation provides a controlled way to study network behavior under different assumptions.
- Offered load, contention, channel quality, and resource allocation can influence performance.
- Random access and demand-based resource assignment address different aspects of medium access.
- ACM adapts transmission configurations to channel quality.
- Reliable performance conclusions require actual measured outputs, controlled parameters, and appropriate comparisons.

## 9. References

- [SNS-3 official website](https://www.sns3.org/index.html).
- [SNS-3 satellite module source repository](https://github.com/sns3/sns3-satellite).
- [ns-3 source repository](https://gitlab.com/nsnam/ns-3-dev).
- DVB-RCS2, *Second Generation DVB Interactive Satellite System*, lower-layer specification.
- DVB-S2, *Second Generation Framing Structure, Channel Coding and Modulation Systems for Broadcasting, Interactive Services, News Gathering and Other Broadband Satellite Applications*.
- Course lecture material: *NS-3 / SNS3 — Satellite Network Simulation*, including the three example simulations.

These notes are a synthesis of the course's networking concepts and example workflows, with simplified original diagrams. No simulation code or lecture slides are redistributed.
