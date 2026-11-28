# Cloud Security and Authentication

## Purpose

This document defines the V1 security model for user access, device identity, cloud authorization, encryption and role-based access. It describes the security controls used by the cloud platform; the detailed activation sequence and AWS resource-creation steps remain in [Device Activation and Claiming](Device-Activation-and-Claiming) and [Cloud Device Provisioning](Cloud-Device-Provisioning).

## 1. Security Boundaries and Identities

The platform uses separate identities for people, physical products, device-to-cloud connections and AWS workloads.

| Actor / resource | Identity | Authentication | Authorization source |
|---|---|---|---|
| Mobile-app user | Cognito user `sub` | Amazon Cognito User Pool tokens | Backend checks role and active device ownership in the application database |
| Physical product | Permanent `serialNumber` | Local device certificate and device-attestation proof during activation | Factory inventory and backend activation state |
| Device-to-cloud connection | AWS IoT Thing and unique device certificate | X.509 mutual TLS | AWS IoT policy attached to the device certificate |
| Backend workload | Lambda/service execution role | Temporary AWS role credentials | IAM policies scoped to required AWS resources and actions |
| Manufacturing/support operator | Controlled workforce identity | Organization-approved authentication | Restricted manufacturing or support permissions with audit records |

The serial number is the permanent product identifier. The Wi-Fi station `macAddress` is a secondary hardware/network attribute. The SoftAP SSID `HT_<MODEL>_<SERIAL>` is a discovery name. **The serial number, MAC address and SSID are not secrets, passwords or proof of ownership.**

## 2. User Login and Token Handling

### 2.1 Amazon Cognito

- Amazon Cognito User Pools manage customer registration, sign-in, account recovery, MFA options and token issuance.
- The native mobile app uses the OAuth 2.0 Authorization Code flow with PKCE as a public client. Do not embed a client secret in the mobile application.
- The app sends the Cognito **access token** to backend APIs in the `Authorization: Bearer <access-token>` header.
- The ID token is used for authenticated identity/profile information in the client. It is not the API bearer token in this design.
- The refresh token is used only to obtain new tokens through the Cognito-supported refresh flow. Keep tokens in platform-protected storage and never store user passwords or token values in the application database.
- Configure access-token lifetime, refresh-token lifetime and refresh-token rotation according to the security policy. Revoke sessions/tokens when account compromise or an account security event requires it.

### 2.2 API token validation

- Protect customer API routes with an Amazon API Gateway HTTP API JWT authorizer configured with the Cognito issuer, the intended app-client audience/client ID and required OAuth scopes.
- API Gateway validates the JWT signature using the issuer's JWKS and checks issuer, audience (or `client_id` when `aud` is absent), expiry and time-based claims. Routes should require the appropriate access scopes.
- The backend must additionally require `token_use=access`, derive the authenticated user identifier from the verified Cognito `sub`, and enforce route-specific permissions. Do not assume a generic API Gateway JWT authorizer alone validates Cognito's `token_use` claim.
- Never accept `cognitoSub`, owner ID, role or permission from a request body as the source of identity. Derive identity from the validated token and authorization data from trusted server-side records.
- Return `401 Unauthorized` for missing, invalid or expired authentication. Return `403 Forbidden` when an authenticated user lacks permission.

## 3. Application Authorization and Role-Based Access

Authentication establishes who the user is. The backend separately decides what that user may do.

### 3.1 V1 application roles

| Role | V1 status | Allowed access |
|---|---|---|
| `OWNER` | Included | View and control devices actively associated with the user; update permitted settings and schedules; request device release or transfer |
| `SUPPORT_ADMIN` | Restricted internal role | Approved diagnostics and lifecycle support actions only; access must be scoped, authorized and audited |
| `INSTALLER` | Future scope | Time-limited commissioning access after a scoped installer-grant workflow is implemented |
| `MEMBER` / `VIEWER` | Future scope | Shared-device access; not enabled in V1 |

V1 allows one active customer owner per device. The application database stores the active `serialNumber`-to-Cognito-`sub` association. Every device-scoped API operation checks this association on the backend.

