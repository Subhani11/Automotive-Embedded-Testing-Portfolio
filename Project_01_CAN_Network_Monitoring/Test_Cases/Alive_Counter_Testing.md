# Test Case: Alive-Counter Monitoring

## 1. Objective
Verify that the CAN Monitor detects missing, repeated, or unexpected alive-counter values.

## 2. Alive-Counter Configuration

| ECU | Alive-Counter Signal | Start Bit | Length |
|---|---|---:|---:|
| EMS | EMS_AliveCounter | 56 | 8 |
| ABS | ABS_AliveCounter | 56 | 8 |
| Cluster | Cluster_AliveCounter | 56 | 8 |
| Headlamp | Lamp_AliveCounter | 56 | 8 |

## 3. Counter Behaviour
Each simulated ECU increments its 8-bit alive counter for every transmitted message.

Expected sequence: `0, 1, 2, ... 254, 255, 0, 1 ...`

The counter wraps from 255 back to 0.

## 4. Test Procedure
1. Start all four ECU simulation nodes.
2. Observe the alive-counter signals in CAN Trace.
3. Verify that each counter increments with its message transmission.
4. Verify rollover from 255 to 0.
5. Introduce a repeated or skipped counter value in a simulation node.
6. Observe the CAN Monitor for an alive-counter error.
7. Verify that the error counter for the affected ECU increments.

## 5. Expected Result
- Normal sequential counter values should be accepted.
- Counter rollover from 255 to 0 should be accepted.
- Repeated or skipped counter values should be detected.
- Each ECU should maintain independent counter-monitoring state.
- Counter errors should be counted separately for each ECU.

## 6. Actual Result
Alive-counter transmission was implemented in all four ECU simulation nodes. A common CAPL validation function was implemented in the CAN Monitor using separate previous-counter values, first-reception flags, and error counters for each ECU. The implementation supports 8-bit rollover handling.

## 7. Test Status
Implementation completed. Confirm the injected repeated/skipped counter scenario before marking the fault-detection test PASS.
