# AWS IoT Core

AWS IoT Core is the cloud device identity, MQTT messaging and Device Shadow service for the platform. Detailed contracts are split into focused pages.

## Documents

| Document | Source of truth |
|---|---|
| [Thing Registry and Identity](IoT-Thing-Registry-and-Identity) | MAC-based identity, Thing attributes, certificate relationship and Thing creation timing |
| [Device Shadow](IoT-Device-Shadow) | Desired/reported state and synchronization rules |
| [MQTT Topics and Payloads](IoT-MQTT-Contract) | Topic names, QoS, command/event/status payloads and policy scope |

## V1 Decisions

- Canonical device identifier: Wi-Fi station MAC address (`macAddress`).
- Thing name: `mac-` followed by the 12 lowercase hexadecimal MAC digits.
- Thing creation: during first user activation when Fleet Provisioning `RegisterThing` succeeds, not during factory programming.
- Authentication: unique per-device X.509 certificate and least-privilege IoT policy.
- One-shot operations: MQTT commands. Durable configuration and reported state: Device Shadow.
- Local LAN control does not depend on AWS IoT Core.

## Responsibility Boundary

AWS IoT Core does not own Cognito user accounts or application device ownership. The application database records the factory inventory and the Cognito `sub` association; AWS IoT Core represents the cloud-connected device identity and communication state.
