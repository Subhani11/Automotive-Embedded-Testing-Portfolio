# CANoe Simulation Setup

## 1. Overview
This document describes the CANoe configuration and simulation setup used for the AVS-01 CAN network monitoring project.

## 2. Software Environment
- CANoe Version: Vector CANoe 11
- Programming Language: CAPL
- Network Database: AVS01_Vehicle_Network.dbc
- Network Type: CAN
- Execution Mode: Offline Simulation

## 3. CANoe Program Nodes
The CANoe configuration contains five CAPL Program Nodes:

| Program Node | Function |
|---|---|
| EMS_Simulation | Transmits EMS_Data01 periodically |
| ABS_Simulation | Transmits ABS_Data01 periodically |
| Cluster_Simulation | Transmits Cluster_Data01 periodically |
| Headlamp_Simulation | Transmits Headlamp_Data01 periodically |
| CAN_Monitor | Monitors all four ECU messages |

## 4. CAN Message Configuration

| Message | CAN ID | DLC | Cycle Time |
|---|---:|---:|---:|
| EMS_Data01 | 0x100 | 8 | 100 ms |
| ABS_Data01 | 0x101 | 8 | 20 ms |
| Cluster_Data01 | 0x102 | 8 | 100 ms |
| Headlamp_Data01 | 0x103 | 8 | 100 ms |

All messages use standard 11-bit CAN identifiers.

## 5. Simulation Procedure
1. Open the AVS-01 CANoe configuration file.
2. Confirm that the AVS-01 DBC is loaded correctly.
3. Confirm that all five CAPL Program Nodes are present.
4. Start the CANoe measurement.
5. Verify periodic ECU message transmission in CAN Trace.
6. Observe monitoring messages in the Write Window.
7. Stop the measurement and inspect the monitoring summary.

## 6. Monitoring Functions
The CAN_Monitor node provides:
- Message reception counters.
- ECU communication timeout and recovery detection.
- Message cycle-time monitoring.
- Alive-counter sequence validation.
- Signal range validation.
- Monitoring summary at measurement stop.

## 7. Network Configuration Note
The project uses a nominal bitrate of 500 kbit/s as its network configuration assumption. Confirm the actual bitrate in the CANoe network settings before using this document as a record of the configured setup.

## 8. Simulation Limitation
All four ECU nodes are CAPL-based simulated nodes. This project demonstrates offline CAN communication and monitoring; no physical vehicle ECUs are connected.
