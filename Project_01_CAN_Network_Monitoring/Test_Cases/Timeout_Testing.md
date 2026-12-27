# Test Case: ECU Communication Timeout and Recovery

## 1. Objective
Verify detection of missing ECU messages and communication recovery.

## 2. Timeout Configuration

| ECU | Message | Timeout |
|---|---|---:|
| EMS | EMS_Data01 | 300 ms |
| ABS | ABS_Data01 | 100 ms |
| Cluster | Cluster_Data01 | 300 ms |
| Headlamp | Headlamp_Data01 | 300 ms |

## 3. Test Procedure
1. Start the CANoe measurement with all four ECU simulation nodes active.
2. Verify that messages are received normally.
3. Stop or disable one ECU's message transmission.
4. Observe the CAN Monitor Write Window.
5. Verify that a communication-lost message appears after the configured timeout.
6. Restore the ECU transmission.
7. Verify that a communication-restored message appears.

## 4. Expected Result
- The monitor should detect missing messages after the configured timeout.
- A communication-lost message should be reported once per communication-loss event.
- Communication recovery should be reported when the next message arrives.
- Timeout monitoring should restart after recovery.

## 5. Actual Result
The CAN Monitor implements individual timeout timers and communication status flags for all four ECUs. It reports communication loss and recovery separately for EMS, ABS, Cluster, and Headlamp.

## 6. Test Status
Implementation completed. Mark PASS only after confirming timeout and recovery behaviour in CANoe.
