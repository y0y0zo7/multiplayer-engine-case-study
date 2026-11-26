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
- Dedicated Linux server deployment and service management.

## Architecture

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

## Outcome and deployment

All six required benchmark cases passed. The dedicated Ubuntu service uses versioned binaries and matching assets, SHA-256 checks, build/test gates, an unprivileged service account and rollback on activation failure. Deployment is manually triggered. A recorded 304-second live Ubuntu capture with 3–4 clients and 10 enemies showed 6.29 MiB resident memory throughout valid samples. This is short-term stability evidence, not proof of leak freedom or live 24-enemy capacity.

## Technologies

C++17, Asio, UDP, ECS, CMake, CTest, Python, Windows, Android, Ubuntu, systemd.

## Evidence and limitations

The measurements are documented team results from specific revisions and test conditions, not production-scale load testing or fresh runs. Headless Windows timings exclude rendering and real-UDP/Ubuntu timing. The original code is institutionally restricted. This repository contains only authorized descriptions and demonstration evidence, not source code, private endpoints or configuration secrets.

[Back to portfolio](https://github.com/y0y0zo7)
