# Arduino Audio Clipping & Peak Level Indicator

An embedded C/C++ prototype built on an **Elegoo UNO R3** that monitors analog signal amplitude via a 10-bit ADC, streams real-time telemetry over UART, and triggers a visual clipping alert when the input exceeds a calibrated threshold.

## Overview
In audio and signal-processing hardware, clipping occurs when an input signal exceeds a system's maximum linear range, causing distortion. This project demonstrates the core hardware-to-firmware pipeline for peak threshold detection using a 10kΩ potentiometer on `A0` to simulate variable analog signal levels.

## Hardware Components
* **Microcontroller:** Elegoo UNO R3 (ATmega328P)
* **Input Simulation:** 10kΩ Linear Potentiometer (Voltage Divider)
* **Indicator:** 5mm Green LED
* **Current Limiting:** 220Ω Resistor (limits LED current to ~13–15 mA at 5V)
* **Prototyping:** Solderless breadboard and jumper wires

## Pinout & Wiring
| Component | Pin / Terminal | UNO R3 Connection | Notes |
| :--- | :--- | :--- | :--- |
| **10kΩ Potentiometer** | Outer Pin 1 | `5V` | Reference voltage rail |
| **10kΩ Potentiometer** | Center Wiper | `A0` | Variable analog voltage (`0–5V`) |
| **10kΩ Potentiometer** | Outer Pin 2 | `GND` | Common ground |
| **Green LED + 220Ω Resistor** | Anode (+) | `D9` | Digital output trigger (`HIGH` on clip) |
| **Green LED** | Cathode (-) | `GND` | Common ground |

## Firmware Logic (`audio_level_meter.ino`)
1. **ADC Acquisition:** Samples pin `A0` using the UNO's 10-bit Analog-to-Digital Converter, mapping `0–5V` to integer values `0–1023` (~4.88 mV resolution per step).
2. **Threshold Detection:** Evaluates each reading against a software clipping threshold of **`850`** (~4.15V).
   * `value >= 850` → Drives Digital Pin `9` `HIGH` (Clipping LED ON)
   * `value < 850` → Drives Digital Pin `9` `LOW` (Clipping LED OFF)
3. **Serial Telemetry:** Transmits live ADC readings over UART at **`115200` baud** for real-time verification and debugging in the Serial Monitor.

## Verification & Testing

### 1. Breadboard & Microcontroller Wiring
![Hardware Wiring](https://mail.google.com/mail/u/1/?ui=2&ik=4cfa372e27&attid=0.2&permmsgid=msg-f:1886120981466255257&th=1a2cd90a1fb50f99&view=att&disp=safe&realattid=B9FDCC79-A36F-4EB0-925B-B99DB94A3D56&zw)

### 2. Clipping Threshold Trigger (`ADC >= 850`)
![Clipping LED Active](https://mail.google.com/mail/u/1/?ui=2&ik=4cfa372e27&attid=0.1&permmsgid=msg-f:1886120981466255257&th=1a2cd90a1fb50f99&view=att&disp=safe&realattid=43B80E93-18F6-4CB9-9349-61DC49FA5A94&zw)

### 3. Real-Time UART Telemetry (`115200` Baud)
![Serial Monitor Output](<img width="1917" height="942" alt="Screenshot 2026-12-31 132646" src="https://github.com/user-attachments/assets/678b34df-3a93-42bf-a206-3a1a00c4071d" />
)

## Engineering Notes & Troubleshooting
* **Signal Simulation:** Used a 10kΩ potentiometer to produce a clean, repeatable DC sweep (`0–1023`) for deterministic threshold verification before moving to AC-coupled microphone inputs.
* **Hardware Debugging:** Isolated breadboard continuity and rail connections to eliminate floating analog inputs and confirm stable power delivery under load.

## Future Improvements
* Replace the blocking loop with non-blocking `millis()` peak-hold timing so brief transients remain visible to the human eye.
* Integrate an electret microphone amplifier module (e.g., MAX4466) with AC coupling and DC bias centering at `2.5V` (~512 ADC) for live acoustic clipping detection.
