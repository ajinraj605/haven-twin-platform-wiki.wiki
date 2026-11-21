# IoT Core

## Overview

AWS IoT Core provides the cloud-connected communication layer between device firmware and the platform. It is responsible for MQTT communication, device identity integration and Device Shadow synchronization.

This document defines the proposed device metadata and Device Shadow information for V1. The schemas below are drafts and must be finalized before implementation.

## Responsibility Boundary

- AWS IoT Core manages device connectivity, MQTT messaging and the cloud-side Device Shadow.
- IoT Thing attributes hold device identity and relatively static hardware metadata.
- The Device Shadow maintains the latest cloud-desired state and device-reported state.
- The application database remains the application-level store for device records and user-device associations.
- Amazon Cognito manages user authentication. User credentials are not stored in IoT Core or the application database.
- Local LAN control must continue to work without AWS IoT Core when the mobile application and device are on the same reachable local network.

## Device Information and Metadata

Each physical device will be represented by an AWS IoT Thing. The Thing name should use the platform's unique device identifier. Thing attributes can hold identity and hardware metadata that do not change frequently.

### Proposed Thing Attributes

| Field | Description | Example | Notes |
|---|---|---|---|
| `serialNumber` | Manufacturer or factory-assigned device serial number | `RE5V1C-000001` | Exact serial-number format is TBD. |
| `hardwareModel` | Device hardware model | `Sonoff RE5V1C` | V1 target hardware. |
| `hardwareRevision` | Hardware revision, when available | `rev-A` | Availability and format are TBD. |

The platform device identifier is represented by the Thing name and is used to associate the IoT Thing with the corresponding application database record. The final identifier and naming convention are TBD.

### Firmware Version

Firmware version is dynamic information and should be reported by the device as part of its Device Shadow reported state.

| Field | Description | Example | Location |
|---|---|---|---|
| `firmwareVersion` | Version of the firmware currently running on the device | `1.0.0` | Device Shadow `reported` state |

The firmware version may also be copied into Thing attributes for inventory or fleet-management purposes, but the reported shadow value should represent the version the device is actually running.

### Data Ownership

| Information | Proposed system/location | Purpose |
|---|---|---|
| Device ID / Thing name | AWS IoT Core and application database reference | Correlates the cloud identity with the platform device record. |
| Serial number and hardware model | AWS IoT Thing attributes; may also be referenced in the application database | Identifies the physical device and its hardware. |
| Firmware version | Device Shadow `reported` state | Reports the firmware currently running on the device. |
| User-device association | Application database | Maps a Cognito-authenticated user to a claimed device. |
| User authentication | Amazon Cognito | Handles user identity and authentication. |
| Desired and reported operating state | Device Shadow | Synchronizes requested and device-reported state. |

Avoid maintaining competing values for the same information without defining which system is authoritative.

## Device Shadow Structure

AWS IoT Device Shadow maintains a cloud representation of the device's desired and reported state.

- **Desired state:** the state or configuration requested by the application or cloud.
- **Reported state:** the latest state reported by the device after processing the request or changing locally.

### Desired State

The following fields are proposed for V1:

| Field | Description | Example |
|---|---|---|
| `relayState` | Requested relay output state | `ON` |
| `inchingDurationMs` | Configured inching duration in milliseconds, if this is retained as device configuration | `1000` |

A one-time inching action is an operation, not a persistent state. The final contract must define whether inching is sent only as a command through MQTT or whether a retained duration setting is also maintained in the Shadow.

### Reported State

The device updates the reported state after applying a requested operation or making a local change.

| Field | Description | Example |
|---|---|---|
| `relayState` | Current electrical relay output state reported by the device | `ON` |
| `firmwareVersion` | Firmware version currently running | `1.0.0` |
| `lastStateChange` | Timestamp of the latest relay-state change, when supported | `2026-11-21T09:00:00Z` |

The relay state confirms the electrical output state of the module. It does not confirm the physical state of connected equipment, such as whether a gate is open or closed. Physical position feedback would require additional sensors and is outside the current V1 scope.

### Illustrative Device Shadow

The following JSON shows a proposed structure. It is an example, not a finalized schema.

```json
{
  "state": {
    "desired": {
      "relayState": "ON",
      "inchingDurationMs": 1000
    },
    "reported": {
      "relayState": "ON",
      "firmwareVersion": "1.0.0",
      "lastStateChange": "2026-11-21T09:00:00Z"
    }
  }
}
```

### Synchronization Behaviour

1. A cloud-originated request updates the desired state or is delivered as an MQTT command, depending on the operation type.
2. The device validates and processes the request.
3. The device updates the reported state to reflect the resulting electrical relay output and current firmware version.
4. A successful LAN-originated operation updates the local device state immediately. The device publishes the updated reported state to AWS IoT Core when cloud connectivity is available.
5. When cloud connectivity returns, the device reports its current actual state and resumes synchronization.
6. Reconciliation must prevent an older cloud desired value from unintentionally overriding a newer state change made locally.

The exact conflict-resolution, ordering and offline synchronization mechanisms are TBD. The device must not treat a requested desired value as proof that the operation succeeded.

### Connectivity Information

Connectivity is separate from relay operating state. A connection or disconnection event can be reported through the platform's MQTT/backend status flow. A connectivity value stored in a Shadow is only the last reported value and may become stale when the device disconnects unexpectedly. The final online/offline status mechanism is TBD.

## MQTT and Device Communication

AWS IoT Core uses MQTT for device-to-cloud and cloud-to-device communication. The proposed topic structure, message examples, LAN communication path and offline behaviour are documented in [Firmware Cloud Communication Contract](Firmware-Cloud-Communication-Contract).

## Topics and Status

| Topic | Description | Status |
|---|---|---|
| Device Identity | Thing name, certificate and policy requirements | Pending |
| Device Metadata | Define Thing attributes and device information | Draft |
| MQTT Contract | Topic structure, payloads and acknowledgements | Pending |
| Device Shadow | Define desired/reported fields and synchronization | Draft |
| Reconnection | Cloud reconnect and state reconciliation after offline periods | Pending |

## Open Decisions

| ID | Item | Decision Required | Status |
|---|---|---|---|
| IOT-01 | Thing naming | Finalize the unique device identifier and Thing naming convention | TBD |
| IOT-02 | Thing attributes | Confirm serial number, hardware model and hardware revision fields | TBD |
| IOT-03 | Firmware version | Confirm the reported version format and whether it is also mirrored to Thing attributes | TBD |
| IOT-04 | Shadow schema | Finalize desired and reported field names and data types | TBD |
| IOT-05 | Inching | Decide whether the duration is retained configuration, a one-time MQTT command parameter, or both | TBD |
| IOT-06 | Connectivity status | Define how online/offline status is determined and exposed | TBD |
| IOT-07 | State reconciliation | Define conflict resolution when cloud and local state changes occur while disconnected | TBD |
| IOT-08 | Device identity security | Finalize certificate provisioning, policy association and credential lifecycle | TBD |

## Related Sections

- [Firmware](Firmware)
- [Firmware Workflow](Firmware-Workflow)
- [Device Onboarding and Provisioning](Device-Onboarding-and-Provisioning)
- [Firmware Cloud Communication Contract](Firmware-Cloud-Communication-Contract)
- [Database](Database)
- [Cloud](Cloud)
