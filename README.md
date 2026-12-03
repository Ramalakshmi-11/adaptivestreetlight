# Adaptive Street Light Control Using LPC2148

An Embedded C-based intelligent streetlight automation system using the ARM7 LPC2148 microcontroller. The system combines RTC-based time scheduling and LDR-based ambient light sensing to automatically control streetlight operation, helping reduce unnecessary power consumption.

---

## Table of Contents

- [Project Objective](#project-objective)
- [System Overview](#system-overview)
- [Key Features](#key-features)
- [Hardware Components](#hardware-components)
- [System Architecture](#system-architecture)
- [System Operation](#system-operation)
- [Working Principle](#working-principle)
- [Firmware Modules](#firmware-modules)
- [Build and Flash Instructions](#build-and-flash-instructions)
- [Applications](#applications)
- [Future Improvements](#future-improvements)
- [Conclusion](#conclusion)

---

## Project Objective

The main objective of this project is to develop an intelligent streetlight control system that automatically operates streetlights based on predefined time schedules and surrounding environmental illumination.

The system uses an RTC (Real-Time Clock) for time management and an LDR (Light Dependent Resistor) sensor to detect ambient light intensity.

Users can configure the streetlight ON/OFF timings through a keypad-based interface.

---

## System Overview

The project is implemented using the LPC2148 ARM7 microcontroller.

The system integrates multiple hardware peripherals to achieve automatic streetlight control 

###Major Modules
- **LPC2148 Microcontroller:** LPC2148 Controls the complete system operation.
- **RTC Module:** Maintains real-time clock and date information.
- **LDR Sensor:** Detects surrounding light intensity.
- **ADC:** Converts the analog LDR output into digital values.
- **16x2 LCD:** Displays time, date, light intensity, and system status.
- **4×4 Keypad:** Allows users to configure streetlight timings.
- **External Interrupt:** Provides access to the configuration menu.
-**LED:** Represents the streetlight output
The streetlight operates based on two conditions: the configured time schedule and the ambient light intensity.
---

##Key Features

- Automatic streetlight ON/OFF control.
- RTC-based scheduling.
- LDR-based environmental illumination detection.
- User-configurable ON/OFF timings.
- RTC date and time configuration.
- 16×2 LCD status monitoring.
- 4×4 matrix keypad interface.
- Interrupt-driven configuration menu.
- Modular Embedded C implementation.

---

## Hardware Components

| Component | Description |
|---|---|
| LPC2148 | ARM7 Microcontroller |
| LDR Sensor | Ambient light detection |
| ADC | Analog-to-digital conversion |
| RTC | Time and date management |
| 16×2 LCD | Display interface |
| 4×4 Keypad | User input interface |
| LED | Streetlight output indication |
| Resistors | Voltage divider and interfacing |

---
## System Architecture

The system consists of three major sections.

### 1. Input Section

- LDR Sensor
- 4×4 Keypad

### 2. Processing Section

- LPC2148 Microcontroller
- ADC Peripheral
- RTC Interface

### 3. Output Section

- 16×2 LCD Display
- LED Streetlight Indication

The LPC2148 acts as the central processing unit and coordinates communication between all the peripherals.

---

## System Operation

The system operates through the following sequence:

1. Initialize the LPC2148 microcontroller.
2. Configure the required peripherals.
3. Initialize RTC, LCD, Keypad, ADC and External Interrupt.
4. Read the current time from the RTC.
5. Read ambient light intensity using the LDR sensor.
6. Convert analog sensor output into digital data using ADC.
7. Compare the current time with the configured streetlight schedule.
8. Evaluate the environmental illumination level.
9. Control the streetlight according to the programmed conditions.
10. Display the current time and system status on the LCD.

---

## Working Principle

### 1. Time-Based Control

The RTC maintains the current time and date. The microcontroller compares the RTC time with the user-configured streetlight ON/OFF timings.

### 2. Light-Based Control

The LDR sensor detects surrounding light intensity. Its analog output is given to the ADC of the LPC2148, which converts the signal into digital values.

### 3. Streetlight Control

The microcontroller processes the time and illumination information and controls the streetlight according to the programmed logic.

---

## Firmware Modules

The firmware is developed using Embedded C.

| Module | Function |
|---|---|
| Main Program | Controls overall application flow |
| ADC Module | Reads analog sensor values |
| LDR Module | Interfaces with the light sensor |
| RTC Module | Maintains time and date |
| LCD Module | Displays information |
| Keypad Module | Scans and detects key inputs |
| Interrupt Module | Handles external interrupt events |
| Time Configuration | Configures RTC and streetlight timings |
| Delay Module | Generates required delays |

---

## Build and Flash Instructions

1. Install Keil µVision IDE.
2. Create an LPC2148 microcontroller project.
3. Add the required Embedded C source and header files.
4. Configure the target microcontroller.
5. Compile the project.
6. Resolve compilation errors, if any.
7. Generate the HEX file.
8. Connect the LPC2148 development board.
9. Flash the HEX file using Flash Magic.
10. Verify the operation of all hardware modules.

---

## Applications

- Smart streetlight automation.
- Energy-efficient lighting systems.
- Automatic outdoor lighting.
- Smart city infrastructure.
- Intelligent lighting management systems.

---

## Future Improvements

- IoT-based remote monitoring.
- Wireless streetlight control.
- Energy consumption monitoring.
- Automatic brightness adjustment.
- Centralized streetlight management.
- Fault detection and notification.

---

## Conclusion

The Adaptive Street Light Control System demonstrates the application of embedded systems in intelligent lighting automation.

By integrating the LPC2148 microcontroller, RTC, LDR sensor, ADC, LCD and keypad, the system provides an automated approach to streetlight management based on time scheduling and environmental illumination.

---

*Technologies Used:* Embedded C | ARM7 LPC2148 | ADC | RTC | LCD | Keypad

*Project Domain:* Embedded Systems and Microcontrollers



