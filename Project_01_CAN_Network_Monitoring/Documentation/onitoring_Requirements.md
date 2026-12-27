# CAN Monitoring Requirements

## 1. Purpose
Define the functional requirements for the AVS-01 CAN network monitoring system.

## 2. Functional Requirements

| Requirement ID | Requirement | Implementation |
|---|---|---|
| MON-001 | Monitor EMS_Data01 | Implemented |
| MON-002 | Monitor ABS_Data01 | Implemented |
| MON-003 | Monitor Cluster_Data01 | Implemented |
| MON-004 | Monitor Headlamp_Data01 | Implemented |
| MON-005 | Count received messages | Implemented |
| MON-006 | Detect ECU communication timeout | Implemented |
| MON-007 | Detect communication recovery | Implemented |
| MON-008 | Monitor message cycle time | Implemented |
| MON-009 | Detect short-cycle violations | Implemented |
| MON-010 | Detect long-cycle violations | Implemented |
| MON-011 | Validate alive-counter sequence | Implemented |
| MON-012 | Handle alive-counter rollover | Implemented |
| MON-013 | Validate signal ranges | Implemented |
| MON-014 | Display monitoring summary | Implemented |

## 3. Timing Requirements

| ECU | Expected Cycle | Allowed Range | Timeout |
|---|---:|---:|---:|
| EMS | 100 ms | 90–110 ms | 300 ms |
| ABS | 20 ms | 18–22 ms | 100 ms |
| Cluster | 100 ms | 90–110 ms | 300 ms |
| Headlamp | 100 ms | 90–110 ms | 300 ms |

## 4. Alive-Counter Requirements
- Counter length: 8 bits.
- Increment: 1 per transmitted message.
- Expected rollover: 255 to 0.
- Each ECU must have independent monitoring state.
- Unexpected counter sequences must be reported.

## 5. Signal Validation Requirements
The CAN Monitor compares received raw signal values against the configured valid raw ranges in the AVS-01 DBC.

## 6. Reporting Requirements
At measurement stop, the CAN Monitor reports total received messages, short-cycle errors, long-cycle errors, and alive-counter errors for each ECU.

Invalid signal detections are reported in the Write Window when they occur.
