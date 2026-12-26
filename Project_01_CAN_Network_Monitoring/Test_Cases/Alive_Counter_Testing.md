# Alive Counter Monitoring – Test Cases

## 1. Objective
Verify sequential alive-counter behavior for all four simulated ECUs.

## 2. Counter Configuration

| Message | Signal | Start Bit | Length | Range |
|---|---|---:|---:|---|
| EMS_Data01 | EMS_AliveCounter | 56 | 8 | 0–255 |
| ABS_Data01 | ABS_AliveCounter | 56 | 8 | 0–255 |
| Cluster_Data01 | Cluster_AliveCounter | 56 | 8 | 0–255 |
| Headlamp_Data01 | Lamp_AliveCounter | 56 | 8 | 0–255 |

## 3. Planned Test Cases

- AC_001: Verify counter increments on every transmission.
- AC_002: Verify counter rollover from 255 to 0.
- AC_003: Verify repeated counter detection.
- AC_004: Verify unexpected counter sequence detection.
- AC_005: Verify counter monitoring after communication recovery.

## 4. Test Results
To be completed after CANoe validation.
