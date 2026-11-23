# Database

## Overview

The application database stores the platform-level device records, device configuration and user-device associations required by the backend and mobile application.

User identity and authentication are managed by Amazon Cognito. Device connectivity, IoT Thing identity and live desired/reported operating state are handled by AWS IoT Core.

This document defines the proposed information to store in the application database. The field list is a logical data requirement, not a finalized database schema.

## Data Ownership Boundary

| Data | System of record | Notes |
|---|---|---|
| User identity and authentication | Amazon Cognito | Registration, authentication and token issuance are handled by Cognito. Do not duplicate user credentials or user-account records in the application database. |
| Application device records | Application database | Stores device details and application-level metadata needed by backend and mobile workflows. |
| User-device association | Application database, referencing Cognito | Stores the association between a claimed device and the authenticated Cognito user. |
| IoT Thing identity and hardware attributes | AWS IoT Core | Thing name and Thing attributes represent the device's IoT identity and relatively static hardware metadata. |
| Desired and reported device state | AWS IoT Core Device Shadow | Maintains cloud-desired state and the latest state reported by the device. |
| Device credentials | Device secure storage / AWS IoT provisioning | Private keys and certificates must not be stored in ordinary application database records. |

Avoid maintaining competing values for the same information without defining which system is authoritative.

## Proposed Database Information

### 1. Device Record

A device record represents a physical device registered with the platform.

| Field | Description | Example | Requirement |
|---|---|---|---|
| `deviceId` | Unique platform-level device identifier and primary application reference | `device-001` | Required |
| `thingName` | Corresponding AWS IoT Thing name | `device-001` | Required when registered in IoT Core |
| `serialNumber` | Manufacturer- or factory-assigned serial number | `RE5V1C-000001` | Required if available; final format TBD |
| `hardwareModel` | Device hardware model | `Sonoff RE5V1C` | Required |
| `hardwareRevision` | Hardware revision, when available | `rev-A` | Optional / TBD |
| `registrationStatus` | Platform registration lifecycle status | `Registered` | Required |
| `createdAt` | Timestamp when the device record was created | ISO 8601 timestamp | Required |
| `updatedAt` | Timestamp when the device record was last updated | ISO 8601 timestamp | Required |

The `deviceId` must uniquely identify the platform device record and provide the reference used to associate the record with its AWS IoT Thing. The final ID generation and Thing naming conventions are TBD.

### 2. User-Device Association

The database must identify which authenticated user has claimed a device. The user reference must be the Cognito user `sub`, not a locally managed username/password record.

| Field | Description | Example | Requirement |
|---|---|---|---|
| `deviceId` | Reference to the device record | `device-001` | Required |
| `cognitoSub` | Cognito unique user identifier of the claimant | `cognito-sub-value` | Required when claimed |
| `claimedAt` | Timestamp when the device was claimed | ISO 8601 timestamp | Required when claimed |
| `claimStatus` | Current claim association status | `Claimed` | Required |

V1 assumes a device is claimed by one user. Multi-user sharing, delegated access and ownership transfer are not included unless separately approved. The exact association model is TBD.

### 3. Application-Level Device Configuration

Store configuration that the application needs to manage or display and that is not better represented by IoT Thing attributes or the Device Shadow.

| Field | Description | Example | Requirement |
|---|---|---|---|
| `deviceName` | User-friendly name shown in the application | `Front Gate` | Proposed |
| `locationName` | User-defined room, area or installation location | `Main Entrance` | Optional |
| `deviceConfiguration` | Application-managed configuration required for the device | TBD | Structure TBD |

The exact configuration fields and whether schedules are stored in this database remain TBD. Do not assume schedule persistence or execution location until that design is finalized.

### 4. Optional Cached Information

Some information owned by AWS IoT Core may be cached in the application database if it is needed for efficient device-list or administrative views. Such values must be treated as cached copies, not as the authoritative state.

