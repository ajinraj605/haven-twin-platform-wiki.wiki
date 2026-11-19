
# Firmware Workflow Diagram

## Purpose

This diagram shows the proposed high-level firmware workflow for the V1 Sonoff RE5V1C module. It is a workflow reference, not a final implementation specification. Items marked TBD in [Firmware Workflow](Firmware-Workflow.md) must be resolved before implementation details are fixed.

## Workflow

```mermaid
flowchart TD
    A([Power on or reset]) --> B[Initialize hardware and firmware]
    B --> C[Load saved device and network configuration]
    C --> D[Initialize relay and common command handling]

    D --> E{Device provisioned?}
    E -- No --> F[Wait for user-initiated provisioning]
    E -- Yes --> G[Connect to configured local network]
    F --> G

    G --> H{Local network available?}
    H -- No --> I[Retry network connection]
    I --> G

    H -- Yes --> J[Start local LAN control service]
    J --> K[Start cloud MQTT client]

    K --> L{Internet and AWS IoT Core available?}
    L -- Yes --> M[Connect to AWS IoT Core]
    L -- No --> N[Retry cloud connection independently]
    N --> L

    M --> O[Synchronize device state with cloud]

    J --> P[Receive local LAN command]
    M --> Q[Receive cloud command and synchronize state]

    P --> R[Pass command to common command handler]
    Q --> R
    S[Schedule trigger<br/>Execution location TBD] --> R

    R --> T{Requested operation}
    T -- ON or OFF --> U[Apply requested relay state]
    T -- Inching --> V[Activate relay and start configured timer]
    V --> W[Deactivate relay when timer expires]

    U --> X[Update reported relay state]
    W --> X

    X --> Y[Make updated state available to LAN clients]
    X --> Z{Cloud connection available?}

    Z -- Yes --> AA[Publish updated state to AWS IoT Core / Shadow]
    Z -- No --> AB[Retain latest state for synchronization]
    AB --> AC[Synchronize state after cloud reconnection]
    AC --> AA

    AA --> AD[Maintain synchronized state for remote access]

    E -. User long-press interrupt .-> AE[Activate BLE provisioning mode]
    AE --> AF[Discover and connect through BLE]
    AF --> AG[Receive Wi-Fi credentials]
    AG --> AH[Save and validate configuration]
    AH --> AI[Reconnect using updated configuration]
    AI --> J
```

## BLE Provisioning Interrupt

BLE provisioning is triggered through a physical button long-press.

The provisioning mechanism operates as an interrupt-driven event and is independent of the normal boot sequence.

Expected behaviour:

1. The device boots and initializes the firmware normally.
2. The firmware loads the saved device and network configuration.
3. Normal device operation begins.
4. A long-press of the physical button triggers the provisioning interrupt.
5. The firmware activates BLE provisioning mode.
6. The mobile application discovers and connects to the device through BLE.
7. Wi-Fi credentials are transferred to the device.
8. The device saves the new configuration and reconnects to the configured network.

The firmware must not check whether the button is being pressed during boot to determine whether provisioning mode should be activated.

Network disconnection or cloud unavailability must not automatically activate provisioning mode.

## LAN Control and Cloud Synchronization

The platform supports both local LAN control and cloud-based remote control.

### LAN Control

When the mobile application and device are connected to the same local network:

- LAN communication is the preferred control path.
- Commands are delivered directly to the device over the local network.
- Device operations do not depend on internet connectivity.
- Local device status is updated after successful operations.

### Cloud Communication

AWS IoT Core provides cloud connectivity for remote device management.

- The device maintains an MQTT connection whenever internet connectivity is available.
- Device state is synchronized with AWS IoT Core.
- Cloud synchronization enables remote status monitoring and control.
- Cloud connectivity operates independently of the local LAN service.

### Internet Outage

When internet connectivity is unavailable but the local network remains operational:

- LAN control continues to function.
- Relay operations remain available locally.
- Cloud communication retries independently.
- Device state is synchronized with AWS IoT Core when connectivity is restored.

### State Synchronization

The device's actual reported state must be synchronized with the cloud.

This ensures that remote clients receive updated device information even when the operation was initiated locally.

The exact synchronization, conflict-resolution and reconnection policies are TBD.

## Scheduling

The firmware must support scheduled device operations.

The execution location and offline scheduling behaviour are yet to be finalized.

## Related Document

See [Firmware Workflow](Firmware-Workflow.md) for the step-by-step explanation and open design decisions.
