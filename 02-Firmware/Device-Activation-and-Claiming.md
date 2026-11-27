# Device Activation and Claiming

## 1. Purpose

This page defines how a customer discovers a factory-prepared device, configures its Wi-Fi connection and activates its AWS IoT identity. It is the authoritative source for the activation sequence and resource-creation timing.

## 2. Preconditions

- The customer is authenticated through Amazon Cognito.
- The app can request a local connection to the device's temporary SoftAP.
- The device has completed normal startup; the customer can long-press the setup button.
- The factory station MAC has been recorded in the application factory inventory with `factoryTestStatus=PASSED` and `lifecycleStatus=AVAILABLE`.
- For a production deployment, a device-unique internal bootstrap credential must be added and verified before the backend issues a Fleet Provisioning claim. The current MAC-only flow is a pilot baseline, not hardware authentication.
- The AWS IoT Fleet Provisioning template, provisioning role, backend IAM permissions and pre-provisioning hook are deployed.
- The phone has an internet path for backend activation calls, normally cellular data while connected to the device SoftAP. If the operating system cannot keep an internet path, the app must pause/resume safely while preserving the pending activation session and any reservation already created.

Device identity is discovered from firmware over the local SoftAP session; the customer performs no manual identifier-entry step.

## 3. Device Discovery over SoftAP

1. The customer signs in and selects **Add Device**.
2. The app creates a pending activation session for the authenticated Cognito user. At this point the backend does not yet reserve a particular device because its MAC has not been discovered.
3. The customer long-presses the physical setup button after normal startup.
4. Firmware opens a temporary Wi-Fi SoftAP. A proposed SSID format is `Haven-Setup-<last-six-hex-of-station-MAC>`. The suffix helps distinguish nearby setup networks; it is not a secret or authentication factor. The exact SSID format is an implementation setting.
5. The app requests a local Wi-Fi connection. Android can use `WifiNetworkSpecifier` with the known SSID prefix and the OS presents its peer-network approval UI. On iOS, the app can use `NEHotspotConfiguration` with the `Haven-Setup-` SSID prefix and `joinOnce=true`; iOS requires explicit user approval. If app-managed joining is unavailable or fails, the app guides the user to select the newly appearing setup network in Wi-Fi Settings and return to the app. Only one device should be in setup mode at a time when prefix matching is used. The OS may also request local-network permission.
6. Once connected, the app calls the device's local information endpoint (proposed: `GET /provisioning/device-info`). The response includes the canonical Wi-Fi **station MAC** as `macAddress`, hardware model, firmware version, current provisioning state and a fresh session nonce. The app does not infer the station MAC from the SoftAP BSSID. The nonce binds messages to this provisioning session; it is not proof of device authenticity. A production hardware trust proof uses a separate backend-issued device-authentication challenge verified against the factory public-key record.
7. The app sends the discovered `macAddress`, session nonce and pending activation session to the backend over HTTPS. The backend validates the Cognito token, matches the MAC to factory inventory and atomically reserves the device for that Cognito `sub`. Unknown, failed, already claimed, revoked or concurrently reserved units are rejected.

The app must handle the two network paths separately: local requests go over the SoftAP interface; backend requests use cellular/available internet. If the phone cannot maintain both, the app must save the local session state, reconnect to the internet as needed and resume the SoftAP exchange without silently activating another unit.

## 4. End-to-End Activation Sequence

