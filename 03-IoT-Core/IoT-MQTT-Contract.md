# AWS IoT MQTT Contract

## 1. Connection

- Protocol: MQTT over TLS with mutual X.509 authentication.
- Endpoint: AWS IoT data endpoint for the deployed account/region; endpoint is deployment configuration, not a secret.
- Client ID: exact AWS IoT Thing name (`mac-<12 lowercase hex digits>`).
- Certificate: unique per device, created during Fleet Provisioning and associated with its Thing.
- QoS: QoS 1 for commands, command results and status/events requiring delivery; consumers must tolerate duplicates.
- Retain: commands and one-shot events are non-retained.

## 2. Topic Convention

All application topics use the versioned prefix `haven/v1`.

| Topic | Direction | QoS | Retained | Purpose |
|---|---|---:|---|---|
| `haven/v1/devices/{thingName}/commands` | Cloud → Device | 1 | No | One-shot ON/OFF/inching operations |
| `haven/v1/devices/{thingName}/events` | Device → Cloud | 1 | No | Command results and device events |
| `haven/v1/devices/{thingName}/configuration` | Cloud → Device | 1 | No | Versioned schedule/configuration snapshot |
| `haven/v1/devices/{thingName}/status` | Device → Cloud | 1 | No | Periodic/boot status snapshot |

AWS IoT reserved Shadow topics are used for Shadow update/get/delete operations. Do not reimplement Shadow semantics on custom topics.

## 3. Command Payloads

### Relay Set

```json
{
  "commandId": "0e8c4c5e-58a6-4e90-a5a0-6a8b65e194e5",
  "type": "relay.set",
  "requestedState": "ON",
  "issuedAt": "2026-11-24T08:00:00Z"
}
```

### Inching

```json
{
  "commandId": "2c43db8e-126b-4f1e-b69f-01d7d65a9a93",
  "type": "relay.inch",
  "durationMs": 1000,
  "issuedAt": "2026-11-24T08:01:00Z"
}
```

`durationMs` must pass firmware-defined minimum/maximum validation. The device must reject unsupported values and report a failure result.

## 4. Device Event / Acknowledgement

```json
{
  "eventId": "f90b3dd4-7021-4c8d-8f3b-3d6d6b1e7e0e",
  "type": "command.completed",
  "commandId": "0e8c4c5e-58a6-4e90-a5a0-6a8b65e194e5",
  "result": "SUCCESS",
  "relayState": "ON",
  "stateRevision": 43,
  "reportedAt": "2026-11-24T08:00:01Z"
}
```

Use `command.accepted`, `command.completed` or `command.failed` with the original `commandId`. QoS 1 may redeliver messages; firmware deduplicates by `commandId` and returns the previous result rather than repeating a completed inching pulse.

### Device Released

```json
{
  "eventId": "f4a8ae5a-9d65-44c7-8bb6-3b3380b33b40",
  "type": "device.released",
  "releaseId": "8d1e7501-4d22-48e2-98b7-e3b571f9c8f5",
  "macAddress": "A4:C1:38:12:34:56",
  "reportedAt": "2026-11-25T08:00:00Z"
}
```

The event is published before firmware clears the saved Wi-Fi credentials. The event is accepted only when matched with a backend-created release record and the Thing/certificate context.

### Device Recommissioned

After a new owner recommissions a released device, firmware clears the previous owner's configuration, joins the new network, reconnects with its existing certificate and publishes `device.recommissioned`. AWS IoT Rules route release and recommission events to an ownership-handler Lambda, which validates the Thing/certificate and the active release/recommission session before updating ownership.

```json
{
  "eventId": "d28f9b8f-2c68-45b0-bf84-85a2e31e14d5",
  "type": "device.recommissioned",
  "activationId": "2ecf9c23-2e04-4fc0-b08c-f88b5c16995d",
  "macAddress": "A4:C1:38:12:34:56",
  "configurationRevision": 1,
  "reportedAt": "2026-11-25T08:00:00Z"
}
```

The MAC and event payload are not trusted by themselves. The handler validates the message against the AWS IoT Thing/certificate context and a backend-created recommission session.


## 5. Versioned Configuration Payload

The application database remains the source of truth for schedule definitions. When a user changes a schedule, the backend increments `scheduleVersion`, updates the Shadow desired configuration version and publishes the full schedule snapshot to the device configuration topic. The device validates and persists the snapshot, then reports the applied version in Shadow `reported`. After reconnect, the backend compares desired and reported versions and republishes the current snapshot if they differ.

```json
{
  "configurationVersion": 12,
  "timeZone": "Asia/Kolkata",
  "schedules": [
    {
      "scheduleId": "morning-on",
      "enabled": true,
      "daysOfWeek": [1, 2, 3, 4, 5],
      "localTime": "07:00",
      "operation": {"type": "relay.set", "state": "ON"}
    }
  ]
}
```

Use ISO weekday numbering (Monday=1 through Sunday=7). The device rejects malformed or older configuration versions and acknowledges successful application through an event.

## 6. Status Payload

```json
{
  "firmwareVersion": "1.0.0",
  "relayState": "OFF",
  "stateRevision": 44,
  "reportedAt": "2026-11-24T08:05:00Z"
}
```

## 7. Device Policy Scope

Each certificate's IoT policy must:

- Allow `iot:Connect` only for that Thing's client ID.
- Allow publish/receive/subscribe only for the device's own `haven/v1/devices/{thingName}/...` topics.
- Allow Shadow actions only on that device's Shadow ARN/topics.
- Deny fleet-wide topic access and cross-device Shadow access.

Use AWS IoT policy variables such as the Thing name where appropriate. The final policy must be tested against the actual MQTT client and reserved Shadow topic ARNs.

## 8. Cloud Reconnect

After reconnect, firmware publishes a full status snapshot and updates the reported Shadow. Do not replay retained commands. Durable configuration is reconciled using Shadow versions and the schedule configuration revision. Device-originated local state changes remain reflected in reported relay state.