### 3.2 Support and administrative access

- Support roles must come from a trusted identity/role source, such as a restricted Cognito group or a dedicated workforce identity provider. A role supplied by the mobile client is never trusted.
- Support users do not automatically receive access to every customer's devices. Require an explicit support workflow, reason for access, minimum scope and audit record.
- Sensitive actions such as ownership recovery, certificate revocation and device retirement require a controlled administrative workflow.

### 3.3 AWS workload permissions

- Backend functions use execution roles, not embedded AWS access keys.
- Each role receives only the API actions and resource ARNs required for its function. Separate activation, event-processing, application API and operational roles where their permissions differ.
- The mobile application receives no AWS IAM credentials and cannot create Things, certificates, policies or provisioning templates directly.

## 4. Device Identity and Authentication

### 4.1 Product identity

- `serialNumber` is assigned during factory personalization and remains permanent for the physical product.
- `macAddress` identifies the Wi-Fi station interface and is stored as a secondary attribute.
- The SoftAP SSID is `HT_<MODEL>_<SERIAL>`. The app discovers the device through SoftAP, then reads the authoritative serial and device attributes from the authenticated local HTTPS endpoint.
- The customer does not type or scan the serial. The enclosure label is for service traceability only.
- The SSID and serial can be observed by nearby users. They must not be used as passwords or as the sole authorization check.

See [Thing Registry and Device Identity](IoT-Thing-Registry-and-Identity) for the canonical identity fields and naming convention.

### 4.2 Local provisioning authentication

The current design separates local HTTPS server authentication from device challenge attestation:

1. Each factory-personalized device has a local HTTPS server certificate/key for the provisioning endpoint.
2. Each device has a separate device-attestation key pair. The attestation private key signs a backend-issued, one-time challenge bound to the serial and activation session.
3. The app validates the local HTTPS certificate against the manufacturer trust root and verifies the certificate's serial binding before trusting device information.
4. The backend verifies the challenge signature using the public key recorded in factory inventory. It checks the serial, MAC, certificate fingerprint, attestation-key fingerprint, activation session and expiry before approving activation.
5. Wi-Fi credentials and temporary AWS provisioning material are transferred only over the validated local HTTPS session and only after the backend-authorized activation grant is accepted by the device.

The TLS key and attestation key must be separate and must not be reused for AWS IoT authentication. The exact certificate encoding, signature format, endpoint validation and crypto-library compatibility require tests on the target firmware.

### 4.3 AWS IoT device authentication

- Each activated physical device receives its own operational AWS IoT X.509 certificate.
- The device connects to AWS IoT Core using MQTT over TLS with mutual certificate authentication.
- The device generates its operational private key and CSR locally. The private key is not sent to the mobile app or backend.
- The temporary Fleet Provisioning claim is a short-lived bootstrap credential. It is not the permanent device identity and must not be embedded as a reusable credential in factory firmware.
- Certificate status, attachment, rotation, revocation and retirement are managed as part of the device lifecycle.

## 5. AWS IoT Policies and Provisioning Permissions

Use separate permission sets for bootstrap provisioning and normal operation.

### 5.1 Temporary Fleet Provisioning claim

- Backend obtains a temporary provisioning claim only after user authentication, local device verification, factory eligibility and atomic serial reservation.
- The claim certificate expires after five minutes. Use it only to complete the required certificate-from-CSR and `RegisterThing` operations.
- The temporary claim policy allows only the required Fleet Provisioning MQTT request/response topics for the selected template. It must not grant normal device telemetry, command or Shadow access.
- Never ship a permanent fleet-wide claim private key or certificate in firmware.
- The AWS provisioning role is separate from the backend's general application role and is restricted to the required template and provisioning actions.

### 5.2 Permanent operational device policy

