# IoT Thing Registry and Device Identity

## 1. Canonical Device Identifier

The platform's canonical hardware identifier is the device's **Wi-Fi station MAC address**. Store it as `macAddress` in uppercase colon-separated notation, for example `A4:C1:38:12:34:56`.

The factory station reads this address from the SoC and records it in the application factory inventory. During customer onboarding, firmware returns the same station MAC through its local device-information endpoint after the app connects to the temporary SoftAP. Device identity is discovered through the local provisioning endpoint.

MAC is stable for inventory/lookup but is public and can be spoofed in software. It is not a password, secret or proof of ownership. Device-to-cloud authentication is performed with a unique X.509 certificate after activation.

## 2. Thing Naming Convention

AWS IoT Thing names are immutable after creation. Use a deterministic name from the station MAC so a retry or later lookup resolves to the same logical Thing:

```text
thingName = "mac-" + lowercase(macAddress without colons)
Example: mac-a4c138123456
```

Use `thingName` as the MQTT client ID and as the Thing identifier in Device Shadow operations. V1 uses the unnamed/default Shadow, so no separate Shadow name is configured. Do not put customer names, email addresses or other personally identifiable information in a Thing name.

## 3. Thing Attributes

Thing attributes contain static or slowly changing inventory metadata. AWS IoT `CreateThing` documents a maximum of three name/value pairs in the Thing attribute payload. V1 therefore uses only the three attributes below; additional factory traceability remains in the application database.

| Attribute | Example | Authority |
|---|---|---|
| `macAddress` | `A4:C1:38:12:34:56` | Factory inventory and device information endpoint |
| `hardwareModel` | `Sonoff RE5V1C` | Factory inventory |
| `hardwareRevision` | `rev-A` | Factory inventory |

Firmware version and connection state are dynamic. Report them through Device Shadow/MQTT status rather than treating Thing attributes as a live status store.

## 4. When the Thing Is Created

The Fleet Provisioning template is deployed once per AWS environment. It is not a per-device Thing. The physical device has no AWS IoT Thing merely because it was manufactured or recorded in factory inventory.

The per-device Thing is created during first customer activation:

1. User signs in and starts a pending activation session.
2. User opens SoftAP; app connects and reads the station MAC from the device.
3. Backend validates the Cognito JWT and performs a read-only factory-inventory eligibility lookup using the discovered MAC.
4. Production hardware proves its internal device identity; the MAC-only RE5V1C pilot proceeds only under an approved risk policy. The backend then atomically reserves the MAC.
5. Backend obtains a temporary Fleet Provisioning claim and returns it to the app for transfer through the SoftAP provisioning flow. Channel security requirements and the pilot limitation are defined in [Device Activation and Claiming](../02-Firmware/Device-Activation-and-Claiming).
6. Device joins customer Wi-Fi, obtains a permanent certificate from its CSR and calls `RegisterThing`.
7. AWS IoT evaluates the pre-provisioning hook and provisioning template.
8. On success, the template creates the Thing, associates the permanent certificate and attaches the device policy.

The successful `RegisterThing` operation is the creation point for the Thing. The backend then commits the MAC-to-Cognito-user association after it verifies the AWS Thing/certificate association.

## 5. Lifecycle States

| Application lifecycle status | Meaning |
|---|---|
| `AVAILABLE` | Factory accepted; not yet claimed |
| `ACTIVATING` | Authenticated activation reserved; temporary claim may have been issued |
| `REGISTERED` | AWS IoT Thing and permanent certificate successfully created; no current owner |
| `CLAIMED` | Cognito user association committed |
| `RELEASE_PENDING` | Previous owner released device; physical cleanup/recommissioning may be pending |
| `REVOKED` | Device/certificate disabled by backend administration |
| `RETIRED` | Device removed from active service |

Connectivity (`ONLINE`/`OFFLINE`) is a separate operational state, not a manufacturing/ownership lifecycle status.

## 6. AWS Thing Resource Rules

- Use one Thing per physical unit.
- Use deterministic MAC-derived Thing names to make retries idempotent.
- Keep Thing name and MQTT client ID equal.
- Do not rename a Thing; AWS IoT Thing names are immutable. A replacement physical unit has a different MAC and a new Thing.
- Normal owner transfer retains the existing Thing and healthy certificate; see [Device Ownership and Deprovisioning](../02-Firmware/Device-Ownership-and-Deprovisioning).
