# Capacitor Testing Module

This module is part of the Component Tester Kit, designed to measure the capacitance of unknown capacitors.

## Overview

The capacitor testing module measures capacitance using the STM32 microcontroller by monitoring the capacitor's charging and discharging behaviour.

## Hardware Configuration

- Microcontroller: STM32
- Capacitor measurement input: PA1
- Small capacitor charging: PA8
- Large capacitor charging: PA5
- Capacitor discharge: PB15
- OLED display: I²C (PB6 – SCL, PB7 – SDA)

## Functionality

- Capacitor charging and discharging measurement.
- Capacitance calculation.
- Display of measurement results.