- Attach the unique operational certificate to its matching AWS IoT Thing and attach the operational IoT policy to that certificate.
- Use the Thing name as the MQTT client ID. The Thing name is derived from the immutable model and serial identity.
- Use AWS IoT Thing policy variables, including `iot:Connection.Thing.ThingName`, and require the certificate to be attached to the Thing (`iot:Connection.Thing.IsAttached`).
- Restrict `iot:Publish`, `iot:Subscribe` and `iot:Receive` to the device's own event, status, command, configuration and required Shadow topics.
- Do not grant wildcard access to all devices' topics, broad `$aws/things/*` Shadow access, or unnecessary Shadow delete permissions.
- A device certificate must not be shared between physical units. Certificate replacement and revocation must be supported operationally.

### 5.3 Mobile app access to IoT Core

V1 cloud operations pass through backend APIs. The backend authorizes the Cognito user and then performs permitted operations through its AWS roles and IoT integrations. The mobile app does not receive the device certificate, AWS IAM keys or unrestricted AWS IoT data-plane permissions. Direct mobile MQTT is outside V1 and would require a separate Cognito identity and narrowly scoped IoT authorization design.

## 6. Data Encryption and Secret Handling

### 6.1 Encryption in transit

| Communication path | Required protection |
|---|---|
| Mobile app to backend APIs | HTTPS using TLS; validate the API server certificate |
| Device SoftAP to mobile app | HTTPS using the per-device local server certificate; validate the certificate and serial binding |
| Mobile app to device over home LAN | HTTPS using the device's authenticated local endpoint; validate the expected device identity |
| Device to AWS IoT Core | MQTT over TLS with mutual X.509 authentication |
| Backend to AWS services | AWS service APIs over TLS using workload IAM roles |

Never send Wi-Fi passwords, activation grants, private keys or AWS claim material over plain HTTP or an untrusted transport.

### 6.2 Encryption at rest

- Enable the encryption-at-rest capability of the selected application database and storage services. Use AWS-managed keys by default or customer-managed AWS KMS keys where key-control, audit or compliance requirements justify them.
- AWS IoT Core data at rest is encrypted by default with AWS-owned keys; customer-managed KMS keys are available for supported use cases.
- Protect object storage, logs, backups and snapshots with the encryption controls supported by each selected service. Restrict key use through KMS key policies and IAM.
- Store backend secrets in AWS Secrets Manager or an approved secure parameter store. Do not place secrets in source code, mobile binaries, plaintext configuration files or logs.
- Use AWS KMS to protect the backend activation-grant signing key. The signing private key must not be embedded in the app or firmware.

The database engine and final key-management configuration are deployment decisions; enable and verify the corresponding encryption settings when those services are selected.

### 6.3 Device-side storage limitation

The RE5V1C/ESP8285 does not provide flash encryption. Software-stored local TLS keys, attestation keys, operational AWS private keys and saved Wi-Fi credentials may be extractable from device flash by an attacker with physical access. Do not describe these values as hardware-protected or encrypted at rest on this target. This is an explicit pilot risk and a production hardware decision; see [Security and Production Readiness](Security-and-Production-Readiness).

### 6.4 Logging and data minimization

Never log passwords, access/refresh tokens, private keys, temporary claim private keys, activation grants or Wi-Fi credentials. Redact sensitive values from application logs, CloudWatch, analytics, crash reports and support exports. Use `serialNumber`, activation ID, authenticated actor, operation, timestamp and result for traceable audit events.

## 7. Audit, Monitoring and Incident Response

- Record authentication failures, authorization denials, activation attempts, claim creation, provisioning-hook decisions, certificate lifecycle operations, ownership changes and support actions.
- Use Amazon CloudWatch for application/service logs, metrics and alarms. Use AWS CloudTrail to audit AWS control-plane activity, including changes to IAM, KMS, IoT policies, certificates, Thing resources and provisioning templates.
- Alert on repeated failed login or activation attempts, unexpected claim creation, repeated pre-provisioning rejection, duplicate serial attempts, abnormal device connections and certificate misuse.
- Maintain procedures to disable a compromised user, revoke sessions, deactivate/revoke a device certificate, remove or replace policy attachments, release or suspend device ownership and investigate affected audit records.
- Keep audit records free of secrets. Restrict access to logs and define retention according to operational and legal requirements.

