# Device Ownership and Deprovisioning

## 1. Purpose

This page defines how a device is safely released by one customer and recommissioned by another. The physical device, AWS IoT Thing and device certificate represent the same hardware throughout its life; the application ownership association can change.

V1 supports one active owner per device. Simultaneous multi-user sharing is outside V1.

## 2. Lifecycle Concepts

| Concept | Meaning |
|---|---|
| Device identity | Wi-Fi station `macAddress` and its MAC-derived AWS Thing name |
| AWS device identity | Existing AWS IoT Thing and its device-specific X.509 certificate |
| Application ownership | Current Cognito `sub` associated with the MAC in the application database |
| Deprovisioning | Removal of customer-specific configuration and current ownership association; it does not automatically delete the AWS Thing |
| Recommissioning | Configuring the released device for a new network and associating it with a new customer |

A normal ownership transfer does not need a new AWS IoT Thing or certificate. Those are recreated only when the existing AWS identity has been revoked, compromised or deliberately retired.

## 3. Normal Release by the Previous Owner

1. Previous owner signs in and selects **Remove Device**.
2. Backend verifies that the authenticated Cognito `sub` is the current owner.
3. Backend immediately blocks the previous account from issuing further commands and marks the ownership association `RELEASE_PENDING`.
4. If the device is online, backend requests a deprovisioning action over its authenticated cloud channel. Firmware clears customer-specific schedules and local-control pairing material, resets customer-specific Shadow configuration, publishes a `device.released` event over its existing MQTT connection, then clears saved Wi-Fi credentials.
5. After validating the event, the ownership-handler updates the device lifecycle to `REGISTERED` (AWS Thing exists, but there is no current owner) and marks the previous ownership record `RELEASED`.
6. Device can then be removed and installed at the new location.

If the device is offline during release, backend still revokes the previous user's application authorization immediately and records `cleanupRequired=true` with lifecycle `RELEASE_PENDING`. During the next physical recommissioning session, firmware must clear old customer settings before accepting the new network configuration. Backend does not commit a new owner until the device reconnects with its existing certificate and confirms recommissioning.

## 4. Recommissioning by the New Owner

1. New owner signs in and selects **Add Device**. No device identifier is manually entered.
2. New owner long-presses the physical setup button after normal startup. Firmware opens the temporary SoftAP.
3. App joins SoftAP and reads the station MAC from the device-information endpoint.
4. App submits the discovered MAC to the backend. Backend verifies that the existing AWS Thing is registered, no active owner remains, and the lifecycle is `REGISTERED` or an approved `RELEASE_PENDING` recovery state.
5. Backend creates a recommission session bound to the new Cognito `sub`, MAC, fresh device session nonce and expiry. No new AWS Fleet Provisioning claim or certificate is required for a normal transfer.
6. App transfers the new Wi-Fi configuration through the SoftAP recommissioning flow. Firmware clears old customer settings, schedules and local-control pairing material, saves the new network settings and reconnects. Production requires the device-authenticated channel described in [Device Activation and Claiming](Device-Activation-and-Claiming).
7. Device reconnects to AWS IoT using its existing permanent certificate and publishes `device.recommissioned` with the recommission session reference and configuration revision.
8. An AWS IoT Rule matching the `device.recommissioned` lifecycle topic routes the event to the ownership-handler Lambda. The handler verifies the Thing/certificate context and active recommission session, then commits the new Cognito `sub` association and marks the device `CLAIMED`. The `device.released` event follows the same integration path to complete a normal release.

A normal transfer retains the existing AWS IoT Thing and permanent device certificate. `CreateProvisioningClaim`, `CreateCertificateFromCsr` and `RegisterThing` are not repeated.

## 5. If the Previous Owner Cannot Release the Device

A physical reset alone must not silently override an active owner. MAC is public and can be spoofed, and the physical setup button is not cryptographic proof of ownership.

1. New customer starts a recovery request through the app or customer support.
2. Backend checks proof of purchase, installer/dealer records or another approved ownership evidence.
3. Current owner is notified where possible and the defined dispute/waiting process is applied.
4. Only an authorized recovery action releases the old association and enables recommissioning.

Evidence requirements, waiting period and support authorization roles are operational policy decisions that must be finalized before resale/recovery is enabled. Recovery must be audited and must not bypass an active-owner dispute.

## 6. Data and AWS Resource Handling

| Item | Normal ownership transfer |
|---|---|
| Wi-Fi station MAC | Retained; permanent hardware reference |
| AWS IoT Thing and name | Retained |
| Permanent device certificate/private key | Retained unless compromised or explicitly rotated |
| Device MQTT policy | Retained, still scoped to the same Thing |
| Previous Cognito ownership association | Marked `RELEASED`; never reused as the new owner's record |
| New Cognito ownership association | Created for the new owner after successful recommissioning |
| Wi-Fi credentials | Cleared/replaced during recommissioning |
| Schedules and customer-specific settings | Cleared; new owner starts with clean settings |
| Local-control pairing key | Cleared and established again for the new owner |
| Device Shadow | Customer-specific desired configuration is reset and actual relay state is reported; retain hardware identity attributes |

If the certificate may have been exposed, revoke it, remove its Thing principal association and perform controlled certificate re-provisioning. Do not revoke a healthy certificate merely because the owner changes.

## 7. Database State Transitions

| Event | Device lifecycle | Ownership record |
|---|---|---|
| First factory acceptance | `AVAILABLE` | None |
| First successful activation | `CLAIMED` | Create active owner record |
| Owner requests release | `RELEASE_PENDING` | Mark release pending |
| Device confirms cleanup/release | `REGISTERED` | Mark previous record `RELEASED` |
| New owner completes recommissioning | `CLAIMED` | Create new active owner record |
| Device compromised | `REVOKED` | Release/disable ownership through audited security action |
| Device permanently retired | `RETIRED` | Close ownership history |

Keep ownership history as append-only records with `claimedAt`, `releasedAt`, `releaseReason` and actor. Enforce at most one active owner and one active activation/recommission reservation per MAC.

## 8. Related Documents

- [Device Activation and Claiming](Device-Activation-and-Claiming)
- [Factory Provisioning](Factory-Provisioning)
- [Database Data Model](../04-Database/Database-Data-Model)
- [Security and Production Readiness](../07-Appendix/Security-and-Production-Readiness)
