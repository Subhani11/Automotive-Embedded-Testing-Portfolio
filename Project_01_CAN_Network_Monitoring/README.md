# Project 01 – CAN Network Monitoring and Fault Detection

## Overview

An automotive CAN network monitoring project developed using Vector CANoe 11 and CAPL.

## Objectives

- Monitor multiple CAN messages.
- Detect message timeouts.
- Monitor CAN message cycle times.
- Validate alive counters.
- Perform signal plausibility checks.
- Detect communication recovery.

## Vehicle Network

AVS-01 is a fictional vehicle network created for this portfolio.

| ECU | Message | CAN ID | Cycle Time |
|---|---|---|---|
| EMS | EMS_Data01 | 0x100 | 100 ms |
| ABS | ABS_Data01 | 0x101 | 20 ms |
| Cluster | Cluster_Data01 | 0x102 | 100 ms |
| Headlamp | Headlamp_Data01 | 0x103 | 100 ms |

## Tools

- Vector CANoe 11
- Vector CANdb++
- CAPL
- CAN / DBC

## Project Status

In development.
