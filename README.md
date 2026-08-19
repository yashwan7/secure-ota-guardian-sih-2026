# Secure OTA Guardian — SIH 2026

> Cyber-resilient firmware lifecycle platform for embedded device fleets — secure OTA, dual-bank recovery, health-gated rollback, Safe Operational Mode, and fleet-level rollout protection.

---

## ⚠️ Proprietary Software

© 2026 Secure OTA Guardian Team. All rights reserved.

This repository and its contents are proprietary. No permission is granted to use, copy, modify, distribute, sublicense, or commercially exploit this project or its source code without prior written permission from the copyright holders.

---
#  Secure OTA Guardian — SIH 2026

> **One bad firmware release should never become a fleet-wide infrastructure failure.**

Cyber-resilient firmware lifecycle platform for embedded device fleets — combining **secure OTA, dual-bank recovery, health-gated rollback, Safe Operational Mode, and fleet-level rollout protection.**

---

##  The Problem

Remote firmware updates are powerful — but a faulty or compromised update can turn into a large-scale infrastructure failure.

### Fishbone — Why Firmware Updates Fail

```text
                         ┌── Malicious / Tampered Firmware
                         │
                         ├── Buggy Firmware
                         │
                         ├── Power Loss During Update
                         │
                         ├── Wrong Hardware Target
                         │
                         ├── Downgrade / Replay
                         │
                         └── Large Fleet Deployment
                         │
                         │
─────────────────────────┼──────────────────────────────►
                         │
                         ▼
              FIRMWARE UPDATE FAILURE
                         │
                         ▼
                 DEVICE DOWNTIME
                         │
                         ▼
              FLEET-WIDE DISRUPTION
```

```text
The real problem:
Securely downloading firmware
                ≠
Running healthy firmware
                ≠
Recovering from failure
                ≠
Protecting the entire fleet
```

---

##  Our Solution

Secure OTA Guardian protects the firmware lifecycle at **two distinct levels**:

```text
                 SECURE OTA GUARDIAN
                         │
              ┌──────────┴──────────┐
              │                     │
              ▼                     ▼
       DEVICE RESILIENCE      FLEET RESILIENCE
              │                     │
       • Secure verification   • Canary rollout
       • Dual-bank firmware    • Health monitoring
       • Health-gated boot     • Automatic halt
       • Watchdog recovery     • Blast-radius control
       • Rollback              • Fleet visibility
       • Safe Mode
```

---

## 🔐 Device Protection

A firmware update never directly replaces active working firmware.

```text
             NEW FIRMWARE
                   │
                   ▼
          Verify Signature
                   │
              ❌ FAIL
                   │
                   ▼
                REJECT
                   │
                   │
              ✓ VALID
                   │
                   ▼
          Write Inactive Bank
                   │
                   ▼
                PENDING
                   │
                   ▼
                 REBOOT
                   │
                   ▼
             HEALTH CHECK
              /         \
           PASS         FAIL
            │             │
            ▼             ▼
        CONFIRMED      WATCHDOG
                          │
                          ▼
                       ROLLBACK
                          │
                          ▼
                   KNOWN-GOOD FW
                          │
                          ▼
                  🛡️ SAFE MODE
```

---

##  Safe Operational Mode

Rollback is not the end of recovery. After a failed firmware update:

```text
Failed Firmware ──► Rollback ──► Known-Good Firmware ──► SAFE MODE
```

The NXP demonstrator enters a **restricted, deterministic state**:

| State | Permitted / Restricted Actions |
|---|---|
| **Safe Mode Allowed (✓)** | Status / indication, Heartbeat, Basic monitoring, Recovery & status commands |
| **Safe Mode Blocked (✗)** | OTA activation, Non-essential functions, Configuration changes, Experimental firmware |

> *Note:* The exact safe outputs are application-specific. Our NXP prototype demonstrates the restricted recovery state without claiming industrial safety functions that are not implemented.

---

##  Fleet Protection

A single device failure should not cascade into a fleet failure.

```text
                    1000 DEVICES
                         │
                         ▼
                     v4.0 OTA
                         │
                         ▼
                      5% CANARY
                         │
                  ┌──────┴──────┐
                  │             │
               HEALTHY       FAILURE
                  │             │
                  ▼             ▼
               CONTINUE      ROLLBACK
                                │
                                ▼
                           SAFE MODE
                                │
                                ▼
                         FAILURE RATE ↑
                                │
                                ▼
                      🚨 AUTO HALT
                                │
                                ▼
                       PROTECT 95%
```

```text
Result:
Bad Release ──► Canary Failure ──► Automatic Rollout Halt ──► Remaining Fleet Protected
```

---

##  Where It Matters

The NXP board is our physical demonstrator. The problem applies universally across critical infrastructure:

```text
EV Charging Networks
        │
Smart Energy Meters
        │
Industrial PLCs / Controllers
        │
Distributed Energy Systems
        │
IoT / Edge Gateways
        │
Robotics & Automation
        │
        ▼
REMOTE FIRMWARE RESILIENCE
```

---

##  What Makes It Different?

| Traditional OTA | Secure OTA Guardian |
|---|---|
| `Download` ➔ `Install` ➔ `Reboot` | `VERIFY` ➔ `INSTALL SAFELY` ➔ `HEALTH CHECK` ➔ `CONFIRM` |
| *Failure = Brick / Downtime* | **On Failure:** `ROLLBACK` ➔ `SAFE MODE` ➔ `INVESTIGATION` ➔ `APPROVED RECOVERY` |
| *Fleet Impact: 100% exposure* | **Fleet Level:** `CANARY` ➔ `MONITOR` ➔ `DETECT FAILURE` ➔ `HALT ROLLOUT` ➔ `PROTECT FLEET` |

