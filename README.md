# Multiplayer Networking & Server Infrastructure

**DigiPen Year 2 studio project · 2026 · Flagship case study**

A custom cross-platform C++ engine supporting four-player server-authoritative multiplayer on Windows and Android, with a headless Linux server. My focus was networking, server infrastructure and technical validation.

## Demonstrations

**Normal network profile**

https://github.com/user-attachments/assets/c882fcf0-1840-400a-bcf7-0f790ab21c82

**Harsh network profile**

https://github.com/user-attachments/assets/2824216c-0e8a-4e37-9386-836244f38857

**Dedicated server diagnostics**

https://github.com/user-attachments/assets/32d81771-acf9-46d1-889a-ba7bd23b4079

**Client-side prediction**

https://github.com/user-attachments/assets/7ca2e993-24b4-4080-b733-42666b6ba95b

## Problem and constraints

A real-time multiplayer game must keep clients responsive while preserving one authoritative gameplay state. The system targets four players across Windows and Android, with limited projectile capacity and unreliable networks. A dedicated Linux server must remain deployable and observable.

## My role

- Technical leadership on networking and server-side systems.
- Server-authoritative gameplay and snapshot synchronization using a modular Entity Component System (ECS).
- Client-side prediction, reconciliation and remote interpolation.
- Network diagnostics and seven simulated impairment profiles.
- Automated networking regression and memory-safety validation.
- Independent Ubuntu fallback provisioning, deployment automation and service management.

## Architecture

<p align="center">
  <img src="assets/graphics/01-networking-architecture.png" alt="Cross-platform client/server networking, UDP transport, snapshots, reconciliation and remote interpolation" width="760">
</p>

```mermaid
flowchart LR
    A[Local input] --> B[Client prediction]
    A --> C[Authoritative server 60 Hz]
    C --> D[Snapshots 20 Hz]
    D --> E[Reconcile and replay inputs]
    D --> F[Interpolate remote entities]
    E --> B
```

The server owns authoritative gameplay, while the client predicts movement immediately, reconciles against confirmed state and interpolates buffered remote snapshots. Reliable UDP uses acknowledgements, retry and deduplication for appropriate events. Diagnostics expose round-trip time (RTT), jitter, loss, bandwidth, snapshot rate and corrections.

## What we tested

<p align="center">
  <img src="assets/graphics/04-benchmark-results.png" alt="Recorded Windows headless benchmark results and Debug test counts, with test conditions and limitations" width="760">
</p>

Seven simulated network profiles, automated regressions, population sweeps, overload tests and a simulated soak. The required headless workload used four players and 20/24 enemies with 32 ms delay, 12 ms jitter and 2% packet loss in each direction.

| Recorded metric | Result |
|---|---|
| Windows Debug tests | 117/117, including 52 networking tests |
| Benchmark campaign | 106 cases; 74 met continuity/capacity gates; 52 also retained projectile reserve |
| Required cases | 6/6 passed |
| Recommended workload | 4 players + 24 enemies |
| Stress workload | 35 enemies retained 25% projectile reserve |
| Server update p99 | 0.0579 ms, Windows headless, 4 players + 24 enemies |
| Normal vs harsh video samples | 21 vs 548 ms RTT; 20 vs 17.9 snapshots/s |

## What failed

At 41 enemies, at least one test seed encountered reliable-event rejection and disconnection. Severe simulated impairment also caused continuity failures. The harsh-profile video demonstrates predicted local movement despite delayed feedback; it does not establish sustained continuity under that profile.

## What changed

Implemented client-side prediction, reconciliation and interpolation to reduce perceived latency while preserving server authority. Diagnostics made corrections and underruns observable. Based on stress measurements, the team recommended 24 enemies rather than treating the storage ceiling as a sustainable gameplay limit; 35 was the highest tested count retaining the agreed reserve in that workload.

## Server infrastructure & deployment automation

When the university team server became unavailable, I independently provisioned a personal Ubuntu VM over a weekend so networking work did not have to stop. It became an alternate development and multiplayer test environment while access to the shared server was restored. Configurable client endpoints let Windows and Android builds reach the server over real UDP using an address available to the clients: a guest LAN address for local testing, or hotspot/Tailscale connectivity where appropriate. VM networking still required a reachable address or UDP forwarding and firewall access, so this was a practical fallback path rather than a claim of production availability.

The fallback solved the immediate outage. I then turned the repeated setup, verification and activation work into reusable deployment tooling:

<p align="center">
  <img src="assets/graphics/03-deployment-automation.png" alt="Numbered deployment stages: clean checkout, Debug and Release verification, versioned release, integrity checks and systemd activation" width="760">
</p>

*Read the numbered stages in order (1–6); the Mermaid workflow below is the authoritative depiction of the deployment sequence.*

