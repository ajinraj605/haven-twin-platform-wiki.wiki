# Factory Provisioning

## 1. Purpose and Boundary

Factory provisioning prepares a physical RE5V1C module for customer activation. It is a manufacturing operation, not AWS IoT registration and not customer claiming.

**V1 baseline:** the factory flashes custom firmware, reads the Wi-Fi station MAC, records the unit in factory inventory and runs acceptance tests.

The factory does not create the per-device AWS IoT Thing and does not install a permanent AWS IoT certificate/private key in V1. Those are created during first customer activation. The device-information endpoint supplies the station MAC to the mobile app after SoftAP connection.

## 2. Hardware and Programming Method

| Item | V1 method |
|---|---|
| Module / SoC | Sonoff RE5V1C / ESP8285 |
| Programming interface | UART serial programming pads, subject to exact PCB revision verification |
| Firmware transfer | ESP8285 ROM serial download mode using a controlled production fixture and approved flashing utility |
| Identity read | Read the Wi-Fi station MAC from the SoC; do not invent or manually assign a MAC |
| Customer Wi-Fi onboarding | Temporary Wi-Fi SoftAP opened by a normal-runtime physical-button long-press |
| Permanent cloud identity | Created during customer activation through AWS IoT Fleet Provisioning |

Use a fixture with the correct 3.3 V UART logic level, controlled power, ESD precautions and no connected load during programming. Verify the RE5V1C padout against the exact PCB revision before building the jig. Never apply 5 V logic to ESP UART pins.

## 3. Data Written to the Device at Factory

| Item | Written? | Purpose |
|---|---|---|
| Custom firmware image | Yes | Platform runtime, relay control, SoftAP, local API and AWS IoT client |
| Wi-Fi station MAC | No manual write | Read from the SoC at factory and at runtime; factory stores a copy in inventory |
| Hardware model/revision and build metadata | Compiled into firmware or written as read-only configuration | Identifies target board and tested firmware build |
| AWS IoT endpoint, region and provisioning template name | Yes, as public configuration | Identifies service endpoint/template; not a credential |
| Amazon Root CA certificate | Yes, bundled in firmware/configuration | Public trust anchor used to validate AWS server certificate |
| Backend activation-signing public key | Yes, bundled in firmware/configuration | Verifies the backend-signed activation authorization; the KMS private signing key never leaves AWS KMS |
| Customer Wi-Fi SSID/password | No | Supplied by customer during activation |
| Cognito credentials/tokens | No | User identity exists in app/backend flow only |
| Temporary Fleet Provisioning claim certificate/private key | No | Generated per authenticated activation and transferred through the SoftAP provisioning flow; production requires device-authenticated channel protection |
| Permanent AWS IoT X.509 certificate/private key | No | Device generates its key pair during activation; AWS issues the certificate from the CSR |
| Unique bootstrap key/certificate | No in the current RE5V1C pilot | Required for production device authentication; provision internally on a secure-capable MCU or secure element in a future hardware design |
| AWS IoT Thing name/ARN | No | Thing is created during activation by `RegisterThing` |
| Customer ownership data | No | Written to the application database after successful claim |

No customer Wi-Fi credential or fleet-wide private credential is written during factory provisioning. The canonical MAC is read directly from the SoC.

## 4. Factory Inventory Record

The production station calls an authenticated manufacturing API to create/update one inventory record keyed by `macAddress`. For a production hardware revision with a bootstrap trust anchor, the inventory must also store the public key or certificate fingerprint associated with that unit.

| Field | Example | Notes |
|---|---|---|
| `macAddress` | `A4:C1:38:12:34:56` | Canonical Wi-Fi station MAC read from hardware |
| `thingName` | `mac-a4c138123456` | Derived; may be stored after activation or computed from MAC |
| `hardwareModel` | `Sonoff RE5V1C` | Required |
| `hardwareRevision` | `rev-A` | Record actual revision if marked/available |
| `serialNumber` | `SN...` | Optional only if manufacturer provides a distinct serial |
| `manufacturingBatch` | `2026-11-B01` | Production lot/batch |
| `firmwareVersion` | `1.0.0` | Exact release/build flashed |
| `firmwareBuildHash` | Release checksum | Identifies exact firmware image |
| `bootstrapPublicKey` / `bootstrapCertificateFingerprint` | Public key or certificate fingerprint | Required only when the production hardware includes an internal device-unique bootstrap credential |
| `factoryTestStatus` | `PASSED` | Unit released only after mandatory tests pass |
| `lifecycleStatus` | `AVAILABLE` | Eligible for customer activation |
| `manufacturedAt` | UTC timestamp | Factory acceptance time |

