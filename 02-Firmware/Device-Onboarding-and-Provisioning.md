# Device Onboarding and Provisioning

This page is the index for two distinct lifecycle stages. Factory provisioning and customer activation are separate operations.

## Lifecycle at a Glance

| Stage | Owner | Result |
|---|---|---|
| Factory provisioning | Manufacturer / production station | Custom firmware installed, station MAC recorded in factory inventory, tests passed and unit marked available |
| Customer activation | Authenticated customer / mobile app / backend | App connects to SoftAP, reads MAC from device, Wi-Fi is configured, AWS certificate/Thing are created and the device is associated with the Cognito user |

## V1 Onboarding Method

The current RE5V1C onboarding method is a temporary Wi-Fi SoftAP opened only after a physical-button long-press during normal runtime. The mobile app connects to that local network and obtains the Wi-Fi station MAC from the device-information endpoint. BLE may be considered as an alternative provisioning transport for future compatible hardware.

## Detailed Documents

- [Factory Provisioning](Factory-Provisioning): programming method, data written to the device, factory inventory and acceptance tests.
- [Device Activation and Claiming](Device-Activation-and-Claiming): app authentication, SoftAP discovery/connection, device identity retrieval, activation reservation, temporary AWS claim, permanent certificate issuance and Thing creation.
- [Device Ownership and Deprovisioning](Device-Ownership-and-Deprovisioning): release by the current owner, recommissioning by a new owner and recovery of previously owned devices.

## Identity Rule

The canonical platform device key is the Wi-Fi station MAC address (`macAddress`). Firmware reports it locally after SoftAP connection; the app submits it to the backend. MAC is an identifier, not a secret or proof of ownership. A unique X.509 certificate authenticates the device to AWS IoT Core after activation.
