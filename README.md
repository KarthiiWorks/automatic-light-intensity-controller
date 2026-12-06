# Automatic Light Intensity Controller Using Arduino Uno

## 1. Project Overview

This project demonstrates an automatic light intensity control system using an Arduino Uno and a Light Dependent Resistor (LDR).

The Arduino Uno reads the ambient light intensity through its analog input pin and controls an LED using Pulse Width Modulation (PWM).

The system demonstrates the basic concept of sensor interfacing and output control in embedded systems.

## 2. Components Required

| Component | Quantity |
|---|---:|
| Arduino Uno | 1 |
| LDR (Light Dependent Resistor) | 1 |
| 10 kΩ Resistor | 1 |
| LED | 1 |
| 220 Ω Resistor | 1 |
| Breadboard | 1 |
| Jumper Wires | As required |

## 3. Arduino Circuit Connections

The circuit consists of two sections:

### A. LDR Sensor Circuit

The LDR is connected to the Arduino Uno using a voltage divider circuit.

| LDR Circuit Component | Connection |
|---|---|
| LDR first terminal | Arduino 5V |
| LDR second terminal | Arduino A0 |
| 10 kΩ resistor first terminal | A0 junction |
| 10 kΩ resistor second terminal | GND |

### B. LED Output Circuit

The LED is connected to the Arduino Uno through a current-limiting resistor.

| LED Component | Connection |
|---|---|
| LED anode (+) | Arduino digital pin 9 through 220 Ω |
| LED cathode (-) | GND |

## 4. Working Principle

The LDR changes its resistance depending on the surrounding light intensity.

The voltage divider circuit converts the resistance variation into an analog voltage.

The Arduino Uno reads this voltage through analog pin A0.

The sensor reading is converted into a PWM value between 0 and 255.

The Arduino then uses the PWM output at digital pin 9 to control the LED brightness.

In this circuit:

- Higher light intensity produces a higher analog reading.
- Lower light intensity produces a lower analog reading.
- LED brightness increases with the sensor reading.

## 5. Arduino Programming

The project is programmed using Arduino C++.

The following functions are used:

- `analogRead()` – Reads the LDR sensor value.
- `millis()` – Controls the periodic sampling interval.
- `map()` – Converts the sensor reading into a PWM value.
- `constrain()` – Restricts the PWM value to its valid range.
- `analogWrite()` – Controls LED brightness.
- `Serial.println()` – Displays sensor readings and LED brightness.

## 6. Sensor Sampling Interval

The sensor is sampled every 500 milliseconds.

The `millis()` function is used instead of `delay()` to perform periodic sensor readings without blocking the main program.

## 7. Expected Output

The Arduino continuously monitors ambient light intensity and adjusts LED brightness based on the sensor reading.

The Serial Monitor displays:

- LDR analog sensor value (0–1023).
- Corresponding LED PWM value (0–255).

## 8. Circuit Diagram

The Arduino Uno circuit consists of an LDR voltage divider connected to analog pin A0 and an LED connected to PWM pin D9.

Refer to the wiring diagram available in the `Circuit` folder.

## 9. Simulation

The circuit can be tested using the Wokwi Arduino simulator.

Simulation Link: [Add Wokwi Project URL]

## 10. Conclusion

This project demonstrates the fundamentals of Arduino-based embedded systems, including analog sensor interfacing, periodic data acquisition, voltage divider circuits and PWM-based output control.

It provides a simple practical implementation of a sensor-driven electronic control system.

## 11. Future Improvements

- Implement sensor reading filtering.
- Introduce configurable light intensity thresholds.
- Add multiple LED outputs.
- Extend the circuit to support automatic lighting applications.
