# Smart Device Management Platform

## Overview

This wiki is the working technical reference for the Smart Device Management Platform. It is organized by system area so that engineers and AI development tools can locate requirements, workflows, interfaces and design decisions without relying on duplicated summaries.

V1 uses the **Sonoff RE5V1C** as its target module with custom firmware replacing the factory firmware. The platform is general-purpose; gate control is one example application, not the platform's only use case.

## Documentation Map

| Section | Start here | Purpose |
|---|---|---|
| Foundation | [Foundation](Foundation) | Platform requirements, hardware baseline and release scope |
| Firmware | [Firmware](Firmware) | Device firmware workflow and implementation responsibilities |
| IoT Core | [IoT Core](IoT-Core) | AWS IoT Core, MQTT and device-shadow responsibilities |
| Database | [Database](Database) | Application data boundaries and device records |
| Cloud | [Cloud](Cloud) | Backend services, authentication and cloud command path |
| Mobile App | [Mobile App](Mobile-App) | User-facing workflows and device control |
| Appendix | [Appendix](Appendix) | Glossary, references and supporting material |

## V1 Facts to Preserve

- **Target hardware:** Sonoff RE5V1C.
- **Firmware:** Factory firmware is to be replaced with custom-developed firmware.
- **Core device functions:** Relay ON/OFF, scheduled operation and inching.
- **Connectivity:** Cloud control plus local LAN control. LAN control must remain possible during an internet outage when the mobile device and module are on the same reachable local network.
- **User identity:** Managed by Amazon Cognito. The application database is not a user-account or credential store.
- **Application database:** Intended for device-related records. Device ownership may reference a Cognito subject identifier; do not create a separate local user identity store unless the design is explicitly changed.
- **Future direction:** Additional input-capable hardware and sensor feedback may be considered later. Gate-position sensing is not part of V1.

## How to Use This Wiki for Development

1. Read [Platform Requirements](Platform-Requirements) before proposing or implementing a feature.
2. Read [Firmware Workflow Diagram](Firmware-Workflow-Diagram) and [Firmware Workflow](Firmware-Workflow) before changing device startup, connectivity or command handling.
3. Treat items marked **TBD**, **Pending** or **Proposed** as unresolved. Do not silently turn them into implementation requirements.
4. Keep the LAN command path distinct from the cloud command path. An internet outage must not disable LAN control when the local network remains available.
5. Keep the relay's reported electrical state distinct from the physical state of the equipment it controls. V1 has no gate-position sensor feedback.
6. Update the relevant source document when an architecture decision is confirmed; avoid copying the same detailed explanation into multiple overview pages.

## Status Convention

| Status | Meaning |
|---|---|
| Draft | Initial content exists and requires engineering review |
| Pending | Work or a decision has not started / is awaiting confirmation |
| Confirmed | Agreed project requirement or design decision |
| TBD | Not yet decided; implementation must not assume a value |
| Implemented | Delivered and verified in the implementation |

## Navigation and Ordering

`_Sidebar.md` defines the visible navigation order for this GitHub Wiki. The `.order` files are maintained as ordering manifests for portability and future tooling; GitHub Wiki does not natively use `.order` to order its page navigation.
