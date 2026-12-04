# Hydroponic Monitoring System

**ELEN 4327 — Instrumentation and Measurement**  
Inter American University of Puerto Rico, Bayamón Campus

A modular, low-cost instrumentation system that monitors cultivation conditions, detects out-of-range measurements, and provides local visual and audible alerts. An Arduino Uno R3 consolidates the conditioned sensor outputs for digital monitoring.

## System architecture

```mermaid
flowchart TD
    S["Environmental sensors"] --> C["Signal conditioning"]
    C --> W["Threshold comparators"]
    W --> L["Transistor logic"]
    L --> A["LED and buzzer"]
    C --> U["Arduino Uno R3"]
    U --> D["Serial monitoring"]
```

Separate analog circuits use voltage dividers, op-amp buffers, instrumentation amplifiers, filters and comparators. The analog stages use a ±15 V supply and the reference/logic stages use a 5 V rail. The Arduino shares a common ground and receives only verified, conditioned 0–5 V analog signals.

## Circuit diagrams

Each schematic is reproduced from the team's design work. The captions identify the conditioning, threshold and indication stages.

### 1. Light intensity

![Light intensity circuit](circuits/light.png)

- **Input and conditioning** — GL5528 photoresistor and resistor divider convert changing light into voltage. U2A buffers the divider and the output filter conditions the LIGHT signal.
- **Decision and alert** — U2B compares it with a nominal 3.69 V reference. An NPN inverter drives the low-light indication and buzzer. The sufficient-light LED operates above the threshold.
- **Controller** — Conditioned LIGHT output connects to A2.

### 2. Barometric pressure

![Atmospheric pressure schematic](circuits/barometric-pressure.png)

- **Input and conditioning** — The analog pressure design amplifies a differential millivolt signal using an LM324N instrumentation amplifier.
- **Decision and alert** — High and low comparators check the amplified voltage against nominal reference levels near 1.015 V and 0.994 V. Transistor logic controls the status LEDs and buzzer.
- **Controller** — A5 is reserved for a verified analog output. A BMP581 installation instead requires its digital I²C/SPI interface. The bench-test static offset remains a calibration issue.

### 3. Temperature

![Temperature sensing circuit](circuits/temperature.png)

- **Input and conditioning** — The LM335 produces approximately 10 mV/K. An inverting stage followed by gain and offset conditioning converts that voltage to the TEMP output.
- **Decision and alert** — Window comparators distinguish acceptable temperature from a fault. BJT logic drives the green status LED or the warning LED and buzzer.
- **Controller** — Conditioned TEMP connects to A0.

### 4. Growing-medium moisture

![Growing-medium moisture sensing circuit](circuits/growing-medium-moisture.png)

- **Input and conditioning** — The HW-103 moisture sensor output passes through an RC conditioning network and diode clamps.
- **Decision and alert** — A dual comparator tests the nominal 2.0–3.0 V window. Transistor NOR logic asserts the normal indicator only when neither limit is exceeded.
- **Controller** — Verified analog output connects to A4.

### 5. Reservoir water level

![Hydrostatic water-level sensing circuit](circuits/water-level.png)

- **Input and conditioning** — A differential pressure sensor feeds an instrumentation amplifier with nominal gain of approximately 1000. R71/R72 halve the amplified voltage, then U9A buffers the ADC output.
- **Decision and alert** — Window comparators and transistor logic indicate whether the reservoir level is acceptable or outside the limits.
- **Controller** — ADC.HydroStatic connects to A3. The physical calibration maps 0 in to 3.00 V, 5 in to 3.35 V, 7 in to 3.45 V and 10 in to 3.50 V.

## Arduino channel mapping

| Channel | Signal |
|---|---|
| A0 | Temperature |
| A2 | Light intensity |
| A3 | Reservoir level |
| A4 | Growing-medium moisture |
| A5 | Verified analog barometric-pressure output |
| D2 | Optional DHT11 air-humidity module |

## Validation and limitations

The team simulated the circuits in Multisim, assembled the hardware and verified outputs with a multimeter. The measured light reference was 3.60 V versus a calculated 3.69 V (2.44% error). The water-level channel was calibrated against physical heights. The barometric sensor's static offset remained unresolved, and the optional air-humidity measurement requires separate validation.

## Project collaborators

- [zkp-1](https://github.com/zkp-1) — Lead design and substantial system testing.
- [Bryan Feliciano Vélez](https://github.com/bryanfeliciano) — Materials sourcing, system assembly, troubleshooting and testing.

## Project report

The complete signed technical report is restricted to project collaborators.
