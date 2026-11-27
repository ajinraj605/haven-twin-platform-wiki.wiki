# Firmware Workflow

## 1. Startup

1. Initialize MCU peripherals, GPIO, watchdog and relay-control logic.
2. Read the device's Wi-Fi station MAC address and normalize it for application use.
3. Load saved Wi-Fi credentials, device configuration and the permanent AWS IoT certificate/key if activation has completed.
4. Apply relay startup behaviour validated by the electrical/hardware test plan.
5. If valid Wi-Fi credentials exist, connect to the configured network. If not, remain unprovisioned; do not automatically start setup mode.

## 2. Runtime Services

| Service | Behaviour |
|---|---|
| Relay controller | Executes validated relay operations |
| Local API | HTTP API reachable on the local network |
| Local discovery | mDNS service advertisement for normal LAN app discovery |
| Schedule engine | Executes the latest synchronized schedule configuration locally |
| AWS IoT client | MQTT over TLS with the device-specific X.509 certificate; reconnects independently |
| Setup mode | Temporary Wi-Fi SoftAP opened only after the physical-button long-press event |
| State reporter | Reports actual relay output and firmware metadata |

LAN services must not wait for AWS IoT Core. Cloud reconnection must not block or reset local relay operation.

## 3. Command Execution

Sources are local LAN, cloud MQTT and local schedule triggers. All use one serialized command queue/handler to avoid concurrent relay writes.

- `relay.set`: apply the requested ON/OFF state.
- `relay.inch`: activate the relay for the supplied duration, then deactivate it.
- Each remote command includes a unique `commandId`; the device must handle QoS 1 redelivery idempotently.
- A command acknowledgement reports accepted/completed/failed and resulting relay state.
- The latest operation successfully applied by the command handler determines the physical relay output. Firmware increments a local state revision after each actual change.

## 4. Local LAN Behaviour

V1 local control uses HTTP endpoints on the device, discovered through mDNS. The planned local-control design establishes a per-device key during activation. The app stores its copy in iOS Keychain/Android Keystore; the device stores its copy. Do not treat this key exchange as secure until the device-authenticated provisioning channel is implemented and reviewed. Local API requests use an HMAC challenge/nonce scheme. Possession of the MAC address alone does not authorize control.

The exact endpoint paths and API schema belong in the implementation interface specification. LAN commands must work with no internet access when the phone and module can reach one another on the same LAN.

## 5. Cloud Behaviour

The device connects to the AWS IoT data endpoint using mutual TLS and its unique certificate. The MQTT client runs independently from the local API. If cloud connection is unavailable, the device continues LAN and schedule operation, stores its latest state locally and reports it after reconnection.

See [IoT MQTT Contract](../03-IoT-Core/IoT-MQTT-Contract) and [Device Shadow](../03-IoT-Core/IoT-Device-Shadow) for the canonical protocol and state schema.

## 6. Scheduling and Time

Schedule definitions are stored by the application and synchronized to the device. The device executes the latest successfully received schedule locally, so schedules can continue during an internet outage while the device remains powered and its system clock remains valid.

The device synchronizes time using an approved network time source while connected. If the device restarts during an extended internet outage and has no battery-backed RTC, schedule execution must remain suspended until time validity is re-established. This limitation must be tested on the selected board.

## 7. User-Initiated Wi-Fi Setup

1. The user signs in, opens **Add Device** and initiates a pending activation session in the app.
2. Firmware enables button-event handling only after normal runtime initialization. It waits for the button to be released, then requires a new press edge before long-press timing begins. A button held during boot cannot trigger setup; the user must release it and press again after startup.
3. The user long-presses the physical button. Firmware handles the debounced event in task context and opens a temporary SoftAP for a bounded setup window.
4. The app connects to the SoftAP and requests device information from the local endpoint. Firmware returns the Wi-Fi station MAC, model, firmware version and a fresh session nonce.
5. The app submits the discovered MAC to the backend. Backend validates Cognito authentication and performs a read-only factory-eligibility lookup. On production hardware, the device completes its internal bootstrap-credential proof. The MAC-only RE5V1C pilot proceeds only under an explicitly approved risk policy.
6. Backend atomically reserves the MAC only after the applicable production-authentication or pilot-risk gate passes. It then issues a short-lived activation authorization and temporary AWS Fleet Provisioning claim. The app transfers the Wi-Fi credentials and AWS claim through the local provisioning session; production use requires device-authenticated channel protection.
7. Device validates the activation authorization and package, stores the Wi-Fi configuration, joins the customer network and completes AWS Fleet Provisioning. The package must use an authenticated encrypted channel before production release; the exact implementation remains a release gate.
8. Device stops setup mode and reconnects using its permanent AWS certificate.

The phone must maintain an internet path for backend authorization while it is connected to the local-only SoftAP. Use cellular or a safe pause/resume path when the mobile OS does not keep internet routing available. Android and iOS connection UX differs; see [App Onboarding Flow](../06-Mobile-App/App-Onboarding-Flow).

The exact SoftAP session cryptography and ESP8285 memory/performance feasibility are production validation gates. Do not send Wi-Fi credentials or temporary AWS claim private keys over unauthenticated plain HTTP. A boot-time button check, automatic setup on missing credentials, or setup on cloud loss is prohibited.

## 8. Error and Recovery Rules

- Invalid Wi-Fi credentials leave the device unconnected; they do not silently enable setup mode.
- Cloud connection failure does not interrupt LAN or relay operation.
- Duplicate MQTT commands must not cause repeated physical effects.
- A power interruption during inching must follow the hardware-validated relay safety behaviour; a timer must not be assumed to resume after reboot.
- On reconnect, publish current actual state before accepting stale retained state. Commands are not retained; durable settings are reconciled through Shadow/config versioning.