```mermaid
sequenceDiagram
    autonumber
    actor Customer
    participant App as Mobile App
    participant Cognito as Amazon Cognito
    participant OS as Mobile OS
    participant API as Backend API
    participant JWT as Cognito JWT Verifier
    participant DB as Application DB
    participant KMS as AWS KMS
    participant Device as RE5V1C Firmware
    participant IoTAPI as AWS IoT Control Plane
    participant IoTData as AWS IoT MQTT Data Plane
    participant Hook as Pre-provisioning Lambda

    Customer->>App: Sign in and select Add Device
    App->>Cognito: Authenticate
    Cognito-->>App: Return user tokens
    App->>API: Create pending activation session with access token
    API->>JWT: Verify signature and claims using cached JWKS
    JWT-->>API: Return verified Cognito sub
    API->>DB: Store pending session for Cognito sub
    DB-->>API: Return activation ID
    API-->>App: Return activation ID

    Note over Device: After runtime initialization, arm only after button release and require a new press edge
    Customer->>Device: Long-press setup button
    Device->>Device: Open temporary Wi-Fi SoftAP
    Device-->>OS: Advertise temporary provisioning network
    App->>OS: Request local connection to provisioning network
    OS-->>Customer: Show network selection or approval when required
    Customer->>OS: Select or approve device network
    OS-->>App: Local connection established
    App->>Device: GET /provisioning/device-info
    Device-->>App: Return station MAC, model, firmware and session nonce
    App->>API: Submit activation ID, discovered MAC and session nonce with access token
    API->>JWT: Verify access token
    JWT-->>API: Return verified Cognito sub
    API->>DB: Read factory record and lifecycle by discovered MAC
    DB-->>API: Return eligible record and production public key if present
    alt Production hardware with internal bootstrap credential
        API-->>App: Return backend-generated device-authentication challenge
        App->>Device: Forward device-authentication challenge
        Device-->>App: Return signed device proof
        App->>API: Submit device proof
        API->>API: Verify proof and bind it to MAC and activation session
        API->>DB: Atomically reserve MAC after successful proof
    else RE5V1C MAC-only pilot with explicit risk acceptance
        Note over API: Continue only under recorded pilot risk acceptance
        API->>DB: Atomically reserve MAC under pilot policy
    end
    DB-->>API: Confirm eligible reservation
    API->>KMS: Sign short-lived activation authorization
    KMS-->>API: Return signature
    API->>IoTAPI: HTTPS CreateProvisioningClaim
    IoTAPI-->>API: Return temporary claim certificate and private key
    API-->>App: Return signed authorization and temporary claim
    App->>Device: Transfer Wi-Fi and temporary AWS claim package
    Note over App,Device: Pilot transport is not production-secure until device-authenticated encryption is implemented and tested
    Device->>Device: Verify backend authorization and process provisioning package
    Device->>Device: Save Wi-Fi settings and join customer network
    Device->>IoTData: Connect with temporary claim using mutual TLS
    Device->>IoTData: MQTT CreateCertificateFromCsr
    IoTData-->>Device: Return permanent certificate and ownership token
    Device->>IoTData: MQTT RegisterThing with template parameters
    IoTData->>Hook: Validate MAC and activation reservation
    Hook->>DB: Check factory eligibility and active reservation
    DB-->>Hook: Return allow or deny
    Hook-->>IoTData: Return provisioning decision
    IoTData->>IoTAPI: Apply provisioning template resource actions
    IoTAPI-->>IoTData: Create Thing and attach certificate and policy
    IoTData-->>Device: Return registration result
    Device->>Device: Store permanent identity and clear temporary claim
    Device->>IoTData: Reconnect using permanent certificate
    App->>API: Poll activation status
    API->>IoTAPI: Verify Thing and certificate association
    IoTAPI-->>API: Return registered Thing association
    API->>DB: Commit Cognito ownership association
    DB-->>API: Confirm device claimed
    API-->>App: Return activation complete

    Note over API: MAC-only activation is restricted to an approved pilot. Production requires a verified internal device-unique bootstrap credential before claim issuance.
```

## 5. Detailed Steps

