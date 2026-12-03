Adaptive Street Light Control Using LPC2148

An Embedded C-based intelligent streetlight automation system using the ARM7 LPC2148 microcontroller. The system combines RTC-based time scheduling and LDR-based ambient light sensing to automatically control streetlight operation, helping reduce unnecessary power consumption.



Table of Contents

- "Project Objective" (#project-objective)
- "System Overview" (#system-overview)
- "Key Features" (#key-features)
- "Hardware Components" (#hardware-components)
- "System Operation" (#system-operation)
- "Working Principle" (#working-principle)
- "Firmware Modules" (#firmware-modules)
- "Build and Flash Instructions" (#build-and-flash-instructions)
- "Future Improvements" (#future-improvements)



Project Objective

To develop an intelligent streetlight control system that automatically operates streetlights based on predefined time schedules and surrounding environmental illumination.

The system uses an RTC for time management and an LDR sensor to detect ambient light intensity. Users can configure ON/OFF timings through a keypad-based interface.



System Overview

The project is implemented using the LPC2148 ARM7 microcontroller.

The system integrates the following modules:

- Microcontroller: LPC2148 manages the complete system operation.
- RTC: Maintains real-time clock and date information.
- LDR Sensor: Detects surrounding light intensity.
- ADC: Converts the analog LDR output into digital values.
- LCD: Displays time, date, light intensity, and system status.
- 4×4 Keypad: Allows users to configure streetlight timings.
- External Interrupt: Provides access to the configuration menu.

The streetlight operates based on two conditions: the configured time schedule and the ambient light intensity.



Key Features

- Automatic streetlight ON/OFF control.
- RTC-based scheduling.
- LDR-based environmental illumination detection.
- User-configurable ON/OFF timings.
- RTC date and time configuration.
- 16×2 LCD status monitoring.
- 4×4 matrix keypad interface.
- Interrupt-driven configuration menu.
- Modular Embedded C implementation.



Hardware Components

Component| Purpose
LPC2148| Main ARM7 microcontroller
LDR Sensor| Ambient light detection
ADC| Analog-to-digital conversion
RTC| Time and date management
16×2 LCD| Display interface
4×4 Keypad| User input and configuration
LED| Streetlight output indication
Voltage Divider| LDR sensor interfacing



System Operation

1. Initialize the LPC2148 peripherals.
2. Configure the RTC, LCD, keypad, ADC, and interrupt.
3. Read the current time from the RTC.
4. Read the ambient light intensity through the LDR sensor and ADC.
5. Compare the current time with the configured ON/OFF schedule.
6. Check the environmental illumination level.
7. Control the streetlight based on both conditions.
8. Display the current system status on the LCD.



Working Principle

The system uses a combination of time-based scheduling and environmental illumination sensing.

- The RTC continuously maintains the current time.
- The LDR detects the surrounding light intensity.
- The ADC converts the LDR analog signal into digital data.
- The microcontroller evaluates the time and illumination conditions.
- The streetlight is switched ON when both configured conditions are satisfied.
- Otherwise, the streetlight remains OFF.



Firmware Modules

Module| Responsibility
"project_main.c"| Main application logic
"ADC.c"| ADC initialization and conversion
"ldr.c"| LDR sensor interfacing
"rtc.c"| RTC initialization and time management
"lcd.c"| LCD display operations
"kpm.c"| Keypad scanning and key detection
"intrpt.c"| External interrupt handling
"settime.c"| RTC and schedule configuration
"delay.c"| Delay generation



Build and Flash Instructions

1. Install Keil µVision.
2. Create or open an LPC2148 project.
3. Add the required Embedded C source and header files.
4. Configure the target microcontroller as LPC2148.
5. Compile the project and resolve any errors.
6. Generate the HEX file.
7. Flash the HEX file onto the LPC2148 board using Flash Magic.
8. Verify the RTC, keypad, LCD, LDR, and streetlight operation.



Future Improvements

- Wireless monitoring and control.
- IoT-based streetlight management.
- Energy consumption monitoring.
- Automatic brightness adjustment.
- Centralized monitoring of multiple streetlights.



Developed using Embedded C and LPC2148 ARM7 Microcontroller.
