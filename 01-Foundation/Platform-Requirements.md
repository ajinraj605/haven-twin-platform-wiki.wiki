# Platform Requirements

## 1. Product Purpose

The Smart Device Management Platform is a general-purpose connected-device control and management system. Gate automation is one supported use case, not the platform's defining scope.

## 2. V1 Hardware Baseline

| Item | V1 baseline |
|---|---|
| Module | Sonoff RE5V1C |
| Wi-Fi SoC | ESP8285 |
| Firmware | Replace stock firmware with platform firmware |
| Output | Single relay / dry-contact output |
| Wi-Fi onboarding | Physical-button-triggered Wi-Fi SoftAP |

The current device uses a temporary SoftAP opened after a physical-button long-press during normal runtime. The mobile app connects to the device and reads its identity from a local device-information endpoint.

## 3. V1 Functional Requirements

| ID | Requirement | Description |
|---|---|---|
| FR-01 | Relay ON/OFF | Request relay ON or OFF and read the device-reported electrical relay state. |
| FR-02 | Inching | Activate the relay for a requested duration, then deactivate it automatically. Runtime limits must be validated on hardware. |
| FR-03 | Scheduling | Create and manage schedules. V1 schedule evaluation is performed locally by the device using synchronized schedule configuration. |
| FR-04 | Cloud control | Accept remote commands through AWS IoT Core when the device has internet connectivity. |
| FR-05 | LAN control | Control the device directly over the local network without internet access. |
| FR-06 | Provisioning and claiming | Discover the device over SoftAP, configure Wi-Fi, register its cloud identity and associate it with an authenticated user. |
| FR-07 | State reporting | Report the actual relay output state locally and to AWS IoT Core when cloud connectivity is available. |
| FR-08 | Ownership release | Allow the current owner to release a device through an authenticated backend workflow so it can be recommissioned by another owner. |

## 4. Connectivity Behaviour

| Situation | Expected behaviour |
|---|---|
| LAN and internet available | Prefer direct LAN control when the phone can reach the device; cloud remains available for remote use and synchronization. |
| LAN available, internet unavailable | LAN control continues. Cloud MQTT reconnects independently. |
| LAN unavailable, internet available | Local control is unavailable; cloud control can operate if the device and backend remain connected. |
| Both unavailable | App control is unavailable. Device-local behaviour and relay safety rules still apply. |

A local-network outage is different from an internet outage. LAN operation is possible only while the phone and device remain on the same reachable network.

## 5. Identity and Trust

- The device's Wi-Fi **station MAC address** is the canonical hardware identifier stored as `macAddress`.
- The app obtains this value from the device after joining its SoftAP and calling the local device-information endpoint. No printed identifier, QR code or customer-entered identifier is part of onboarding.
- MAC address is an identifier, not an authentication secret. AWS IoT authentication uses a unique per-device X.509 certificate after activation.
- The AWS IoT Thing name is derived from the MAC address and is created during first successful cloud activation, not at the factory.
- Amazon Cognito owns user identity. The application database stores Cognito `sub` as the user reference for device ownership.
- Initial claiming requires an authenticated app session, a matching available factory-inventory record and a user-initiated physical setup action. A MAC match alone is not proof of hardware authenticity.

See [Thing Registry and Identity](../03-IoT-Core/IoT-Thing-Registry-and-Identity), [Database Data Model](../04-Database/Database-Data-Model), [Device Activation and Claiming](../02-Firmware/Device-Activation-and-Claiming) and [Device Ownership and Deprovisioning](../02-Firmware/Device-Ownership-and-Deprovisioning).

## 6. Platform Responsibility Boundaries

| Component | Responsibility |
|---|---|
| Device firmware | Relay control, inching, local API, local schedules, Wi-Fi, SoftAP provisioning and AWS IoT MQTT client |
| Mobile application | Cognito sign-in, SoftAP connection, device identity discovery, Wi-Fi onboarding, LAN/cloud control and device presentation |
| Amazon Cognito | User registration, authentication and token issuance |
| Backend APIs | Cognito JWT validation, user/device authorization, factory-inventory checks, activation reservation, provisioning-claim issuance and application operations |
| Application database | Factory inventory, activation sessions, device metadata, user-device association and application configuration |
| AWS IoT Core | Device certificates, Thing registry, MQTT messaging, Fleet Provisioning and Device Shadow |

## 7. V1 Scope and Future Scope

**V1 included:** RE5V1C custom firmware, relay ON/OFF, inching, local schedules, SoftAP Wi-Fi provisioning, one active owner per device with authenticated release/recommissioning, AWS IoT Core communication, remote control and LAN control.

**Future scope:** BLE as an optional provisioning transport for future compatible hardware; sensor inputs and gate-position feedback; multi-user sharing; support for additional qualified hardware models; advanced automation.

## 8. V1 Decisions

| ID | Decision | V1 position |
|---|---|---|
| PL-01 | Device identifier | Wi-Fi station MAC address, normalized uppercase colon-separated in application data |
| PL-02 | Identity discovery | Read `macAddress` from the device-information endpoint after SoftAP connection |
| PL-03 | Provisioning transport | Wi-Fi SoftAP, opened only by a user long-press after normal startup |
| PL-04 | AWS Thing creation | First successful AWS Fleet Provisioning `RegisterThing` during user activation |
| PL-05 | Device cloud identity | Unique X.509 client certificate per device; no shared permanent fleet certificate |
| PL-06 | Claiming model | One active Cognito owner per device; authenticated release and recommissioning are supported; simultaneous sharing is out of scope |
| PL-07 | Local control | HTTP API over LAN with mDNS discovery; authenticated local session required |
| PL-08 | Command conflict | Firmware serializes commands; last successfully applied command determines actual relay state |
| PL-09 | Cloud state | Device Shadow reports actual state and holds durable configuration; one-shot actions use MQTT commands |
| PL-10 | Schedules | Schedule definitions are application-managed and synchronized to the device for local execution |

## 9. Known Hardware Limitations

The selected RE5V1C/ESP8285 carries material credential-protection and product-lifecycle limitations. Treat production suitability as an explicit release gate; see [Security and Production Readiness](../07-Appendix/Security-and-Production-Readiness) for the evidence and required controls.