1. **Authenticate and start a session:** The customer signs in through Cognito. The app sends its Cognito access token to the backend to create a pending activation session. The backend validates the JWT signature using the User Pool JWKS and checks issuer, expiry, `token_use=access` and the expected app client ID. It does not call Cognito for a token-validation round trip on every request. The backend records the verified Cognito `sub` in the pending session.
2. **Open SoftAP:** Firmware enables button-event handling only after normal runtime initialization. It waits for the button to be released, then requires a new press edge before long-press timing begins. A button held during boot cannot trigger setup; the customer must release it and press again after startup. Missing Wi-Fi credentials, Wi-Fi loss or cloud loss must not automatically open setup mode.
3. **Connect and discover identity:** The app joins the SoftAP and reads `macAddress`, hardware model, firmware version and a fresh session nonce from the device-information endpoint. The canonical address is the Wi-Fi station MAC. Device identity is discovered through the local device-information endpoint.
4. **Check factory eligibility:** The backend performs a read-only lookup using the discovered MAC. It verifies that the inventory record exists, passed factory tests and is eligible for activation. It does not yet create a durable activation reservation.
5. **Authenticate the physical device and reserve it:** On production hardware, the backend issues a fresh device-authentication challenge; the device signs it with its internal, factory-provisioned key. The backend verifies the proof against the public key stored in factory inventory and binds it to the MAC and activation session. Only after successful verification does it atomically reserve the MAC for the authenticated Cognito `sub`. The current RE5V1C pilot has no internal trust anchor, so reservation is permitted only under an explicitly approved MAC-only pilot policy. MAC matching alone is not device authentication.
6. **Issue the temporary AWS claim:** After the reservation gate passes, the backend calls AWS IoT `CreateProvisioningClaim` using a narrowly scoped role for the selected Fleet Provisioning template. AWS returns a temporary provisioning claim certificate and private key. The backend returns this material to the app only for immediate transfer to the device. The app keeps it in memory only and must not persist it or expose it to logs, analytics or crash reports; the backend must not persist it in the application database or logs.
7. **Protect the local transfer:** The backend creates a short-lived, signed activation authorization bound to the activation ID, discovered MAC, session nonce and expiry. The proposed production channel uses a device-unique bootstrap credential to authenticate the device, then derives a session key; candidate primitives are ECDH P-256, HKDF-SHA-256 and AES-GCM, with ECDSA P-256/SHA-256 for signatures. These algorithms are not yet validated on the ESP8285. The current MAC-only pilot cannot authenticate the SoftAP endpoint against an active man-in-the-middle, so its local transfer must not be described as production-secure. Do not send Wi-Fi credentials or temporary AWS claim material in a production deployment until the authenticated channel is implemented and tested.
8. **Join customer Wi-Fi:** The device verifies the backend authorization, session nonce and expiry, processes the provisioning package, saves the new network configuration and connects to the customer's Wi-Fi. The SoftAP is stopped after a successful transfer or bounded timeout.
9. **Create the permanent certificate:** The device generates its permanent private key locally and creates a CSR. It connects to the AWS IoT data endpoint using the temporary Fleet Provisioning claim over mutual TLS and sends the CSR using `CreateCertificateFromCsr` over the Fleet Provisioning MQTT API. The private key generated by the device remains on the device; AWS returns the certificate and `certificateOwnershipToken`.
10. **Register the Thing:** The device calls `RegisterThing` with the MAC-derived Thing name and required template parameters. AWS invokes the pre-provisioning Lambda, which checks that the MAC exists in factory inventory, passed factory tests and has a current activation reservation matching the activation ID. If accepted, the provisioning template creates the Thing, activates/associates the certificate and attaches the scoped IoT policy.
11. **Switch to permanent identity:** The device persists the permanent certificate and private key, clears temporary claim material, disconnects the temporary-claim session and reconnects using its permanent certificate. The MQTT client ID equals the Thing name.
12. **Finalize ownership:** The app polls activation status. The backend verifies the MAC-derived Thing and certificate association through AWS IoT registry APIs, then commits the `macAddress` ↔ Cognito `sub` ownership record. The device lifecycle becomes `CLAIMED` and appears in the customer's app.

## 6. Exact Resource Creation and Expiry Timing

| Resource / credential | Creation or expiry point |
|---|---|
| Fleet Provisioning template and IAM roles | Deployed once per AWS environment before customer installations |
| Factory inventory record | Created after factory acceptance tests pass |
| Pending activation session | Created after user authentication, before the MAC is known |
| Activation reservation | Created per device only after inventory eligibility is checked and the production device proof or approved MAC-only pilot gate passes |
| Temporary provisioning claim | Created by `CreateProvisioningClaim` after the activation reservation; AWS documents a five-minute validity window |
| Permanent X.509 certificate | Issued during activation after the device submits its CSR |
| Certificate ownership token | Returned with the permanent certificate; AWS documents a one-hour expiry. `RegisterThing` must complete within this window |
| AWS IoT Thing | Created when `RegisterThing` succeeds using the provisioning template |
| Thing-certificate association and IoT policy | Created/attached by the provisioning template during `RegisterThing` |
| Application ownership association | Committed by the backend after verifying the Thing/certificate association |
| Device Shadow document | Initialized by the first accepted Shadow update after Thing registration |

