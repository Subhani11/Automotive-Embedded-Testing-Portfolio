# Test Case: CAN Message Cycle-Time Monitoring

## 1. Objective
Verify that the CAN Monitor measures message intervals and detects cycle-time violations.

## 2. Cycle-Time Configuration

| ECU | Expected Cycle | Minimum | Maximum |
|---|---:|---:|---:|
| EMS | 100 ms | 90 ms | 110 ms |
| ABS | 20 ms | 18 ms | 22 ms |
| Cluster | 100 ms | 90 ms | 110 ms |
| Headlamp | 100 ms | 90 ms | 110 ms |

## 3. Test Procedure
1. Start all four ECU simulation nodes.
2. Start the CAN Monitor.
3. Allow normal message transmission.
4. Verify that the monitor calculates intervals between consecutive messages.
5. Introduce a shorter or longer transmission interval in an ECU simulation node.
6. Observe the Write Window for cycle-time violations.
7. Stop the measurement and check the short-cycle and long-cycle error counts.

## 4. Expected Result
- The monitor should calculate the interval between consecutive messages.
- Intervals below the minimum should be classified as short-cycle errors.
- Intervals above the maximum should be classified as long-cycle errors.
- The first received message should establish the timing baseline.
- After a communication timeout, the first recovered message should establish a new baseline.

## 5. Actual Result
Cycle-time monitoring was implemented for all four ECU messages using a common calculation function and individual timing data. Separate short-cycle and long-cycle error counters were implemented for each ECU.

## 6. Test Status
Implementation completed. Mark PASS after confirming normal timing and injected timing violations in CANoe.
