# Test Case: Signal Plausibility and Range Validation

## 1. Objective
Verify that the CAN Monitor identifies signal values outside their configured valid ranges.

## 2. Signal Validation Configuration
The following limits are based on the AVS-01 DBC definitions. In the current CANoe configuration, `this.SignalName` returns raw signal values.

| Message | Signal | Valid Raw Range |
|---|---|---:|
| EMS_Data01 | Engine_Speed | 0–24000 |
| EMS_Data01 | Vehicle_Speed | 0–250 |
| EMS_Data01 | Gear | 0–6 |
| EMS_Data01 | Ignition_Status | 0–1 |
| ABS_Data01 | Wheel_Speed | 0–30000 |
| ABS_Data01 | Brake_Pressure | 0–10000 |
| ABS_Data01 | ABS_Active | 0–1 |
| Cluster_Data01 | Display_Speed | 0–250 |
| Cluster_Data01 | Display_Gear | 0–6 |
| Cluster_Data01 | Warning_Lamp | 0–1 |
| Headlamp_Data01 | High_Beam | 0–1 |
| Headlamp_Data01 | Low_Beam | 0–1 |
| Headlamp_Data01 | DRL | 0–1 |
| Headlamp_Data01 | Lamp_Fault | 0–1 |

## 3. Test Procedure
1. Start the CANoe measurement.
2. Verify normal signal values in the received messages.
3. Change a selected signal in its ECU simulation node to an invalid value.
4. Observe the CAN Monitor Write Window.
5. Verify that the corresponding invalid-signal message is displayed.
6. Restore the signal to a valid value.

## 4. Expected Result
- Values inside the configured ranges should be accepted.
- Values outside the configured ranges should trigger an invalid-signal message.
- Signal checks should operate independently for each ECU message.

## 5. Actual Result
Signal range checks were implemented in the message handlers for EMS, ABS, Cluster, and Headlamp. Raw-value limits were used according to the configured DBC scaling factors.

## 6. Test Status
Implementation completed. Confirm invalid-value injection in CANoe before marking the fault-detection test PASS.
