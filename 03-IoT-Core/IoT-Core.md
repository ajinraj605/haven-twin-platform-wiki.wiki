# IoT Core

## Overview

This section defines the cloud-connected device communication responsibilities of AWS IoT Core. It covers the cloud MQTT path and device-shadow interaction; it does not define the local LAN control path.

## Topics

| Topic | Description | Status |
|---|---|---|
| Device Identity | IoT Thing, certificate and policy requirements | Pending |
| MQTT Contract | Topic structure, payloads and acknowledgements | Pending |
| Device Shadow | Desired/reported state structure and synchronization | Pending |
| Device Metadata | IoT Core attributes required for device connectivity | Pending |
| Reconnection | Cloud reconnect and state reconciliation after offline periods | Pending |

## Responsibility Boundary

- AWS IoT Core provides cloud device connectivity and MQTT messaging.
- The device shadow represents the agreed cloud-side desired and reported state.
- The application database remains the application-level store for device records.
- Local LAN control must continue to work without AWS IoT Core when the mobile device and module are on the same reachable local network.

## Related Sections

- [Firmware](Firmware)
- [Database](Database)
- [Cloud](Cloud)