| Field | Description | Authoritative source | Status |
|---|---|---|---|
| `firmwareVersion` | Firmware version currently running on the device | Device Shadow `reported` state | Optional cache; TBD |
| `lastKnownConnectivity` | Last known device connectivity information | IoT connectivity/backend status flow | Optional cache; may become stale |
| `lastSeenAt` | Timestamp of the latest known device communication | IoT connectivity/backend status flow | Optional cache; TBD |

Do not use a cached connectivity value as proof that a device is currently online. See [IoT Core](../03-IoT-Core/IoT-Core.md) for Thing attributes and Device Shadow responsibilities.

## Information Not Stored in the Application Database

- User passwords, authentication secrets or locally duplicated Cognito user accounts.
- Device private keys, certificates or other device authentication secrets.
- Wi-Fi passwords or other network credentials, unless a separate secure design explicitly requires a protected credential store.
- Live desired/reported relay state as the authoritative source; this belongs in AWS IoT Device Shadow.
- Raw IoT MQTT messages or telemetry history unless a separate data-retention requirement is defined.

## Logical Relationship

```text
Cognito User
    |
    | cognitoSub
    v
User-Device Association
    |
    | deviceId
    v
Device Record
    |
    | thingName / deviceId reference
    v
AWS IoT Thing
    |
    v
Device Shadow (desired / reported state)
```

This illustrates the logical relationships only. It does not prescribe a relational or NoSQL database implementation.

## Design Rules

- Do not create a local user/password table as a substitute for Cognito.
- Use the Cognito `sub` as the external user reference for device claiming and ownership checks.
- Keep application database records focused on device details, application configuration and user-device associations.
- Use a stable unique `deviceId` to correlate the application record with the AWS IoT Thing.
- Keep live desired/reported state in Device Shadow; only cache it in the application database when there is a defined application need.
- Do not store private keys, certificates or Wi-Fi credentials in ordinary device records.
- Define indexes, access patterns, validation rules and retention policies before finalizing the physical schema.

## Topics and Status

| Topic | Description | Status |
|---|---|---|
| Device Data Requirements | Identify the device fields required by the platform | Draft |
| Database Selection | Evaluate the database technology | Pending |
| Database Schema | Define physical records, keys and indexes | Pending |
| Ownership Mapping | Define how device records reference Cognito identities | Draft |
| Device Configuration | Finalize application-managed configuration fields | TBD |
| Schedule Storage | Decide whether and where schedules are persisted | TBD |
| Data Retention | Define retention and deletion rules | TBD |

## Open Decisions

| ID | Item | Decision Required | Status |
|---|---|---|---|
| DB-01 | Device identifier | Finalize device ID generation and format | TBD |
| DB-02 | Database technology | Select the database service and data model | TBD |
| DB-03 | Ownership model | Confirm single-owner V1 model and future sharing requirements | TBD |
| DB-04 | Device configuration | Finalize application-managed configuration fields | TBD |
| DB-05 | Firmware version cache | Decide whether firmware version is mirrored for application queries | TBD |
| DB-06 | Connectivity cache | Decide whether last-seen/connectivity metadata is persisted | TBD |
| DB-07 | Schedule storage | Decide schedule data ownership and execution location | TBD |
| DB-08 | Indexes and access patterns | Define queries, keys and indexes for backend/mobile workflows | TBD |
| DB-09 | Retention and deletion | Define device removal, ownership release and data-retention behaviour | TBD |

## Related Sections

- [Foundation](../01-Foundation/Foundation.md)
- [Platform Requirements](../01-Foundation/Platform-Requirements.md)
- [Device Onboarding and Provisioning](../02-Firmware/Device-Onboarding-and-Provisioning.md)
- [IoT Core](../03-IoT-Core/IoT-Core.md)
- [Cloud](../05-Cloud/Cloud.md)
- [Mobile App](../06-Mobile-App/Mobile-App.md)
