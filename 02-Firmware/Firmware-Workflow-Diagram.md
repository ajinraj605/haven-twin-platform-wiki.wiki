# Firmware Workflow Diagram

## Purpose

This diagram shows the proposed high-level firmware workflow for the V1 Sonoff RE5V1C module. It is a workflow reference, not a final implementation specification. Items marked TBD in [Firmware Workflow](Firmware-Workflow) must be resolved before implementation details are fixed.

## Workflow

```mermaid
flowchart TD
    A([Power on or reset]) --> B[Initialize hardware and firmware]
    B --> C[Load saved device and network configuration]
    C --> D{Device provisioned?}
    D -- No --> E[Enter provisioning mode<br/>Method TBD]
    E --> F[Save network credentials and device configuration]
    F --> G[Connect to configured local network]
    D -- Yes --> G
    G --> H{Local network available?}
    H -- No --> I[Retry network connection]
    I --> G
    H -- Yes --> J[Initialize relay and common command handling]
    J --> K[Start local LAN control service]
    J --> L[Start cloud MQTT client]

    K --> M[Receive local LAN command]
    L --> N{Internet and AWS IoT Core available?}
    N -- Yes --> O[Connect to AWS IoT Core]
    N -- No --> P[Keep LAN control active and retry cloud connection]
    P --> N
    O --> Q[Receive cloud command and publish device state]
    Q --> R[Pass command to common command handler]
    M --> R
    S[Schedule trigger<br/>Execution location TBD] --> R

    R --> T{Requested operation}
    T -- ON or OFF --> U[Apply requested relay state]
    T -- Inching --> V[Activate relay and start configured timer]
    V --> W[Deactivate relay when timer expires]
    U --> X[Update reported relay state]
    W --> X
    X --> Y[Return state through available local path]
    X --> Z{Cloud connection available?}
    Z -- Yes --> AA[Publish state to AWS IoT Core / Shadow]
    Z -- No --> AB[Continue local operation; reconcile state after reconnect<br/>Policy TBD]
```

## LAN Control During an Internet Outage

The local LAN service and cloud MQTT client are separate connectivity paths. If internet access is lost while the local network remains operational, the local LAN service must remain available. The mobile application can then control the module from the same reachable LAN. The cloud client retries independently and resumes cloud communication when connectivity returns.

If the local network itself is unavailable, LAN control cannot be used. This diagram does not define whether schedules continue during an internet outage; schedule execution ownership is still TBD.

## Related Document

See [Firmware Workflow](Firmware-Workflow) for the step-by-step explanation and open design decisions.