## 8. V1 Security Responsibilities

| Component | Security responsibility |
|---|---|
| Mobile app | Cognito sign-in with PKCE, secure token storage, TLS validation and no embedded AWS credentials |
| Amazon Cognito | Customer identity lifecycle, token issuance, MFA configuration and session controls |
| API Gateway | JWT validation, scope enforcement and HTTPS API entry |
| Backend services | Ownership checks, role checks, activation authorization, audit events and least-privilege service roles |
| Application database | Serial-to-owner association, factory status, authorization data and protected configuration |
| AWS IoT Core | X.509 device authentication, per-device IoT policy enforcement, MQTT and Shadow access control |
| AWS KMS / Secrets Manager | Backend signing-key and application-secret protection |
| Firmware | Local HTTPS, challenge response, secure credential handling to the extent supported by hardware, and device certificate lifecycle |
| Operations | Monitoring, certificate revocation, key rotation, incident response and periodic permission review |

## 9. Security Verification Checklist

- [ ] Cognito Authorization Code + PKCE sign-in works with a public mobile app client; no client secret is present in the app.
- [ ] API routes reject invalid, expired, wrong-issuer, wrong-client and insufficient-scope tokens.
- [ ] Backend requires `token_use=access` and obtains the user identity from the verified `sub` claim.
- [ ] A user cannot view or control a device unless the database contains an active ownership association.
- [ ] Client-supplied owner IDs and role values cannot grant access.
- [ ] Support permissions are scoped and audited; future roles are not enabled by default.
- [ ] Local TLS certificate and separate attestation proof are validated on the actual ESP8285 firmware.
- [ ] A wrong serial, MAC, certificate fingerprint, attestation key, expired challenge or replayed challenge is rejected.
- [ ] Temporary claim credentials cannot access normal device topics and expire as expected.
- [ ] Operational IoT policy prevents one device from connecting as or publishing to another device.
- [ ] Device certificate revocation, replacement and ownership transfer procedures are tested.
- [ ] TLS is used on all network paths carrying credentials or control data.
- [ ] Encryption-at-rest settings are enabled and verified for each selected cloud storage/database service.
- [ ] Logs, analytics and support exports contain no passwords, tokens, private keys or provisioning secrets.
- [ ] ESP8285 physical key-extraction risk is formally accepted for pilot or addressed through a secure-capable hardware change before production.

## Related Documents

- [Cloud](Cloud)
- [Cloud Architecture Diagram](Cloud-Architecture-Diagram)
- [Cloud End-to-End Flow](Cloud-End-to-End-Flow)
- [Cloud Device Provisioning](Cloud-Device-Provisioning)
- [Device Activation and Claiming](Device-Activation-and-Claiming)
- [Thing Registry and Device Identity](IoT-Thing-Registry-and-Identity)
- [Database Data Model](Database-Data-Model)
- [Security and Production Readiness](Security-and-Production-Readiness)

## References

- [Amazon Cognito: Authorization code grant with PKCE](https://docs.aws.amazon.com/cognito/latest/developerguide/using-pkce-in-authorization-code.html)
- [Amazon Cognito: Understanding access tokens](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-access-token.html)
- [API Gateway: JWT authorizers for HTTP APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html)
- [AWS IoT Core: Security best practices](https://docs.aws.amazon.com/iot/latest/developerguide/security-best-practices.html)
- [AWS IoT Core: Thing policy variables](https://docs.aws.amazon.com/iot/latest/developerguide/thing-policy-variables.html)
- [AWS IoT Core: X.509 client certificates](https://docs.aws.amazon.com/iot/latest/developerguide/x509-client-certs.html)
- [AWS IoT Core: Data encryption](https://docs.aws.amazon.com/iot/latest/developerguide/data-encryption.html)
- [AWS IAM: Security best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [AWS Secrets Manager: Authentication and access control](https://docs.aws.amazon.com/secretsmanager/latest/userguide/auth-and-access.html)
