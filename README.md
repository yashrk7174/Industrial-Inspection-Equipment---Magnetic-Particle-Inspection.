# Automated Magnetic Particle Inspection (MPI) System

## 📌 Project Overview
This repository contains the Programmable Logic Controller (PLC) firmware, hardware configurations, and sequence control tracking for an **Automated Magnetic Particle Inspection (MPI) Machine**. Built to run on industrial-grade PLCs, the control system delivers robust automation, automated part-handling sequence tracking, and high-accuracy magnetic field application for non-destructive testing (NDT) of ferromagnetic components.

The system relies on high-speed industrial communication interfaces to synchronize component magnetization, fluid application, and visual inspection positioning with minimal cycle times.

---

## 🏗️ Core Architecture & Modules

The repository structures the inspection firmware into distinct operational blocks designed to handle real-time field tasks:

### 1. Main Sequencer Loop (`DEM R02.01.00.00`)
**NDT Phase Transitions:** Manages primary automated NDT phases, including component ingestion, automated pneumatic/hydraulic clamping, multidirectional magnetization induction, bath fluid application, drain cycles, and automated part discharge.

### 2. Motion & Position Controller (V90 Servo Integration)
**High-Precision Indexing:** Manages servo positioning tables using coordinated drive profile maps.
**Scanning Synchronization:** Facilitates automated rotation or linear indexing of the component during ultraviolet (UV) or digital camera scanning.

### 3. Magnetization Power Management (G120C Integration)
**Field Profiling:** Controls variable current outputs via frequency drive profiles to establish precise circular and longitudinal magnetic fields.
**Hardware Protection:** Ensures standardized peak amperage delivery without overheating induction hardware.

### 4. Safety & Interlocking Routines
**Enclosure Protection:** Employs strict software safeties tied directly to hardware interlocks.
**Current Inhibition:** Magnetization current is completely inhibited unless pneumatic tailstocks are fully locked, and UV-absorbing curtains or physical enclosure light-curtains are closed and verified.

---

## 📂 Repository Structure

```text
├── config/             # Network topologies, XML configurations, and drive parameters
├── src/
│   ├── Main_Seq.scl    # Component ingestion and NDT inspection loop sequencer
│   ├── Motion_Ctrl.scl # V90 servo position tracking and rotation profiles
│   ├── Current_Mgmt.scl# G120C drive current parameters for magnetization fields
│   └── Safeties.scl    # Light-curtain, E-Stop, and clamping safety constraints
├── hmi/                # Inspection parameter entry and alarm logging interface screens
└── docs/               # Amperage calibration charts, I/O mapping, and wiring schematics
