# Firmware

## Overview

This section documents the custom firmware for the V1 Sonoff RE5V1C module. The factory firmware is to be replaced with firmware developed for this platform.

Firmware must support the V1 device functions and keep local LAN control independent of cloud availability when the phone and module share a reachable local network.

## Documents

| Document | Purpose | Status |
|---|---|---|
| [Firmware Workflow Diagram](Firmware-Workflow-Diagram) | High-level startup, provisioning, connectivity and command flow | Draft |
| [Firmware Workflow](Firmware-Workflow) | Step-by-step explanation of the workflow and unresolved implementation choices | Draft |
| [Device Onboarding and Provisioning](04-Device-Onboarding-and-Provisioning.md) | Device registration, Wi-Fi/BLE pairing, claiming and credential provisioning | Draft |
| [Firmware-to-Cloud Communication Contract](05-Firmware-Cloud-Communication-Contract.md) | MQTT topics, payloads, device shadows and offline communication | Draft |

## Firmware Responsibilities

- Initialize the device and its relay hardware.
- Load or establish device configuration and network credentials.
- Support the agreed provisioning process.
- Join the configured Wi-Fi/LAN network.
- Provide a local LAN control path.
- Establish cloud connectivity and MQTT communication when internet access is available.
- Process ON/OFF and inching commands.
- Participate in scheduled operations; schedule execution ownership is TBD.
- Report the relay state through local and cloud paths where available.

## Topics to Document Next

- Provisioning and credential lifecycle.
- LAN transport, discovery and local authorization.
- MQTT topics and payload contracts.
- Device Shadow desired/reported-state contract.
- Relay defaults, restart behaviour and failure handling.
- Scheduling execution and offline behaviour.
- Firmware update strategy.

## Related Sections

- [Platform Requirements](../01-Foundation/Platform-Requirements)
- [IoT Core](../03-IoT-Core/IoT-Core.md)
- [Cloud](../05-Cloud/Cloud)
