# Mobile App

## Overview

This section documents the mobile application used to authenticate users, onboard devices and operate the devices associated with an account.

## Main Modules

- Registration, login and password reset through Amazon Cognito.
- Device onboarding and device-list management.
- Relay ON/OFF operation.
- Inching operation and its user-configurable settings, once finalized.
- Schedule creation and management.
- Device settings and reported-state display.

## Device Control Paths

| Path | Use |
|---|---|
| Local LAN | Control the module without internet when the mobile device and module are on the same reachable local network. |
| Cloud | Remote control through backend/cloud services when internet and cloud connectivity are available. |

The local LAN path and cloud path are separate. The local transport, discovery mechanism, authorization and app path-selection behaviour are TBD. The application must not require an internet connection merely to use the LAN control path.

## Identity and Data

- User registration and authentication are managed by Amazon Cognito.
- The application database stores device-related records, not user credentials or a duplicate user-account store.
- Device ownership mapping uses the agreed Cognito identity reference defined by the database design.

## Topics

| Topic | Description | Status |
|---|---|---|
| Application Screens | Page inventory and page responsibilities | Pending |
| UI Mockups | Sample screen layouts | Pending |
| Application Workflow | Navigation, onboarding and device-control flows | Pending |
| Cloud API Integration | List of mobile-to-cloud APIs | Pending |
| API Documentation | Request, response and error contracts | Pending |
| Scheduling | Schedule and automation user flows | Pending |
| LAN Control UX | Local discovery, connection status and local command flow | TBD |

## Related Sections

- [Foundation](Foundation)
- [Firmware](Firmware)
- [Database](Database)
- [Cloud](Cloud)
