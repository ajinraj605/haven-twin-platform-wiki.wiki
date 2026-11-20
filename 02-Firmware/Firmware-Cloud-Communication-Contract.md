
# Firmware-to-Cloud Communication Contract

## 1. Overview

This document defines the communication contract between device firmware and the cloud infrastructure.

It establishes the expected communication mechanisms, MQTT topic structure, message formats, device state synchronization and offline behaviour.

AWS IoT Core will serve as the primary device-to-cloud communication layer for V1.

The communication contract must support remote device control, status reporting, configuration synchronization and local operation during internet outages.

## 2. Communication Architecture

The platform supports two primary device communication paths: local LAN communication and cloud communication.

The mobile application uses the local LAN path when the device is reachable on the same network. Cloud communication provides remote access and centralized state synchronization.

The primary communication paths are:

1. **Device to Cloud:** Device status, telemetry and reported state through MQTT.
2. **Cloud to Device:** Control commands and configuration updates through AWS IoT Core.
3. **Mobile App to Cloud:** User commands, device configuration and status requests through backend APIs.
4. **Cloud to Mobile App:** Device information, operation results and synchronized status.
5. **Mobile App to Device (LAN):** Direct local communication for device control when both are connected to the same reachable network.

LAN and cloud communication must operate independently. Cloud connectivity must not be a prerequisite for local device operation.

## 3. Communication Protocols

### 3.1 MQTT

MQTT will be used for device-to-cloud communication through AWS IoT Core.

The communication mechanism must support:

- Device status reporting.
- Relay control commands.
- Device configuration updates.
- Device shadow synchronization.
- Connection and disconnection handling.
- Cloud reconnection and state synchronization.

### 3.2 Local Network Communication

The platform must support direct local device control when the mobile application and device are connected to the same reachable local network.

LAN is the preferred communication path when local connectivity is available.

Expected behaviour:

- The mobile application communicates directly with the device over LAN.
- ON/OFF operations remain available without internet connectivity.
- Inching operations remain available without internet connectivity.
- Local commands must not depend on AWS IoT Core availability.
- Successful local operations update the device's actual reported state.
- Updated device state is synchronized with AWS IoT Core when cloud connectivity is available.

The local communication protocol, device discovery mechanism and authentication method are TBD.

## 4. MQTT Topic Structure

A consistent topic structure must be maintained for device communication.

The following is a proposed topic naming convention:

| Topic | Direction | Purpose |
|---|---|---|
| `devices/{deviceId}/status` | Device → Cloud | Device status updates |
| `devices/{deviceId}/telemetry` | Device → Cloud | Device information and telemetry |
| `devices/{deviceId}/commands` | Cloud → Device | Control commands |
| `devices/{deviceId}/config` | Cloud → Device | Configuration updates |
| `devices/{deviceId}/events` | Device → Cloud | Device events and operation results |

`{deviceId}` represents the unique platform device identifier.

The final topic structure, topic authorization policies and MQTT QoS levels must be defined before implementation.

## 5. Message Payload Structure

All application-level MQTT messages should use a consistent JSON structure.

### 5.1 Control Command

Example relay ON command:

```json
{
  "commandId": "cmd-001",
  "deviceId": "device-001",
  "command": "relay_set",
  "parameters": {
    "state": "ON"
  },
  "timestamp": "2026-11-19T10:00:00Z"
}
```

### 5.2 Inching Command

```json
{
  "commandId": "cmd-002",
  "deviceId": "device-001",
  "command": "inching",
  "parameters": {
    "durationMs": 1000
  },
  "timestamp": "2026-11-19T10:00:00Z"
}
```

### 5.3 Device Status

```json
{
  "deviceId": "device-001",
  "relayState": "OFF",
  "connectivity": "ONLINE",
  "firmwareVersion": "1.0.0",
  "timestamp": "2026-11-19T10:00:00Z"
}
```

These payloads are illustrative proposed formats. Final field names, enumerations, validation rules and acknowledgement structures are TBD.

## 6. Device Shadow Synchronization

AWS IoT Device Shadow will be used to maintain the cloud representation of device configuration and reported state.

### 6.1 Desired State

Represents the state or configuration requested by the cloud.

Example:

```json
{
  "state": {
    "desired": {
      "relayState": "ON",
      "inchingDurationMs": 1000
    }
  }
}
```

### 6.2 Reported State

