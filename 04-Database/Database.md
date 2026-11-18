# Database

## Overview

The application database is intended to store **device-related records and metadata only**. User identity and authentication are managed by Amazon Cognito, not by a local users table or locally stored credentials.

## Data Ownership Boundary

| Data | System of record | Notes |
|---|---|---|
| User identity and authentication | Amazon Cognito | Registration, authentication and token issuance are handled by Cognito. Do not duplicate user credentials or user-account records in the application database. |
| Device records | Application database | Stores the application-level device details required by backend and mobile workflows. Exact fields are defined in the data-requirements/schema tasks. |
| Device ownership reference | Application database, referencing Cognito | If ownership mapping is required, a device record may store the Cognito `sub` as an external identifier. This is not a separate local user record; exact field design is pending. |
| IoT connectivity identity and state | AWS IoT Core | Thing/certificate/policy and shadow functions belong to IoT Core, not to a local user store. |

## Design Rules

- Do not create a local user/password table as a substitute for Cognito.
- Keep application database records focused on devices and device-related attributes.
- Define the exact device fields, ownership reference, indexes and retention rules in the database schema document.
- Avoid storing the same information in multiple systems without defining which system is authoritative.
- Schedule persistence and device-configuration storage locations are still design decisions; do not assume they belong in the database until confirmed.

## Topics

| Topic | Description | Status |
|---|---|---|
| Device Data Requirements | Identify the device fields required by the platform | Pending |
| Database Selection | Evaluate the database technology | Pending |
| Database Schema | Define device records, keys and indexes | Pending |
| Ownership Mapping | Define how device records reference Cognito identities | TBD |

## Related Sections

- [Foundation](Foundation)
- [IoT Core](IoT-Core)
- [Cloud](Cloud)
- [Mobile App](Mobile-App)
