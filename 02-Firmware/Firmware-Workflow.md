
# Firmware Workflow

## 1. Purpose and Status

This document explains the proposed V1 firmware workflow for the Sonoff RE5V1C module. It complements [Firmware Workflow Diagram](Firmware-Workflow-Diagram.md).

The flow identifies firmware responsibilities and interaction points without prematurely selecting protocols or implementation details that have not been agreed.

## 2. Startup and Configuration

1. **Power-on/reset:** Firmware starts after the module receives power or is reset.
2. **Hardware initialization:** Initialize the required MCU peripherals and relay-control interface. Exact initialization order and electrical-safe defaults must be verified against the hardware.
3. **Load configuration:** Read persisted device identity, network configuration and other saved settings.
4. **Network connection:** If valid network credentials are available, attempt to join the configured local Wi-Fi/LAN network. Retry behaviour and timeout policy are TBD.
5. **Unprovisioned state:** If network configuration is unavailable or invalid, the device remains in its initial or disconnected state. It must not automatically enter BLE provisioning mode.

BLE provisioning is activated exclusively through a user-initiated physical button long-press interrupt during normal operation. The firmware must not check the button state during boot to determine whether provisioning mode should be activated.

## 3. Start the Runtime Services

After the device completes initialization, the device-control services are initialized. Network-dependent services become operational when their required connectivity is available.

| Service | Responsibility |
|---|---|
| Relay control | Apply validated ON/OFF and inching operations to the relay |
| Local LAN control | Accept supported commands from the mobile application on the same reachable local network |
| Cloud communication | Connect to AWS IoT Core using the agreed MQTT contract when internet access is available |
| BLE provisioning | Activate Wi-Fi provisioning through a user-initiated long-press |
| Scheduling integration | Deliver scheduled operations to the common command-handling path; execution location is TBD |
| State reporting | Make the relay's reported state available locally and synchronize it with the cloud when connected |

The local LAN service must not wait for a successful AWS IoT Core connection before becoming usable.

The cloud client must connect and retry independently without interrupting local device operation.

## 4. Command Sources and Processing

Commands may originate from:

- The mobile application over the local LAN.
- The cloud/device messaging path when cloud connectivity is available.
- A schedule trigger. The location of schedule evaluation (device, cloud or another component) is TBD.

When the mobile application and device can communicate over the same local network, LAN control is the preferred communication path.

All command sources must enter a common validation and relay-control path. This keeps ON/OFF and inching behaviour consistent regardless of where a command originates.

Proposed processing sequence:

1. Receive a command from an available source.
2. Validate the command type and required parameters.
3. Pass a supported operation to the relay-control logic.
4. For ON/OFF, apply the requested relay state.
5. For inching, activate the relay and deactivate it after the configured duration.
6. Update the reported relay state.
7. Make the updated state available through the local LAN service.
8. Synchronize the updated reported state with AWS IoT Core when cloud connectivity is available.

The command schema, acknowledgement format, duplicate-command handling and LAN/cloud conflict-resolution rules remain TBD.

## 5. Connectivity Modes

| Device LAN | Internet/cloud | Expected behaviour |
|---|---|---|
| Available | Available | LAN is the preferred local control path. Cloud communication remains available for remote control and state synchronization. |
| Available | Unavailable | Local LAN control remains available to a mobile device on the same reachable network. Cloud communication retries independently. |
| Unavailable | Available | Local LAN control is unavailable. Cloud control may remain available if the device has a working internet connection through another supported network path. |
| Unavailable | Unavailable | Neither local LAN nor cloud control is available. Standalone relay behaviour must be specified separately. |

An internet outage is not the same as a local-network outage. The V1 LAN requirement applies only when the local Wi-Fi/LAN path remains operational and the mobile device and module can reach each other.

## 6. State and Cloud Synchronization

The relay's reported state represents the module's actual relay output state. It must not be interpreted as proof of the physical position or condition of connected equipment.

V1 does not include the future sensor inputs required for physical equipment or gate-position feedback.

### 6.1 Local State Updates

Whenever a valid command changes the relay state:

1. The firmware updates its local reported state.
2. The updated state becomes available to LAN clients.
3. The firmware publishes the updated reported state to AWS IoT Core when cloud connectivity is available.

### 6.2 Cloud Synchronization

AWS IoT Core maintains the cloud representation of the device state.

- LAN-originated operations must be reflected in the cloud.
- Cloud-originated operations must update the device's reported state after execution.
- The latest actual device state must be synchronized after connectivity is restored.
- Cloud synchronization must not incorrectly overwrite a newer local state with stale desired-state information.

The exact reconciliation policy, command ordering and desired/reported-state conflict handling must be defined in the IoT Core communication contract.

## 7. Scheduling

Scheduled operations are part of the V1 feature scope.

The component responsible for evaluating schedule time and generating the trigger has not yet been selected.

Regardless of where the schedule is evaluated, a triggered operation should use the common command and relay-control path described above.

Do not assume that schedules continue during an internet outage until the execution location and persistence requirements are decided.

## 8. BLE Provisioning

BLE provisioning is initiated exclusively through a physical button long-press.

Expected behaviour:

1. The user performs a long-press on the device's physical button.
2. The firmware detects the button event during normal operation.
3. The provisioning interrupt or event handler initiates BLE provisioning mode.
4. The mobile application discovers the device through BLE.
5. A BLE connection is established.
6. Wi-Fi credentials are transferred securely.
7. The firmware saves and validates the new configuration.
8. The device connects to the configured network.
9. Normal LAN and cloud services resume or reconnect as applicable.

Provisioning must not be triggered automatically during boot, due to missing Wi-Fi credentials, or because of an internet/cloud disconnection.

The exact long-press duration, BLE service definition, provisioning timeout and behaviour during active relay operations are TBD.

## 9. Error Handling and Recovery

The implementation design must define:

- Behaviour when stored network credentials are invalid.
- Retry and backoff behaviour for local-network and cloud reconnection.
- Relay output behaviour during boot, reset and firmware failure.
- Handling of invalid or unsupported commands.
- Inching timer behaviour during reset or power loss.
- State reporting after reconnection.
- BLE provisioning interruption and recovery behaviour.
- Cloud state reconciliation after offline operation.

These are design decisions to be confirmed; this document does not assign unverified relay defaults or timing values.

## 10. Open Design Decisions

| ID | Decision | Status |
|---|---|---|
| FW-OD-01 | BLE provisioning service, long-press duration and timeout | Partially Defined |
| FW-OD-02 | Local LAN protocol, discovery and authentication | TBD |
| FW-OD-03 | MQTT topics, payloads and acknowledgement contract | TBD |
| FW-OD-04 | Relay safe state during boot, reset and failure | TBD |
| FW-OD-05 | Inching range, default and interruption behaviour | TBD |
| FW-OD-06 | Schedule execution location and offline behaviour | TBD |
| FW-OD-07 | LAN/cloud command conflict handling | TBD |
| FW-OD-08 | Cloud state reconciliation after offline operation | TBD |
| FW-OD-09 | Firmware update and recovery strategy | TBD |

## 11. Related Documents

- [Platform Requirements](../01-Foundation/Platform-Requirements.md)
- [Firmware Workflow Diagram](Firmware-Workflow-Diagram.md)
- [Device Onboarding and Provisioning](04-Device-Onboarding-and-Provisioning.md)
- [Firmware-to-Cloud Communication Contract](05-Firmware-Cloud-Communication-Contract.md)
- [IoT Core](../03-IoT-Core/IoT-Core.md)
- [Cloud](../05-Cloud/Cloud.md)