AWS's trusted-user flow also requires the device to obtain the permanent certificate promptly after connecting with the temporary claim; see the AWS Fleet Provisioning reference. The five-minute claim-certificate expiry, AWS's requirement to obtain a valid permanent certificate within five minutes of connecting with that claim, and the one-hour certificate ownership-token expiry are distinct timing constraints. The device workflow must subscribe to the MQTT accepted/rejected response topics before publishing each Fleet Provisioning request.

## 7. Fleet Provisioning Template and Validation

The environment-level template is configured to create:

- One Thing named `mac-<12 lowercase hexadecimal station-MAC digits>`.
- The three Thing attributes are `macAddress`, `hardwareModel` and `hardwareRevision`. Keep serial number and manufacturing batch in the application factory inventory, not in the Thing attribute payload.
- The permanent device certificate association.
- A least-privilege device policy scoped to the Thing's MQTT topics and Shadow resources.

The pre-provisioning Lambda validates the MAC against factory inventory and verifies the active `activationId`, authenticated owner reservation, inventory status and hardware model. For production hardware, the earlier backend device-authentication result must be bound to this activation session; the Lambda independently validates the reservation state. It rejects unknown, failed, revoked, retired, already claimed or unreserved units. The backend commits ownership only after confirming AWS registration succeeded.

## 8. Security Boundaries and Known Limitation

- `macAddress` is an identifier, not a secret or authenticator.
- The physical button is a local user-intent gate for opening SoftAP; it is not cryptographic proof of device identity.
- The current MAC-only pilot does not install a unique factory bootstrap credential. Before the permanent X.509 certificate is issued, the backend cannot cryptographically attest that a SoftAP endpoint reporting a given MAC is the genuine physical unit. A spoofed SoftAP/MAC and active local attacker are residual risks; an ephemeral key exchange alone does not prevent an active man-in-the-middle if the device key is not authenticated.
- A backend-signed activation authorization proves that the backend approved a particular activation session; it does not, by itself, attest the physical hardware.
- The ESP8285's flash-protection limitation is a production release gate; see [Security and Production Readiness](../07-Appendix/Security-and-Production-Readiness).

This MAC-only approach is a usability/engineering trade-off, not hardware-rooted device identity. It is suitable only for a controlled pilot after explicit security-risk acceptance. A production design must add a unique internal manufacturing credential protected by a secure-capable MCU or secure element; it is not a customer-facing onboarding input.

## 9. Failure and Recovery Rules

- If the user leaves setup mode before backend authorization, the app can resume only while the SoftAP session remains valid; otherwise the user must long-press again.
- If the backend cannot reach the phone while the phone is connected to SoftAP, the app must preserve its activation session and restore an internet path (normally cellular) before requesting the temporary claim.
- If the temporary claim expires before use, the backend revalidates the reservation and requests a new claim.
- If the certificate ownership token expires before `RegisterThing`, the device must restart the certificate issuance flow as specified by AWS; it must not reuse an expired token.
- If Wi-Fi configuration fails, the unit remains unclaimed and can re-enter SoftAP only through another physical long-press.
- If the activation reservation expires, the backend checks whether certificate or Thing resources were partially created before releasing the reservation.
- If certificate creation succeeds but registration fails, retries must be idempotent; unused certificates must be safely abandoned or revoked according to the recovery procedure.
- If `RegisterThing` succeeds but the app times out, the backend checks the existing MAC-derived Thing and certificate association before offering a retry; it must not create a second Thing.
- A factory reset does not itself transfer ownership. Use the authenticated release/recommission flow in [Device Ownership and Deprovisioning](Device-Ownership-and-Deprovisioning).

## 10. Related Documents

- [Factory Provisioning](Factory-Provisioning)
- [Device Ownership and Deprovisioning](Device-Ownership-and-Deprovisioning)
- [Cloud Device Provisioning](../05-Cloud/Cloud-Device-Provisioning)
- [Thing Registry and Identity](../03-IoT-Core/IoT-Thing-Registry-and-Identity)
- [Security and Production Readiness](../07-Appendix/Security-and-Production-Readiness)