Represents the actual state reported by the device.

Example:

```json
{
  "state": {
    "reported": {
      "relayState": "ON",
      "inchingDurationMs": 1000,
      "firmwareVersion": "1.0.0"
    }
  }
}
```

### 6.3 Synchronization Behaviour

- The cloud updates the desired state when a remote operation or configuration change is requested.
- The device processes applicable desired-state changes.
- The device reports the resulting actual state.
- Successful LAN-originated operations must also update the reported state in AWS IoT Core.
- AWS IoT Core maintains the desired and reported state.
- State changes made locally must be synchronized when cloud connectivity becomes available.
- Synchronization must account for conflicting or outdated desired-state information.

**Important:** Relay state represents the electrical output state of the module. It does not necessarily represent the physical state of connected equipment.

## 7. Offline Behaviour

The platform must account for internet outages, cloud disconnections and local network availability.

### 7.1 Internet Unavailable, Local Network Available

When the mobile application and device are connected to the same reachable local network:

- Local device control remains available.
- ON/OFF operations continue to work.
- Inching operations continue to work.
- Device operation does not depend on AWS IoT Core.
- The device maintains its local reported state.
- Cloud synchronization resumes when internet connectivity is restored.

### 7.2 Local Network Unavailable

When the device cannot communicate with the local network:

- LAN control is unavailable.
- The device follows its defined standalone operating behaviour.
- The firmware attempts network reconnection according to the configured retry strategy.
- Cloud reachability depends on whether the device has an alternative working internet connection.

### 7.3 Cloud Connectivity Lost

When the device has local network connectivity but cannot reach AWS IoT Core:

- Local control continues.
- The cloud client attempts reconnection independently.
- Local state changes are maintained by the device.
- Cloud connectivity status remains distinguishable from local device availability.
- Pending state synchronization is handled after reconnection.

### 7.4 Cloud Reconnection

After cloud connectivity is restored:

- The device re-establishes its MQTT connection.
- Device authentication is performed.
- The current actual device state is reported.
- Pending state synchronization is handled.
- Outdated desired states must not incorrectly overwrite newer local state.
- Duplicate or outdated commands must be handled safely.

The exact retry, buffering and conflict-resolution mechanisms are TBD.

## 8. Command Handling Requirements

Firmware must implement consistent command handling for both cloud and local control.

- Validate incoming commands.
- Validate command parameters.
- Execute supported operations.
- Return or report operation results.
- Handle invalid commands and execution failures.
- Avoid unintended repeated execution of commands.
- Maintain consistent relay behaviour regardless of command source.
- Update the local reported state after successful operations.
- Synchronize the reported state with AWS IoT Core when connected.

LAN is the preferred communication path for local control. The detailed handling of simultaneous LAN and cloud commands must be defined separately.

## 9. Open Decisions

| ID | Item | Decision Required | Status |
|---|---|---|---|
| COM-01 | MQTT Topics | Finalize the topic naming convention | TBD |
| COM-02 | MQTT QoS | Define delivery guarantees | TBD |
| COM-03 | Payload Schema | Finalize message structures | TBD |
| COM-04 | LAN Communication | Select local communication protocol | TBD |
| COM-05 | Device Discovery | Define local discovery mechanism | TBD |
| COM-06 | LAN Authentication | Define device-app authentication | TBD |
| COM-07 | Shadow Structure | Finalize desired and reported fields | TBD |
| COM-08 | Offline Buffering | Define state and event buffering | TBD |
| COM-09 | Reconnection | Define retry and synchronization strategy | TBD |
| COM-10 | Command Handling | Define acknowledgement and duplicate handling | TBD |
| COM-11 | Command Conflicts | Define simultaneous LAN/cloud command handling | TBD |
| COM-12 | State Reconciliation | Define stale desired-state handling | TBD |

## 10. Related Documents

- [Firmware](Firmware.md)
- [Firmware Workflow](Firmware-Workflow.md)
- [Firmware Workflow Diagram](Firmware-Workflow-Diagram.md)
- [Device Onboarding and Provisioning](Device-Onboarding-and-Provisioning.md)
- [IoT Core](../03-IoT-Core/IoT-Core.md)
- [Database](../04-Database/Database.md)
- [Cloud](../05-Cloud/Cloud.md)
- [Mobile App](../06-Mobile-App/Mobile-App.md)
