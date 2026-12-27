# Test Case: CAN Message Monitoring

## 1. Objective

Verify that the CAN Monitor node correctly receives and counts messages transmitted by all four simulated ECUs.

## 2. Test Environment

- Software: Vector CANoe 11
- Programming Language: CAPL
- Network: AVS-01
- Mode: Offline CANoe simulation

## 3. Test Setup

The following ECU messages are monitored:

| ECU | CAN Message | CAN ID | Expected Cycle |
|---|---|---:|---:|
| EMS | EMS_Data01 | 0x100 | 100 ms |
| ABS | ABS_Data01 | 0x101 | 20 ms |
| Cluster | Cluster_Data01 | 0x102 | 100 ms |
| Headlamp | Headlamp_Data01 | 0x103 | 100 ms |

## 4. Test Procedure

1. Load the AVS-01 DBC into CANoe.
2. Start the CANoe measurement.
3. Enable all four ECU simulation nodes.
4. Observe the transmitted messages in the CAN Trace window.
5. Allow the simulation to run.
6. Stop the measurement.
7. Check the message reception counts reported by CAN_Monitor.

## 5. Expected Result

- All four ECU messages should be received.
- Message counters should increment as messages arrive.
- The CAN Trace should show the expected CAN identifiers.
- The monitoring summary should display the received message count for each ECU.

## 6. Actual Result

All four simulated ECU messages were received successfully by the CAN Monitor.
Message counters incremented during the simulation.
The CAN Trace displayed the expected CAN IDs:
0x100, 0x101, 0x102 and 0x103.
The monitoring summary displayed the received message counts for all four ECUs.

## 7. Test Status

PASS
