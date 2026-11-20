
# Device Onboarding and Provisioning

## 1. Overview

This document defines how devices are provisioned, registered and associated with user accounts before becoming operational within the Smart Device Management Platform.

The V1 provisioning process uses BLE for device discovery and Wi-Fi configuration. Device registration and claiming are handled through the cloud backend.

The initial target hardware is the Sonoff RE5V1C running custom-developed firmware.

## 2. Provisioning Objectives

- Configure device Wi-Fi connectivity through BLE.
- Establish and maintain a unique device identity.
- Register devices with the platform.
- Associate devices with authenticated user accounts.
- Provision credentials required for secure cloud communication.
- Support reliable reconnection after device restarts.

## 3. Device Identity and Registration

Each device must have a unique identity that remains consistent throughout its lifecycle.

Device identity is used for registration, cloud authentication, claiming and device management.

### 3.1 Device Information

The following information is associated with each registered device:

| Field | Description |
|---|---|
| Device ID | Unique platform-level device identifier |
| Serial Number | Hardware or assigned device serial number |
| Hardware Model | Device hardware model (RE5V1C for V1) |
| Firmware Version | Currently installed firmware version |
| Provisioning Status | Current provisioning state |
| Owner Association | User account associated with the device |

The final device identification scheme and mandatory fields are TBD.

### 3.2 User and Device Data Management

User authentication and device information are managed separately.

- **Amazon Cognito:** Handles user registration, authentication, login and account identity.
- **Application Database:** Stores device information, device configuration and user-device associations.
- **Cloud Backend:** Validates authenticated users and manages device registration and claiming.

User authentication credentials are not maintained in the application database.

## 4. Provisioning Workflow

### 4.1 Initial Device Setup

When powered on, the device should:

1. Initialize the hardware and custom firmware.
2. Load the saved device identity and network configuration.
3. Attempt to connect using the saved Wi-Fi credentials, if available.
4. Start the normal runtime services when initialization is complete.

The device must not automatically enter BLE provisioning mode during boot, even if network credentials are missing or invalid.

Provisioning is initiated exclusively through a user-operated physical button long-press.

### 4.2 BLE-Based Provisioning

BLE (Bluetooth Low Energy) is the primary mechanism for device discovery and initial Wi-Fi provisioning.

Expected workflow:

1. The user initiates the Add Device process in the mobile application.
2. The user performs a long-press on the device's physical button to activate BLE provisioning mode.
3. The mobile application scans for nearby provisionable devices over BLE.
4. The user selects the intended device from the discovered devices.
5. The application establishes a BLE connection with the device.
6. Wi-Fi credentials are securely transferred to the device.
7. The device saves the configuration and connects to the configured Wi-Fi network.
8. The application receives confirmation of successful provisioning.

BLE provisioning is intended for initial setup and configuration, not regular device operation.

QR-code-based device discovery is not included in V1.

### 4.3 Device Claiming

Device claiming associates a registered device with an authenticated user account.

Expected workflow:

1. The user initiates device onboarding through the mobile application.
2. The device is discovered and connected through BLE.
3. The application obtains the required device identification information.
4. The application sends the device identification information to the cloud backend.
5. The backend validates the authenticated user and device registration.
6. The backend verifies that the device is eligible for claiming.
7. The device is associated with the user's account in the application database.
8. The device becomes available in the user's device list.

A device must not be claimed by multiple users unless an explicit device-sharing mechanism is implemented.

The exact device identification and claiming validation mechanism is TBD.

### 4.4 Factory Provisioning

Factory provisioning prepares devices before deployment.

It may include:

- Assigning a unique device identifier.
- Recording hardware information.
- Preparing device-specific authentication credentials.
- Injecting certificates or keys, where required.
- Installing the initial custom firmware.
- Preparing the device for platform registration.

The exact factory provisioning procedure is TBD.

## 5. Certificate and Key Management

Each device must have appropriate identity credentials for secure cloud communication.

The provisioning and manufacturing process must account for:

- Device-specific authentication credentials.
- Secure credential generation and injection.
- Secure storage of credentials on the device.
- Authentication with AWS IoT Core.
- Protection against unauthorized credential access.

Device certificates and private keys must not be shared between devices. 

The certificate generation, injection, storage and rotation mechanisms are TBD.

## 6. Provisioning States

The following states represent the proposed device provisioning lifecycle.

| State | Description |
|---|---|
| Unprovisioned | Device has not completed initial configuration |
| Provisioning | BLE-based provisioning is in progress |
| Network Connected | Device has successfully joined the configured network |
| Registered | Device identity is registered with the platform |
| Claimed | Device is associated with a user account |
| Operational | Device is configured and ready for normal operation |
| Provisioning Failed | Provisioning did not complete successfully |

These states describe provisioning progress and should not be confused with the device's online/offline connectivity status.

## 7. Security Considerations

- Wi-Fi credentials must be transferred securely over BLE.
- Device credentials must be stored securely.
- Device identity must be validated during cloud authentication.
- Device claiming must require an authenticated user.
- Backend APIs must validate device ownership and claiming eligibility.
- Unauthorized devices must not access platform resources.
- Private keys and certificates must not be exposed through application APIs or logs.

## 8. Open Decisions

| ID | Item | Status |
|---|---|---|
| PROV-01 | BLE service definition and communication protocol | TBD |
| PROV-02 | Long-press duration and provisioning timeout | TBD |
| PROV-03 | Device identification scheme | TBD |
| PROV-04 | Device claiming validation mechanism | TBD |
| PROV-05 | Factory provisioning procedure | TBD |
| PROV-06 | Certificate generation and injection | TBD |
| PROV-07 | Credential storage mechanism | TBD |
| PROV-08 | Factory reset and re-provisioning behaviour | TBD |
| PROV-09 | Behaviour when provisioning is interrupted | TBD |

## 9. Related Documents

- [Firmware](Firmware.md)
- [Firmware Workflow](Firmware-Workflow.md)
- [Firmware Workflow Diagram](Firmware-Workflow-Diagram.md)
- [Firmware-to-Cloud Communication Contract](Firmware-Cloud-Communication-Contract.md)
- [IoT Core](../03-IoT-Core/IoT-Core.md)
- [Database](../04-Database/Database.md)
- [Cloud](../05-Cloud/Cloud.md)
- [Mobile App](../06-Mobile-App/Mobile-App.md)
