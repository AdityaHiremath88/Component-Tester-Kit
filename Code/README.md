# Firmware Documentation

## Component Tester Kit

The **Component Tester Kit** is an STM32-based hardware testing platform designed to identify and characterize commonly used electronic components through dedicated measurement and testing routines.

This directory contains the firmware reference programs developed for the individual component-testing functions of the system. The programs interface with the testing circuitry and OLED display to perform component-specific measurements and present the results to the user.

---

## 1. Firmware Overview

The firmware is organized around individual testing routines, each designed for a particular electronic component or device.

| Component | Testing Function |
|---|---|
| Resistors | Resistance measurement |
| Diodes | Forward voltage and polarity detection |
| LEDs | LED identification and forward voltage measurement |
| Capacitors | Capacitance measurement |
| BJTs | NPN/PNP identification and approximate gain estimation |
| MOSFETs | MOSFET identification and basic switching tests |

## 2. Hardware Platform

The project uses an **STM32 microcontroller-based architecture** with dedicated test points, measurement circuitry, and an OLED display interface.

Key hardware interfaces include:

- **Microcontroller:** STM32-based development platform
- **Display:** SH1106 OLED using I²C communication
- **Measurement:** ADC-based voltage sensing
- **Test Interface:** Three component test terminals (TP1, TP2 and TP3)
- **Control Interface:** Push-button navigation
- **Measurement Circuitry:** Resistor networks and controlled test signals

## 3. Firmware Modules

The following reference programs are included in this repository:

| Reference File | Description |
|---|---|
| `Resistor_test_code_new.pdf` | Resistor measurement routine |
| `Diode Code.pdf` | Diode testing routine |
| `LED Code.pdf` | LED detection and measurement |
| `Big Capacitor code.pdf` | Large capacitor measurement |
| `Small Capacitor code.pdf` | Small capacitor testing reference |
| `Transistor Code.pdf` | BJT identification and testing |
| `MOSFET.pdf` | MOSFET testing routine |
| `Final Program.pdf` | Additional component tester program reference |

## 4. Measurement and Testing Approach

The firmware uses controlled electrical test conditions and microcontroller-based measurements to evaluate the connected component.

The general testing workflow consists of:

1. Selecting the required component-testing function.
2. Applying the corresponding test conditions through the hardware circuitry.
3. Acquiring electrical measurements using the microcontroller's ADC.
4. Processing the measured values using component-specific logic.
5. Displaying the identified component or measurement result on the OLED interface.

## 5. Repository Organization

```text
Code/
├── README.md
└── Reference_PDFs/
    ├── Final Program.pdf
    ├── Resistor_test_code_new.pdf
    ├── Diode Code.pdf
    ├── LED Code.pdf
    ├── Big Capacitor code.pdf
    ├── Small Capacitor code.pdf
    ├── Transistor Code.pdf
    └── MOSFET.pdf
```

## 6. Development Notes

- The reference programs are preserved in their original PDF format.
- Individual testing routines are documented separately for easier reference.
- Hardware pin assignments and peripheral configurations should be checked against the corresponding program before compiling or modifying firmware.
- The repository distinguishes the individual reference programs from the final integrated hardware implementation.

## 7. Project Scope

This firmware forms the software component of the Component Tester Kit, combining embedded programming, ADC-based measurement, GPIO control, I²C communication, and component-specific testing logic.

The project demonstrates the practical integration of embedded firmware with electronic measurement hardware to create a functional component-testing instrument.

---

**Project:** Component Tester Kit  
**Domain:** Embedded Systems | Electronics Testing | STM32  
**Repository:** Component-Tester-Kit