The inventory record is the backend's pre-activation reference. The customer app later submits the MAC that firmware reports locally; the backend matches it to this record and, on production hardware, verifies the associated device-authentication proof.

## 5. Factory Station Procedure

1. **Receive and inspect:** verify model, PCB revision, physical condition and traceability information.
2. **Power safely:** connect the module to the fixture with relay output isolated and no external load attached.
3. **Read hardware identity:** read the Wi-Fi station MAC directly from the SoC. Normalize it to uppercase colon-separated form and check that it is a valid unicast address and is not already present in inventory.
4. **Flash firmware:** enter ESP8285 serial bootloader mode, erase/program the approved image and verify the write result. Record firmware version and build hash.
5. **Write public configuration:** write or verify the AWS endpoint, region, provisioning template identifier and backend activation-signing public key if they are not compiled into the release image. These are public verification/configuration values; never write the backend KMS private key. Do not write customer network or user data.
6. **Boot and self-test:** verify normal boot, station MAC reporting, button event handling, status LEDs, Wi-Fi scan, SoftAP start/stop, nonvolatile configuration read/write and watchdog behaviour.
7. **Relay test:** run a controlled output test with an isolated test jig. Verify ON, OFF and inching timing against approved test limits. Never infer physical equipment position from relay state.
8. **Register manufacturing inventory:** submit MAC, model/revision, firmware build, batch and test status to the manufacturing API. The service sets `lifecycleStatus=AVAILABLE` only after mandatory tests pass.
9. **Release:** release the unit only if firmware, identity, test and inventory results agree.

## 6. What AWS Resources Exist After Factory Provisioning?

| Resource | Created at factory? | Creation point |
|---|---|---|
| Application factory-inventory row | Yes | Factory station submits passing unit record |
| AWS IoT Fleet Provisioning template | No; shared template is deployed once per environment | Cloud infrastructure deployment |
| AWS IoT Thing | No | First successful device `RegisterThing` during customer activation |
| Permanent device certificate | No | Issued during activation from a device-generated CSR |
| Device IoT policy attachment | No | Created/attached by the Fleet Provisioning template during activation |
| Device Shadow document | No | First accepted Shadow update after Thing registration |
| Cognito user association | No | Backend commits it after successful customer claim |

## 7. Factory Acceptance Criteria

A unit is `AVAILABLE` only when:

- Station MAC is read from hardware and unique in factory inventory.
- Approved custom firmware is flashed and its build recorded.
- SoftAP can be opened only by a new physical-button press after normal startup; a button held through boot must be released before the event handler is armed.
- Customer Wi-Fi credentials and AWS activation credentials are not present in the factory image or inventory record.
- Relay, button, LEDs, watchdog and persistent configuration pass test.
- Factory test result and audit timestamp are recorded.

## 8. Security and Manufacturing Controls

- Keep manufacturing API credentials in the station's protected credential store; scope them only to inventory create/update and test-result submission.
- Do not place AWS IAM access keys, Cognito secrets, permanent IoT keys or a fleet-wide claim certificate in firmware.
- For production hardware, provision a unique internal bootstrap key/certificate per unit; retain its public-key identity in inventory. Never expose this credential through the customer app or the device's public information endpoint.
- Do not embed a fleet-wide SoftAP password or reusable onboarding secret in firmware.
- The provisioning payload must be protected in transit by a reviewed authenticated-encryption design; the exact SoftAP access-control method remains a release validation item.
- Restrict serial programming access after test; ESP8285 flash contents can be read.
- Keep the programming image and release manifest under version control with a reproducible build identifier and checksum.

## 9. Hardware Security Release Gate

The ESP8285 does not provide flash encryption, so credentials and software-held keys in ordinary flash are not hardware-isolated. The part is also marked not recommended for new designs. This is a production release gate: use a secure-capable MCU or validate a supported secure-element redesign for production. The full threat assessment and acceptance criteria are in [Security and Production Readiness](../07-Appendix/Security-and-Production-Readiness).
