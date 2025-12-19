# Dual-Storage Priority Power Management Architecture (DSPPMA)

DSPPMA is a system-level power management architecture for portable electronic devices that experience high load variability, extended charging periods, and accelerated battery degradation.

Most consumer devices rely on a single lithium battery to simultaneously handle charging, active load delivery, and idle operation. This places thermal and electrical stress on the battery and reduces long-term lifespan. DSPPMA explores an alternative approach focused on **energy flow control** rather than increased battery capacity.

---

## Core Idea

The architecture separates energy storage into two electrically isolated domains:

- **Primary Battery**  
  Exclusively powers the system load.

- **Secondary Battery (Reserve)**  
  Never directly powers the load and is used only for controlled energy buffering.

All energy movement is governed by a **state-based control strategy** that prioritizes battery health, predictable power delivery, and thermal stability.

---

## High-Level System Behavior

- External power prioritizes charging of the primary battery  
- The secondary battery charges only after the primary reaches a defined condition  
- During idle or low-load states, the secondary battery may replenish the primary through a controlled transfer path  
- Under active load, the secondary battery remains fully isolated  

This approach avoids parallel battery coupling while still allowing reserve energy to be used intelligently.

---

## State-Based Control Model

DSPPMA is governed by a finite state machine (FSM) that controls charging, isolation, and energy transfer behavior based on system conditions.

The FSM defines **behavioral states**, not implementation details.

Typical states include:

- **CHARGING** – External power present, priority charging enforced  
- **ACTIVE** – System under load, primary battery supplies power, reserve isolated  
- **IDLE** – Minimal load, monitoring active  
- **TRANSFER** – Controlled reserve-to-primary energy transfer during safe conditions  

> The FSM diagram included in this repository represents **conceptual system behavior only**.  
> Specific thresholds, timing, control signals, and component-level logic are intentionally omitted.

---

## Design Philosophy

DSPPMA focuses on **architecture and control logic**, not battery chemistry or consumer-ready product design.

The project is intentionally hardware-agnostic at this stage. Component selection, electrical parameters, and tuning values are treated as implementation details rather than defining features.

The primary goal is to validate whether strict prioritization and isolation can improve long-term system behavior under real-world usage patterns.

---

## Current Status

- Architecture defined  
- State-based behavior modeled  
- Bench-level prototype development in progress  
- Focus on validating priority enforcement, isolation, and safe energy transfer  

Detailed schematics, control code, and parameter values are intentionally excluded from public documentation.

---

## Why This Matters

As portable devices demand more power in smaller form factors, battery management becomes a **system problem**, not just a chemistry problem.

DSPPMA explores how architectural decisions can:
- Reduce charging and thermal stress  
- Improve energy predictability  
- Potentially extend usable battery lifespan  

All without increasing battery size or cost.

---

## Author

**Manqoba Percy Mhlanga**  
Student | Hardware Systems | Power & Audio Electronics  
Johannesburg, South Africa
