# Platform Requirements and Scope

## 1. Purpose

Define the platform baseline and the V1 implementation boundary. The platform is a general-purpose connected-device management system; it is not limited to gate automation or any single application.

## 2. V1 Hardware Baseline

| Item | V1 decision |
|---|---|
| Target module | Sonoff RE5V1C |
| Firmware | Replace factory firmware with custom-developed firmware |
| Switching interface | Module relay output |
| Device category | Wi-Fi-connected switching/control module |

The RE5V1C is the selected V1 hardware. Support for other hardware models is not implied by this selection and requires a separate compatibility decision.

## 3. V1 Functional Requirements

| ID | Requirement | Description |
|---|---|---|
| FR-01 | Relay ON/OFF | A user can request the relay to turn ON or OFF and view the device's reported relay state. |
| FR-02 | Inching | The relay can be activated for a configured duration and then deactivated automatically. Exact duration limits and defaults are TBD. |
| FR-03 | Scheduling | A user can create, manage, enable and disable scheduled device operations. Schedule recurrence and execution location are TBD. |
| FR-04 | Cloud control | A device can receive supported commands through the cloud-connected device communication path when internet and cloud connectivity are available. |
| FR-05 | LAN control | A user can control the device locally when the mobile device and module are connected to the same reachable local network. This path must not require internet access. |
| FR-06 | Device onboarding | A device can be provisioned, registered and associated with an account. Detailed onboarding flow is documented in the relevant implementation design. |
| FR-07 | State reporting | The device reports its relay state through the available local and cloud communication paths. The exact state contract is defined in the IoT Core and firmware design. |

## 4. Connectivity Requirements

The platform has two distinct control paths:

| Path | When it is available | Dependency |
|---|---|---|
| Local LAN control | The mobile device and module are on the same reachable local network | Local Wi-Fi/LAN connectivity; internet is not required |
| Cloud control | The device, mobile application and cloud services can reach the required internet services | Internet connectivity and cloud service availability |

**Internet-outage requirement:** If internet access is unavailable but the local network remains operational, the mobile application must still be able to control the module over the LAN. The local control path must not depend on AWS IoT Core or another internet-hosted service being reachable.

LAN control is not available if the local network itself is unavailable, the mobile device is not on that network, or network isolation/firewall rules prevent local communication.

The LAN transport protocol, device discovery method, local authorization and cloud/LAN command-selection behaviour are not yet specified. These are open design decisions, not assumptions.

## 5. Platform Responsibility Boundaries

| Component | Responsibility / boundary |
|---|---|
| Custom firmware | Device initialization, relay behaviour, inching, local LAN command handling and cloud device communication |
| Mobile application | User interface, authentication flow, device onboarding and command initiation over the applicable control path |
| Amazon Cognito | User identity, registration/authentication and token issuance. User credentials are not stored in the application database. |
| Cloud backend | Application APIs, authorization checks and cloud-side orchestration. Exact AWS service mapping is documented in the Cloud section. |
| AWS IoT Core | Cloud device connectivity, MQTT messaging and device-shadow functionality. It is not the local LAN control path. |
| Application database | Device-related application records and metadata. It is not a user-account or credential store. |

For device ownership, a device record may reference the Cognito `sub` value as an external owner identifier. This does not create a locally managed user record; confirm the exact field and access rules in the database schema.

## 6. V1 Scope

### Included

- Sonoff RE5V1C as the V1 target module.
- Replacement of the factory firmware with custom firmware.
- Device provisioning and registration.
- Relay ON/OFF control.
- Configurable inching operation.
- Scheduled device operations.
- Remote cloud control.
- Local LAN control during internet outages when the mobile device and module remain on the same reachable LAN.
- Cognito-based user identity and authentication.
- Device-related application records in the database.
- AWS IoT Core integration and device-state reporting.

### Not Included in V1

- Additional custom hardware designed with external sensor inputs.
- Gate-position sensing or other physical-equipment feedback requiring those future inputs.
- A claim that relay state alone confirms the physical position of a gate or other equipment.
- Support for other device models without a separate compatibility decision.

## 7. Example Applications

The core functions are intended to be reusable across multiple applications. Examples include general electrical load switching, appliance control, scheduled equipment operation and gate control. Gate operation is one use case for inching; it does not define or limit the platform's overall purpose.

## 8. Future Direction

A later hardware revision may add input interfaces for external sensors. This could support reporting physical equipment conditions, such as gate-open or gate-closed position. That hardware and its sensor functionality are future possibilities only and are outside the current V1 scope.

## 9. Open Decisions

| ID | Decision | Status |
|---|---|---|
| OD-01 | LAN command transport and local API | TBD |
| OD-02 | Device discovery on the local network | TBD |
| OD-03 | Authentication/authorization for local LAN commands | TBD |
| OD-04 | Behaviour when LAN and cloud commands arrive close together | TBD |
| OD-05 | State reconciliation after cloud connectivity returns | TBD |
| OD-06 | Schedule execution location and behaviour during internet outages | TBD |
| OD-07 | Inching duration limits, defaults and interruption behaviour | TBD |
| OD-08 | Provisioning method and credential lifecycle | TBD |
| OD-09 | Exact device ownership reference and database fields | TBD |

## 10. Change Control

Changes to the V1 hardware, core functionality or scope must be recorded here after they are agreed. Detailed implementation choices belong in the relevant Firmware, IoT Core, Database, Cloud or Mobile App documents.
