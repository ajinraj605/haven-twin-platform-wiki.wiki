# Firmware-to-Cloud Communication Contract

The authoritative cloud device contract is now maintained under [AWS IoT Core](../03-IoT-Core/IoT-Core):

- [MQTT Topics and Payloads](../03-IoT-Core/IoT-MQTT-Contract)
- [Device Shadow](../03-IoT-Core/IoT-Device-Shadow)
- [Thing Registry and Identity](../03-IoT-Core/IoT-Thing-Registry-and-Identity)

Firmware implementation rules:

- Use MQTT over TLS with a unique device X.509 certificate.
- Use the AWS IoT Thing name as the MQTT client ID.
- Use non-retained MQTT commands with QoS 1 and unique `commandId` values; process duplicates idempotently.
- Route LAN, MQTT and schedule operations through the same serialized command handler.
- Publish actual relay output state after applying an operation.
- Continue LAN control and local scheduling when cloud connectivity is unavailable.
- Do not use a retained Shadow `desired.relayState` as a one-shot command queue.

See [Firmware Workflow](Firmware-Workflow) for runtime behaviour. This index intentionally avoids duplicating topic and JSON schemas.
