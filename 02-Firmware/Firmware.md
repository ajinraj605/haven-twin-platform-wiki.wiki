# Firmware

Custom firmware replaces the stock firmware on the V1 Sonoff RE5V1C. This page is the firmware index; detailed flows are maintained in focused documents.

## Documents

| Document | Responsibility |
|---|---|
| [Firmware Workflow Diagram](Firmware-Workflow-Diagram) | Startup, runtime services and event flow |
| [Firmware Workflow](Firmware-Workflow) | Runtime behaviour and execution rules |
| [Device Onboarding and Provisioning](Device-Onboarding-and-Provisioning) | Onboarding lifecycle index |
| [Factory Provisioning](Factory-Provisioning) | Manufacturing station, programmed data and factory acceptance |
| [Device Activation and Claiming](Device-Activation-and-Claiming) | User setup, temporary AWS claim, certificate issuance and Thing creation |
| [Firmware-to-Cloud Communication Contract](Firmware-Cloud-Communication-Contract) | Pointer to the authoritative MQTT/Shadow contract |

## Firmware Responsibilities

- Initialize hardware and place the relay into the electrically validated safe state.
- Read the station MAC address and load provisioned configuration.
- Connect to configured Wi-Fi and expose the local control API.
- Accept physical-button events for user-initiated SoftAP setup mode.
- Execute ON/OFF, inching and locally cached schedules through one serialized command handler.
- Connect to AWS IoT Core with the device-specific X.509 identity.
- Report actual relay state and firmware version.

## Hardware Constraints

The RE5V1C/ESP8285 is the V1 engineering/pilot target. Review [Security and Production Readiness](../07-Appendix/Security-and-Production-Readiness) before production decisions; hardware-specific programming details are in [Factory Provisioning](Factory-Provisioning).
