# Project 01: Automotive CAN Network Monitoring and Fault Detection

## 1. Project Overview

This project implements an automotive CAN network monitoring and fault detection system using **Vector CANoe 11 and CAPL**.

A fictional vehicle network named **AVS-01** is created to simulate multiple vehicle ECUs and monitor their CAN communication.

The monitoring node detects communication failures, timing violations, alive-counter errors, and invalid signal values.

## 2. Tools and Technologies

- Vector CANoe 11
- CAPL (Communication Access Programming Language)
- CAN / DBC
- Vector CANdb++
- Automotive ECU simulation and validation

## 3. Vehicle Network Architecture

The AVS-01 network contains four simulated ECU nodes and one monitoring node.

| ECU / Node | CAN Message | CAN ID | Cycle Time |
|---|---|---:|---:|
| EMS Simulation | EMS_Data01 | 0x100 | 100 ms |
| ABS Simulation | ABS_Data01 | 0x101 | 20 ms |
| Cluster Simulation | Cluster_Data01 | 0x102 | 100 ms |
| Headlamp Simulation | Headlamp_Data01 | 0x103 | 100 ms |
| CAN Monitor | Monitors all four messages | — | — |

All ECUs are simulated using CAPL Program Nodes in CANoe.

## 4. Implemented Features

- Multi-ECU CAN message transmission
- CAN message reception and monitoring
- Message reception counters
- ECU communication timeout detection
- Communication recovery detection
- CAN message cycle-time monitoring
- Minimum and maximum cycle-time violation detection
- Alive-counter sequence validation
- Alive-counter rollover handling (255 to 0)
- Signal plausibility and range validation
- Monitoring summary at measurement stop

## 5. Monitoring Configuration

| ECU | Expected Cycle | Accepted Range | Timeout |
|---|---:|---:|---:|
| EMS | 100 ms | 90–110 ms | 300 ms |
| ABS | 20 ms | 18–22 ms | 100 ms |
| Cluster | 100 ms | 90–110 ms | 300 ms |
| Headlamp | 100 ms | 90–110 ms | 300 ms |

## 6. Repository Structure

- `DBC/` – Custom AVS-01 vehicle network database.
- `CANoe/` – CANoe configuration and simulation setup documentation.
- `CAPL/` – ECU simulation and CAN monitoring programs.
- `Test_Cases/` – Test procedures and expected results.
- `Documentation/` – Network architecture, requirements, and validation results.
- `Screenshots/` – CANoe simulation and test evidence.

## 7. Project Validation

The monitoring functionality is evaluated through CANoe simulation and controlled fault scenarios.

Validation evidence and actual test outcomes are documented in the `Test_Cases/`, `Documentation/`, and `Screenshots/` folders.

## 8. Project Limitations

This project uses simulated ECUs and an offline CANoe environment. It demonstrates CAPL-based network monitoring and validation logic; it does not claim testing on physical vehicle ECUs.

## 9. Outcome

Developed practical experience in CAPL programming, multi-ECU simulation, CAN communication monitoring, timeout handling, cycle-time validation, alive-counter supervision, and signal plausibility checks.
