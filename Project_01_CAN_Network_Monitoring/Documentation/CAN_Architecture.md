# AVS-01 Vehicle CAN Network Architecture

## 1. Overview
AVS-01 is a fictional automotive CAN network created for a CAPL-based ECU simulation and CAN network monitoring project.

The network contains four simulated ECU nodes and one central monitoring node.

## 2. Network Architecture

### EMS_Simulation
- Transmits `EMS_Data01`
- CAN ID: 0x100
- Cycle time: 100 ms
- Simulates engine and vehicle-related signals.

### ABS_Simulation
- Transmits `ABS_Data01`
- CAN ID: 0x101
- Cycle time: 20 ms
- Simulates wheel speed, ABS status, and brake pressure.

### Cluster_Simulation
- Transmits `Cluster_Data01`
- CAN ID: 0x102
- Cycle time: 100 ms
- Simulates display speed, gear, and warning status.

### Headlamp_Simulation
- Transmits `Headlamp_Data01`
- CAN ID: 0x103
- Cycle time: 100 ms
- Simulates low beam, high beam, DRL, and lamp fault status.

### CAN_Monitor
- Receives all four ECU messages.
- Counts received messages.
- Detects communication timeouts and recovery.
- Monitors message cycle times.
- Checks alive-counter sequences.
- Performs signal plausibility validation.
- Reports monitoring results when measurement stops.

## 3. Communication Configuration
- Network: CAN
- Identifier type: Standard 11-bit
- DLC: 8 bytes for all four messages
- Nominal bitrate: 500 kbit/s (project assumption; verify against CANoe network settings).

## 4. Message Summary

| Message | CAN ID | DLC | Transmitter |
|---|---:|---:|---|
| EMS_Data01 | 0x100 | 8 | EMS |
| ABS_Data01 | 0x101 | 8 | ABS |
| Cluster_Data01 | 0x102 | 8 | Cluster |
| Headlamp_Data01 | 0x103 | 8 | Headlamp |

## 5. Design Approach
Each ECU simulation node transmits its own message. The CAN Monitor is a separate receiver-only node responsible for monitoring and validation.

A common CAPL function is used for reusable cycle-time and alive-counter checks. Arrays maintain independent monitoring state for each ECU.

## 6. Simulation Limitation
All ECU nodes are logical CANoe CAPL Program Nodes. They represent simulated ECUs and are not physical vehicle controllers.
