# Firmware Workflow

## 1. Purpose and Status

This document explains the proposed V1 firmware workflow for the Sonoff RE5V1C module. It complements [Firmware Workflow Diagram](Firmware-Workflow-Diagram). The flow identifies responsibilities and interaction points without prematurely selecting protocols or implementation details that have not been agreed.

## 2. Startup and Configuration

1. **Power-on/reset:** Firmware starts after the module receives power or is reset.
2. **Hardware initialization:** Initialize the required MCU peripherals and relay-control interface. Exact initialization order and electrical-safe defaults must be verified against the hardware.
3. **Load configuration:** Read persisted device identity, network configuration and other saved settings.
4. **Provisioning check:** Determine whether valid network and device configuration is available.
5. **Provisioning when required:** If configuration is missing or invalid, enter the approved provisioning flow. The provisioning transport and UX are TBD.
6. **Network connection:** Join the configured local Wi-Fi/LAN network. Retry behaviour and timeout policy are TBD.

## 3. Start the Runtime Services

After the device joins the local network, initialize the device-control services:

| Service | Responsibility |
|---|---|
| Relay control | Apply validated ON/OFF and inching operations to the relay |
| Local LAN control | Accept supported commands from the mobile application on the same reachable local network |
| Cloud communication | Connect to AWS IoT Core using the agreed MQTT contract when internet access is available |
| Scheduling integration | Deliver scheduled operations to the same command-handling path; execution location is TBD |
| State reporting | Make the relay's reported state available locally and publish it to the cloud when connected |

The local LAN service must not wait for a successful AWS IoT Core connection before becoming usable. The cloud client should connect and retry independently.

## 4. Command Sources and Processing

Commands may originate from:

- The mobile application over the local LAN.
- The cloud/device messaging path when cloud connectivity is available.
- A schedule trigger. The location of schedule evaluation (device, cloud or another component) is TBD.

All command sources should enter a common validation and relay-control path. This keeps ON/OFF and inching behaviour consistent regardless of where a command originates.

Proposed processing sequence:

1. Receive a command from an available source.
2. Validate the command type and required parameters.
3. Pass a supported operation to the relay-control logic.
4. For ON/OFF, apply the requested relay state.
5. For inching, activate the relay and deactivate it after the configured duration.
6. Update the reported relay state.
7. Return a response through the local path and publish the state to AWS IoT Core when cloud connectivity is available.

The command schema, acknowledgement format, duplicate-command handling and command-priority rules remain TBD.

## 5. Connectivity Modes

| Device LAN | Internet/cloud | Expected behaviour |
|---|---|---|
| Available | Available | Local LAN control and cloud control can be available. Path selection and conflict handling are TBD. |
| Available | Unavailable | Local LAN control remains available to a mobile device on the same reachable LAN. Cloud commands and cloud synchronization are unavailable until connectivity returns. |
| Unavailable | Available | Device cannot be reached through the local LAN path. Cloud reachability depends on whether the device itself has a working route to the internet. |
| Unavailable | Unavailable | Neither local LAN nor cloud control is available. Relay behaviour during this condition must be specified separately. |

An internet outage is not the same as a local-network outage. The V1 LAN requirement applies only when the local Wi-Fi/LAN path remains operational and the mobile device and module can reach each other.

## 6. State and Cloud Reconnection

The relay's reported state represents the module's relay state. It must not be interpreted as proof of the physical position or condition of the connected equipment. V1 does not include the future sensor inputs required for gate-position feedback.

When cloud connectivity is restored, the firmware must resume the agreed AWS IoT Core communication and report the current device state. The exact reconciliation policy for any state changes made while offline, including desired/reported-state handling, is TBD and must be defined in the IoT Core communication contract.

## 7. Scheduling

Scheduled operations are part of the V1 feature scope. The component responsible for evaluating schedule time and generating the trigger has not yet been selected. Regardless of where the schedule is evaluated, a triggered operation should use the common command and relay-control path described above.

Do not assume that schedules continue during an internet outage until the execution location and persistence requirements are decided.

## 8. Error Handling and Recovery

The implementation design must define:

- Behaviour when stored network credentials are invalid.
- Retry and backoff behaviour for local-network and cloud reconnection.
- Relay output behaviour during boot, reset and firmware failure.
- Handling of invalid or unsupported commands.
- Inching timer behaviour during reset or power loss.
- State reporting after reconnection.

These are design decisions to be confirmed; this document does not assign unverified relay defaults or timing values.

## 9. Open Design Decisions

| ID | Decision | Status |
|---|---|---|
| FW-OD-01 | Provisioning transport and flow | TBD |
| FW-OD-02 | Local LAN protocol, discovery and authentication | TBD |
| FW-OD-03 | MQTT topics, payloads and acknowledgement contract | TBD |
| FW-OD-04 | Relay safe state during boot, reset and failure | TBD |
| FW-OD-05 | Inching range, default and interruption behaviour | TBD |
| FW-OD-06 | Schedule execution location and offline behaviour | TBD |
| FW-OD-07 | LAN/cloud command priority and conflict handling | TBD |
| FW-OD-08 | Cloud state reconciliation after offline operation | TBD |
| FW-OD-09 | Firmware update and recovery strategy | TBD |

## 10. Related Documents

- [Platform Requirements](../01-Foundation/Platform-Requirements)
- [Firmware Workflow Diagram](../02-Firmware/Firmware-Workflow-Diagram)
- [IoT Core](../03-IoT-Core/IoT-Core)
- [Cloud](../05-Cloud/Cloud)
