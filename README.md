# FRED — Fault Response and Emergency Detection System

An interrupt-driven embedded monitoring and fault-response system built using **Arduino Uno R3 and C++**.

FRED monitors motion, physical tampering and heartbeat activity through multiple hardware inputs. It combines Pin Change Interrupts, Timer1 periodic interrupts and priority-based decision logic to detect abnormal conditions and provide visual, audible and LCD feedback.


## Project Demonstration

FRED is an Arduino-based embedded monitoring system that detects motion, physical tampering and heartbeat failures. It uses hardware interrupts and priority-based decision logic to respond to abnormal conditions.

### Complete Hardware Setup

![FRED complete hardware configuration](screenshots/01_complete_fred_system.png)

### System Behaviour

| Operating condition | System response |
|---|---|
| Normal operation | Green LED and healthy LCD status |
| Motion detected | Red LED, buzzer and motion alert |
| Tampering detected | Yellow LED, buzzer and warning status |
| Heartbeat lost | Yellow LED and heartbeat fault status |

### Simulation Evidence

**Normal operation**

![Normal operation](screenshots/02_normal_operation.png)

**Motion detection**

![Motion detection](screenshots/03_pir_motion.png)

**Heartbeat failure**

![Heartbeat failure](screenshots/04_heartbeat_lost.png)

**Priority-based alert handling**

![Priority handling](screenshots/05_priority_test.png)

**Tamper detection**

![Tamper detection](screenshots/06_tilt_tamper.png)

**Interrupt and serial monitoring**

![Serial monitoring](screenshots/07_serial_interrupts.png)


## Key Engineering Features

- Event-driven input monitoring using AVR Pin Change Interrupts.
- Timer1 configured in CTC mode for periodic monitoring.
- External heartbeat monitoring using a 555 timer circuit.
- Manual heartbeat input for system recovery.
- Priority-based fault detection and response.
- Interrupt-safe event handling using shared state flags.
- LCD, LED and buzzer-based status indication.
- Modular embedded C++ implementation.

## System Architecture

FRED follows a Sense–Think–Act architecture.

```mermaid
flowchart TD
    A[FRED Embedded System]

    A --> B[Event-driven monitoring]
    A --> C[Time-driven monitoring]

    B --> D[Pin Change Interrupts]
    D --> E[PIR Sensor - D8]
    D --> F[Tilt Sensor - D9]
    D --> G[Heartbeat Input - D10]

    C --> H[Timer1 - 1 second event]
    I[Manual Heartbeat - A1] --> J[Main Program]

    E --> J
    F --> J
    G --> J
    H --> J

    J --> K[Priority and State Logic]

    K --> L[LCD Display]
    K --> M[Status LEDs]
    K --> N[Buzzer]
```

## Hardware Components and Pin Mapping

| Component | Arduino Pin | Purpose |
|---|---|---|
| PIR sensor | D8 | Motion detection |
| Tilt sensor | D9 | Tampering and orientation detection |
| 555 timer circuit | D10 | External heartbeat signal |
| Manual heartbeat button | A1 | Manual heartbeat input |
| Green LED | D2 | Healthy system indication |
| Yellow LED | D3 | Warning and fault indication |
| Red LED | D4 | Motion alert indication |
| Buzzer | D5 | Audible alert |
| LCD | D6, D7, D11–D13, A0 | System status display |

## Interrupt-Driven Design

### Pin Change Interrupts

The system uses the AVR `PCINT0_vect` interrupt service routine to monitor changes on the input pins connected to the PIR sensor, tilt sensor and external heartbeat circuit.

The interrupt mechanism detects input transitions and updates event flags for processing by the main program.

This keeps the interrupt routines lightweight and separates event detection from higher-level system decisions.

### Timer1 Periodic Interrupt

Timer1 is configured in Clear Timer on Compare (CTC) mode to generate an approximately one-second periodic event.

Configuration:

- Prescaler: 1024
- Compare register (`OCR1A`): 15624
- Monitoring interval: approximately 1 second

The periodic event allows the main program to perform scheduled heartbeat checks and update the system state.

## Heartbeat Monitoring

The external 555 timer circuit generates a periodic heartbeat signal monitored through D10.

The system tracks heartbeat activity and uses a timeout threshold of approximately 3,000 ms to identify a missing heartbeat.

A manual heartbeat input on A1 provides an additional way to refresh heartbeat activity.

If the expected heartbeat is not received within the configured timeout, the system identifies a heartbeat fault and updates its status accordingly.

## Fault Detection and Priority Logic

FRED uses priority-based decision logic to determine which system condition should control the outputs.

| Priority | Condition | System response |
|---|---|---|
| Highest | Motion detected | Red LED and buzzer alert |
| High | Tilt or tampering detected | Yellow LED and audible warning |
| Fault | Heartbeat timeout | Yellow LED and fault status |
| Normal | No active fault | Green LED and healthy status |

The LCD provides corresponding status messages, allowing the system condition to be monitored during operation.

## System Outputs

The system communicates its state through three output mechanisms:

- **LCD:** Displays the current operating condition and detected fault.
- **LED indicators:** Provide visual feedback for healthy, warning and motion-alert conditions.
- **Buzzer:** Provides an audible indication for relevant alert conditions.

## System Demonstration

The following screenshots show the FRED system operating in different simulated conditions using Tinkercad.

### Complete Hardware Configuration

![Complete FRED hardware configuration](screenshots/01_complete_fred_system.png)

### Operating Conditions

**Normal operation**

![Normal system operation](screenshots/02_normal_operation.png)

**PIR motion detection**

![PIR motion detection](screenshots/03_pir_motion.png)

**Heartbeat failure**

![Heartbeat failure detection](screenshots/04_heartbeat_lost.png)

**Tilt and tamper detection**

![Tilt and tamper detection](screenshots/06_tilt_tamper.png)

### Interrupt and Event Monitoring

The Serial Monitor provides visibility into periodic Timer1 checks, heartbeat pulse activity and detected input events.

![Serial interrupt monitoring](screenshots/07_serial_interrupts.png)

### Priority Handling

![Priority-based alert response](screenshots/05_priority_test.png)

## Testing and Validation

The implementation was developed around the following test scenarios:

- Normal operation with an active heartbeat.
- PIR input activation and motion alert response.
- Tilt input activation and warning response.
- Missing heartbeat and timeout detection.
- Manual heartbeat input.
- Periodic monitoring through Timer1.

These scenarios exercise the event-driven input handling, periodic monitoring and priority-based response logic.

## Repository Structure

```text
FRED/
├── circuit/
├── report/
├── screenshots/
├── TaskM1.cpp
├── TaskM1.ino
└── README.md
```

## Technologies and Concepts

**Languages:** C++

**Hardware:** Arduino Uno R3, PIR sensor, tilt sensor, 555 timer circuit, LCD, LEDs and buzzer.

**Embedded concepts:** AVR interrupts, Pin Change Interrupts, Timer1, CTC mode, event-driven programming, heartbeat monitoring, state management and hardware interfacing.

---

*FRED demonstrates the application of interrupt-driven programming and hardware-level monitoring to an embedded fault-detection system.*