```mermaid
flowchart LR
    A[University server unavailable] --> B[Provision personal Ubuntu VM]
    B --> C[Resume real-UDP Windows and Android testing]
    C --> D[Automate repeat deployments]
    D --> E[Clean committed checkout]
    E --> F[Debug and Release verification]
    F --> G[Versioned binary and matching assets]
    G --> H[Activate systemd service]
    H --> I{Healthy?}
    I -->|Yes| J[Keep release; retain previous]
    I -->|No| K[Attempt file and service rollback]
```

| Tool / stage | Responsibility and safeguard |
|---|---|
| `install.sh` | Installs Ubuntu build prerequisites, the deployment commands and service template; creates the unprivileged `gv1` service account. Its check-only mode inspects prerequisites without changing the host, and installation alone does not deploy or alter SSH, firewall or client endpoint settings. |
| `team25-test` | Builds the standalone server/networking target in Debug, runs ASan/UBSan leak-enabled checks and CTest, and validates the asset set before deployment is considered. |
| `team25-deploy` | Requires a clean committed checkout, records its revision, builds Release, reruns CTest and asset validation, then verifies that the checkout and tested binary have not changed before privileged installation. |
| Release identity | Each versioned release contains the tested executable, its matching assets, `revision.txt` and a `SHA256SUMS` manifest. The source revision and binary SHA-256 are rechecked at the installation boundary. |
| `systemd` service | Runs the authoritative server as the non-login `gv1` account with read-only release files, restricted service permissions, automatic restart and startup at boot. Standard output and errors go to the system journal for server-event and service diagnostics. |
| Activation health | Confirms the service is active, the process is the executable from the newly activated release, its PID remains stable across the startup window, and the expected UDP listener exists. |
| Recovery | A failed activation attempts to restore the preceding release pointer and prior service configuration. This recovers files and service operation only: it cannot restore an interrupted match, and connected clients must rejoin a restarted match. |

Versioned release directories plus `current` and `previous` pointers keep activation and rollback inspectable. The result was both immediate and lasting: the alternate VM unblocked development and real multiplayer testing during the outage, while the tooling made later deployments more repeatable, auditable and observable. The recorded real-UDP demonstrations used Windows and Android clients, but they do not establish continuous public availability, production-scale load or every possible LAN/hotspot/Tailscale topology. Public portfolio material intentionally omits host addresses, credentials and private access details.

### Public deployment evidence

![Public-safe systemd service status showing an active and enabled GV1 server](assets/ubuntu-systemd-status.png)

*Figure 1 — Genuine `systemctl status` capture, cropped to remove the local username and hostname. It shows the service active and enabled, a successful `ExecStartPre` asset check and PID 1644. The journal excerpt in this screenshot reports zero connected players, so it is deployment evidence rather than an active-multiplayer claim.*

![Public-safe journal capture showing the idle authoritative server ticking](assets/ubuntu-journal-idle.png)

*Figure 2 — Genuine `journalctl` capture, cropped to remove the local username and hostname. The server advances by 60 ticks per one-second log summary with 10 enemies and zero connected players; projectile counters remain at zero in this idle sample.*

![Public-safe UDP listener capture for port 51820](assets/ubuntu-udp-listener.png)

*Figure 3 — Genuine `ss` capture with the shell prompt removed. `GV1Server` is bound to the wildcard UDP endpoint on port 51820. A listening socket establishes process readiness, not client connectivity or public reachability.*

The earlier retained Ubuntu archive contains the actual connected-workload evidence. From 25 November 2026, 07:02:57–07:08:01 Singapore time, `team25-service-server.log` contains 305 one-second summaries: 284 report four connected clients and 21 report three, all with 10 enemies. Across the capture, cumulative counters increase by 110 projectile spawns and 64 hit endings. The paired memory file contains 298 valid samples, all at 6,436 KiB (6.29 MiB) RSS. This is a short live-workload capture with authentic provenance, not proof of production scale, leak freedom or the Windows headless timing results. The private hostname is redacted from public material.

<p align="center">
  <img src="assets/graphics/02-real-server-activity.png" alt="Historical live Ubuntu journal and memory evidence, 25 November 2026: four clients in 284 summaries, 110 projectile spawns, 64 hit endings and 6.29 MiB RSS" width="760">
</p>

## Outcome

All six required benchmark cases passed. A recorded 304-second live Ubuntu capture with 3–4 clients and 10 enemies showed 6.29 MiB resident memory throughout valid samples. This is short-term stability evidence, not proof of leak freedom or live 24-enemy capacity.

## Technologies

C++17, Asio, UDP, ECS, CMake, CTest, Bash, Python, Windows, Android, Ubuntu, systemd.

## Evidence and limitations

The measurements are documented team results from specific revisions and test conditions, not production-scale load testing or fresh runs. Headless Windows timings exclude rendering and real-UDP/Ubuntu timing. The original code is institutionally restricted. This repository contains only authorized descriptions and demonstration evidence, not source code, private endpoints or configuration secrets.

[Back to portfolio](https://github.com/y0y0zo7)
