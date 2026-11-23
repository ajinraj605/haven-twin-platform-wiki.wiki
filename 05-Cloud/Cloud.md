# Cloud

## Overview

This section documents the backend and AWS services used for user-facing APIs, authorization, device messaging and cloud-side orchestration.

## Responsibility Boundaries

- **Amazon Cognito:** Owns user identity, registration/authentication and token issuance.
- **Backend APIs:** Validate authenticated requests, apply application authorization and coordinate cloud operations. Exact service/API design is pending.
- **Application database:** Stores device-related application records; it is not the user-account store.
- **AWS IoT Core:** Provides the cloud device communication path and device-shadow functionality.
- **Local LAN path:** Is separate from the cloud path. It supports local control during an internet outage when the phone and module are on the same reachable network.

## Cloud Architecture

The proposed high-level component layout and communication boundaries are shown in [Cloud Architecture Diagram](Cloud-Architecture-Diagram). The diagram distinguishes confirmed platform responsibilities from AWS service integrations whose detailed triggers and workflows are still pending.

## Planned AWS Service Integrations

The initial project breakdown references **AWS Lambda** and **Amazon SQS** for backend processing and orchestration. Their exact responsibilities, triggers, queue design and message contracts are to be defined in the cloud architecture and workflow documents; do not infer those details from this overview.

## Topics

| Topic | Description | Status |
|---|---|---|
| Cloud Architecture | AWS components and service interactions | Draft |
| Cloud Workflow | Request and device-command processing | Pending |
| Backend APIs | Mobile-to-cloud API definitions | Pending |
| Authentication and Authorization | Cognito integration, token validation and access rules | Pending |
| Device Security | IoT identity, certificates and IoT policies | Pending |
| Data Security | Encryption and data-access controls | Pending |

## Design Note

The cloud path must not be treated as the only way to control a device. The V1 local LAN control requirement is defined in [Platform Requirements](Platform-Requirements) and the firmware connectivity workflow.

## Architecture Notes

- The mobile application authenticates users through Amazon Cognito and uses backend APIs for cloud-side application operations.
- Backend authorization must verify that the authenticated user is permitted to access the requested device.
- The backend uses the application database for device records and user-device associations.
- AWS IoT Core provides the cloud MQTT path between the device and cloud services, including Device Shadow synchronization.
- Local LAN control is a separate path between the mobile application and device. It must remain usable during an internet/cloud outage when the local network is available.
- AWS Lambda and Amazon SQS are planned integrations. Their triggers, responsibilities, queue design and message contracts are not yet defined; the diagram therefore does not assign them an assumed processing flow.

## Related Sections

- [Firmware](Firmware)
- [IoT Core](IoT-Core)
- [Database](Database)
- [Mobile App](Mobile-App)
