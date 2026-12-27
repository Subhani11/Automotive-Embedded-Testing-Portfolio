# AVS-01 CAN Network Validation Results

## 1. Validation Environment
- Software: Vector CANoe 11
- Programming language: CAPL
- Network database: AVS01_Vehicle_Network.dbc
- Network: AVS-01
- Test type: Offline ECU simulation and CAN monitoring

## 2. Implemented Validation Features

| Feature | Implementation Status |
|---|---|
| Four ECU message transmissions | Completed |
| CAN message reception monitoring | Completed |
| Message reception counters | Completed |
| Communication timeout detection | Completed |
| Communication recovery detection | Completed |
| Cycle-time monitoring | Completed |
| Short-cycle error detection | Completed |
| Long-cycle error detection | Completed |
| Alive-counter transmission | Completed |
| Alive-counter validation | Completed |
| Alive-counter rollover handling | Completed |
| Signal plausibility checks | Completed |
| Measurement-stop summary | Completed |

## 3. Configured Timing Limits

| ECU | Cycle Time | Allowed Range | Timeout |
|---|---:|---:|---:|
| EMS | 100 ms | 90–110 ms | 300 ms |
| ABS | 20 ms | 18–22 ms | 100 ms |
| Cluster | 100 ms | 90–110 ms | 300 ms |
| Headlamp | 100 ms | 90–110 ms | 300 ms |

## 4. Validation Observations
The project includes four independent CAPL ECU simulation nodes and a separate CAN monitoring node.

The monitoring implementation includes:
- Independent timeout timers and recovery flags.
- Individual cycle-time measurement and error counters.
- A reusable alive-counter validation function with separate ECU state.
- Signal range checks based on raw values.
- A summary of message and monitoring error counts at measurement stop.

## 5. Test Execution Record
Record the actual execution results after running each test scenario.

| Test | Execution Result | Evidence |
|---|---|---|
| Normal message monitoring | [Record result] | CAN Trace screenshot |
| ECU timeout and recovery | [Record result] | Write Window screenshot |
| Cycle-time fault injection | [Record result] | Write Window screenshot |
| Alive-counter fault injection | [Record result] | Write Window screenshot |
| Invalid signal injection | [Record result] | Write Window screenshot |

## 6. Conclusion
The AVS-01 project implements a CAPL-based CAN network monitoring system for four simulated automotive ECUs. It demonstrates multi-ECU simulation, message supervision, timeout handling, cycle-time monitoring, alive-counter validation, and signal plausibility checks.

This project is intended as an offline CANoe simulation portfolio project and does not represent physical ECU or vehicle-level validation.
