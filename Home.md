# Smart Device Management Platform

## Overview

This wiki is the engineering reference for the Smart Device Management Platform. It separates product scope, firmware, AWS IoT contracts, application data and cloud workflows so each technical topic has one authoritative document.

V1 targets the **Sonoff RE5V1C (ESP8285)** with custom firmware replacing the stock firmware. The platform is general-purpose; gate automation is one supported use case.

## V1 Architecture Decisions

- Canonical hardware identity: the device's Wi-Fi **station MAC address**, stored as `macAddress`.
- The mobile app discovers `macAddress` from the connected device's local provisioning endpoint after joining its temporary SoftAP.
- Customer Wi-Fi setup uses a physical-button-triggered SoftAP during normal runtime. BLE remains a possible provisioning transport for future compatible hardware.
- Factory provisioning flashes firmware, reads the station MAC, records factory inventory and runs acceptance tests. It does not create the customer AWS IoT Thing or install a permanent device certificate.
- The AWS IoT Thing and permanent X.509 certificate are created during first customer activation through AWS IoT Fleet Provisioning.
- Amazon Cognito manages user identity. The backend validates Cognito tokens and associates `macAddress` with Cognito `sub` after successful activation.
- LAN control and local schedules remain independent of cloud availability when local network and device-time conditions allow.
- Device Shadow stores durable configuration and reported state; one-shot ON/OFF/inching operations use command messages.

## Documentation Map

| Section | Start here | Purpose |
|---|---|---|
| Foundation | [Foundation](01-Foundation/Foundation) | Product scope and requirements |
| Firmware | [Firmware](02-Firmware/Firmware) | Runtime, factory programming, activation and ownership lifecycle |
| IoT Core | [AWS IoT Core](03-IoT-Core/IoT-Core) | Thing registry, Shadow and MQTT contracts |
| Database | [Application Database](04-Database/Database) | Factory inventory, activation and ownership data |
| Cloud | [Cloud](05-Cloud/Cloud) | AWS service boundaries and cloud workflows |
| Mobile App | [Mobile App](06-Mobile-App/Mobile-App) | Onboarding and user-facing control |
| Appendix | [Appendix](07-Appendix/Appendix) | Security constraints, decisions and references |

## Hardware and Security Constraint

The RE5V1C/ESP8285 is a constrained pilot target, and its security limitations must be addressed before production approval. See [Security and Production Readiness](07-Appendix/Security-and-Production-Readiness) for the hardware risk assessment and release gates.

## Development Rules

1. Read [Platform Requirements](01-Foundation/Platform-Requirements) before implementing features.
2. Read [Factory Provisioning](02-Firmware/Factory-Provisioning) and [Device Activation and Claiming](02-Firmware/Device-Activation-and-Claiming) before changing device identity or onboarding.
3. Use the IoT Core pages as the source of truth for Thing, Shadow and MQTT schemas.
4. Use [Database Data Model](04-Database/Database-Data-Model) for application-side records.
5. Do not store user passwords, AWS IAM credentials or device private keys in the application database.
6. Do not treat relay output state as physical gate/equipment state.
7. Use the [Architecture Decision Register](07-Appendix/Decision-Register) to distinguish baselines from validation gates.
8. Update one authoritative page and link to it; avoid duplicating full schemas across sections.