---

## ⚙️ Core Features

| Feature | Purpose |
|---|---|
|  **Digital Signature** | Reject unauthorized firmware |
|  **SHA-256** | Detect firmware tampering |
|  **Dual-Bank Firmware** | Preserve known-good firmware during upgrades |
|  **Anti-Downgrade** | Prevent rollback attacks to older vulnerable versions |
|  **Health-Gated Boot** | Detect firmware that boots successfully but fails logic checks |
|  **Watchdog Recovery** | Automatically reset hangs, deadlocks, and kernel crashes |
|  **Automatic Rollback** | Restore previous confirmed firmware upon health failure |
|  **Safe Mode** | Restrict device capabilities post-recovery to isolate faults |
|  **Canary Deployment** | Test staging releases on a 5% target slice |
|  **Automatic Halt** | Instantly abort dangerous rollouts when anomaly thresholds trigger |
|  **Telemetry** | Monitor fleet health and runtime metrics |
|  **Audit Trail** | End-to-end cryptographic tracking of firmware lifecycle events |

---

##  Attack & Failure Scenarios

```text
1. Tampered Firmware           ──► ❌ Verification Failed
2. Unsigned Firmware           ──► ❌ Rejected
3. Downgrade Attempt           ──► ❌ Blocked
4. Wrong Hardware Target       ──► ❌ Compatibility Failed
5. Signed but Broken Firmware  ──► ❌ Health Check Failed ──► ↩️ Rollback ──► 🛡️ Safe Mode
6. Power Interruption          ──► 🛡️ Known-Good Firmware Preserved
```

---

##  System Architecture

```text
                         ┌──────────────────┐
                         │   WEB DASHBOARD  │
                         └────────┬─────────┘
                                  │
                                  ▼
                         ┌──────────────────┐
                         │   OTA CONTROL    │
                         │     PLANE        │
                         └────────┬─────────┘
                                  │
                    ┌─────────────┼─────────────┐
                    ▼             ▼             ▼
                Firmware       Device        Rollout
                Registry      Registry        Engine
                    │             │             │
                    └─────────────┼─────────────┘
                                  │
                                  ▼
                         ┌──────────────────┐
                         │  SECURE OTA      │
                         │     CHANNEL      │
                         └────────┬─────────┘
                                  │
                                  ▼
                    ┌─────────────────────────┐
                    │      NXP DEVICE         │
                    │                         │
                    │   ┌───────┐ ┌───────┐  │
                    │   │BANK A │ │BANK B │  │
                    │   │Known  │ │New FW │  │
                    │   │Good   │ │        │  │
                    │   └───────┘ └───────┘  │
                    │                         │
                    │ • Verification          │
                    │ • Health Check          │
                    │ • Watchdog              │
                    │ • Rollback              │
                    │ • Safe Mode             │
                    └─────────────────────────┘
```

---

##  Demo Flow

Our final demonstration intentionally showcases resiliency against a **correctly signed but functionally broken** firmware build:

```text
v1.0 (Healthy Base)
 │
 ▼
Deploy v2.0 ──► Verification ✓ ──► Health Check ✓ ──► CONFIRMED
 │
 ▼
Deploy v3.0 (Corrupted Logic Test)
 │
 ▼
Signature ✓ ──► Hash ✓ ──► Compatibility ✓
 │
 ▼
Health Check ❌ ──► WATCHDOG ──► ROLLBACK ──► SAFE MODE 🛡️
 │
 ▼
Fleet Rollout HALTED 🚨 ──► Operator Investigation ──► Approved Recovery
```

---

## 🛠️ Hardware: Primary Demonstrator

**Target Board:** `NXP FRDM-MCXN236`

Used to physically demonstrate:
* Custom dual-bank bootloader partition switching
* On-device cryptographic verification
* Watchdog & hardfault-triggered rollbacks
* Safe Operational Mode isolation
* Live runtime telemetry transmission

---

## 📁 Repository Structure

```text
secure-ota-guardian-sih-2026/
│
├── embedded/          # NXP firmware + bootloader
├── backend/           # OTA control plane & orchestrator
├── frontend/          # Fleet dashboard
├── firmware/          # Test firmware release binaries
├── security/          # Signing, hashing, & key management
├── simulation/        # Fleet & canary load simulation
├── docs/              # Architecture + SIH proposal documentation
├── scripts/           # Automation & provisioning scripts
│
├── README.md
└── .gitignore
```

---

##  Project Goal


> **Secure the update. Validate the firmware. Recover the device. Protect the fleet.**

Build a cyber-resilient firmware lifecycle platform that:

- 🔐 Securely verifies firmware before execution
- ❤️ Validates firmware health after boot
- ↩️ Automatically rolls back failed updates
- 🛡️ Places recovered devices into Safe Operational Mode
- 🚨 Stops faulty releases from spreading across the fleet
- 🌐 Enables controlled, staged firmware deployment
```

---

## 🔒 License & Intellectual Property

© 2026 Secure OTA Guardian Team. All rights reserved.  
*This repository and its contents are proprietary. No permission is granted to use, copy, modify, distribute, sublicense, or commercially exploit this project or its source code without prior written permission from the copyright holders.*
