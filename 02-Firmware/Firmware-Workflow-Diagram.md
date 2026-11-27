# Firmware Workflow Diagram

## Purpose

V1 runtime flow for the RE5V1C custom firmware. Factory preparation is documented separately in [Factory Provisioning](Factory-Provisioning); user activation is described in [Device Activation and Claiming](Device-Activation-and-Claiming).

## Runtime Workflow

```mermaid
flowchart TD
    A([Power on or reset]) --> B[Initialize MCU GPIO relay driver and watchdog]
    B --> C[Read station MAC and load persistent configuration]
    C --> D[Apply validated relay-safe startup behaviour]
    D --> E{Valid Wi-Fi configuration?}
    E -- Yes --> F[Join configured Wi-Fi network]
    E -- No --> G[Remain unprovisioned and await runtime setup event]
    F --> H[Start LAN API and mDNS discovery]
    H --> I[Start MQTT client independently]
    I --> J{AWS IoT Core reachable?}
    J -- Yes --> K[Connect using device X.509 certificate]
    J -- No --> L[Retry cloud connection with backoff]
    L --> J
    K --> M[Publish actual state and synchronize Shadow]
    H --> N[Receive local LAN command]
    K --> O[Receive cloud MQTT command]
    P[Local schedule trigger] --> Q[Common serialized command handler]
    N --> Q
    O --> Q
    Q --> R{Operation}
    R -- Set relay --> S[Apply ON or OFF]
    R -- Inching --> T[Activate relay and start timer]
    T --> U[Deactivate relay when timer expires]
    S --> V[Read actual relay output state]
    U --> V
    V --> W[Update local reported state and revision]
    W --> X[Notify LAN clients]
    W --> Y{Cloud connected?}
    Y -- Yes --> Z[Publish status and update reported Shadow]
    Y -- No --> AA[Persist latest state for later report]
    AA --> AB[Report current state after reconnect]
    AB --> Z

    B --> BTN[Enable button event handling after runtime initialization]
    BTN --> ARM[Wait for button release before arming]
    ARM --> EDGE[Wait for a new press edge]
    EDGE --> AC[Debounce and measure long-press in task context]
    AC --> AD[Open temporary Wi-Fi SoftAP]
    AD --> AE[Wait for local app provisioning session]
    AE --> AF[Receive provisioning package; production channel security is a release gate]
    AF --> AG[Save settings and join customer Wi-Fi]
    AG --> H
```

## Provisioning Trigger Rule

- The boot sequence does not inspect button state to decide whether to provision.
- Button-event handling is armed only after runtime initialization and after the button has been released. A new press edge must occur before long-press timing begins. A button held during boot cannot trigger provisioning; the user must release it and press again.
- A debounced long-press event requests SoftAP mode.
- The GPIO interrupt handler must only signal a task/event. It must not start Wi-Fi, allocate large buffers or perform provisioning work inside the interrupt service routine.
- Missing credentials, Wi-Fi loss or cloud loss must not automatically open setup mode.
- The app discovers the active setup network, connects through the OS Wi-Fi connection flow and reads `macAddress` from the local device-information endpoint.

## Control and Synchronization

LAN commands, MQTT commands and schedule triggers enter the same serialized command handler. The relay state reported by firmware is the electrical output state, not confirmation of the physical state of connected equipment.

One-shot relay actions use MQTT command messages. Durable configuration uses Device Shadow. This separation prevents an old desired relay command from being replayed as stale state after an offline LAN operation.
