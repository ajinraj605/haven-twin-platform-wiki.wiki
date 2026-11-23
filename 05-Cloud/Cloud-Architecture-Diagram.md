# Cloud Architecture Diagram

## Purpose

This diagram shows the proposed high-level cloud architecture for the Smart Device Management Platform. It represents component responsibilities and known communication paths, not a finalized AWS deployment or API design.

## Architecture

```mermaid
flowchart TB
    subgraph Client[Client Layer]
        APP[Mobile Application]
    end

    subgraph Identity[Identity Layer]
        COG[Amazon Cognito\nUser registration, authentication\nand token issuance]
    end

    subgraph Cloud[Cloud Application Layer]
        API[Backend APIs\nToken validation, authorization\nand application operations]
        DB[(Application Database\nDevice records and\nuser-device associations)]
        LAMBDA[AWS Lambda\nPlanned processing\nresponsibilities TBD]
        SQS[Amazon SQS\nPlanned messaging / queueing\nworkflow TBD]
    end

    subgraph IoT[AWS IoT Layer]
        IOT[AWS IoT Core\nMQTT device connectivity]
        SHADOW[Device Shadow\nDesired and reported state]
    end

    DEVICE[Wi-Fi Device\nCustom Firmware]

    APP -->|Sign-in / authentication| COG
    COG -->|Tokens| APP
    APP -->|Authenticated cloud requests| API
    API -->|Validate token / user access| COG
    API <--> |Read and update application records| DB
    API <--> |Cloud device operations / state access| IOT
    DEVICE <-->|MQTT messages| IOT
    IOT <--> SHADOW

    APP -.->|Direct local LAN control; bypasses cloud| DEVICE
```

## Component Responsibilities

| Component | Responsibility | Status / Notes |
|---|---|---|
| Mobile Application | User interface, authentication flow, onboarding and device operations | Application requirements documented; API and LAN details TBD |
| Amazon Cognito | User identity, registration/authentication and token issuance | Defined responsibility |
| Backend APIs | Validate authenticated requests, enforce device access and coordinate cloud operations | Required platform layer; exact API hosting and service design TBD |
| Application Database | Store device records, application configuration and user-device associations | Logical data requirements documented; database technology/schema TBD |
| AWS IoT Core | Device MQTT communication and cloud device connectivity | Planned cloud device communication service |
| Device Shadow | Maintain cloud-desired and device-reported state | Proposed fields and synchronization documented in IoT Core page |
| AWS Lambda | Backend processing / orchestration | Planned; triggers and responsibilities TBD |
| Amazon SQS | Asynchronous message queueing | Planned; producers, consumers and queue design TBD |
| Device Firmware | Execute relay operations and communicate with LAN/cloud paths | V1 firmware workflow documented |

## Communication Paths

### Cloud Path

1. The user authenticates through Amazon Cognito.
2. The mobile application sends authenticated requests to backend APIs.
3. Backend APIs validate the token and check the user's access to the requested device.
4. The backend reads or updates application-level device records in the application database.
5. Cloud device operations and state access use AWS IoT Core and the device communication contract.
6. Device firmware exchanges MQTT messages with AWS IoT Core and reports device state through the Device Shadow.

The exact API endpoints, MQTT command flow, acknowledgements and backend-to-IoT integration are to be defined in their respective contracts.

### Local LAN Path

When the mobile application and device are on the same reachable local network, the application can communicate directly with the device. This path does not depend on Cognito, backend APIs, the application database or AWS IoT Core being reachable at that moment. Local authorization and LAN transport/discovery mechanisms remain TBD. Device state changes made locally are synchronized to AWS IoT Core when cloud connectivity is available, as defined in the firmware and IoT Core documentation.

### Planned Asynchronous Processing

AWS Lambda and Amazon SQS are included because they are referenced in the project plan. Their exact triggers, producer/consumer relationships, processing responsibilities, retry behaviour and message schemas have not yet been specified. They are therefore shown as planned services without an assumed connection to a specific event source or workflow.

## Open Architecture Decisions

| ID | Decision | Status |
|---|---|---|
| CLOUD-01 | Backend API hosting and API gateway/service layout | TBD |
| CLOUD-02 | API endpoint and request/response contracts | TBD |
| CLOUD-03 | Backend-to-IoT Core command and state integration | TBD |
| CLOUD-04 | Lambda responsibilities, triggers and execution flow | TBD |
| CLOUD-05 | SQS queue type, producers, consumers and message contracts | TBD |
| CLOUD-06 | Backend authorization and device-ownership checks | TBD |
| CLOUD-07 | Cloud-side retries, error handling and observability | TBD |
| CLOUD-08 | Network boundaries, secrets and service permissions | TBD |

## Related Documents

- [Cloud](Cloud)
- [Platform Requirements](../01-Foundation/Platform-Requirements)
- [Device Onboarding and Provisioning](../02-Firmware/Device-Onboarding-and-Provisioning)
- [Firmware Cloud Communication Contract](../02-Firmware/Firmware-Cloud-Communication-Contract)
- [IoT Core](../03-IoT-Core/IoT-Core)
- [Database](../04-Database/Database)
- [Mobile App](../06-Mobile-App/Mobile-App)
