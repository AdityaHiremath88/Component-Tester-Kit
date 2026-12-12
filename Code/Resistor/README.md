# Resistor Testing Module

This module implements the resistor measurement functionality of the Component Tester Kit.

## Key Features
- Automatic resistance measurement
- Multiple measurement ranges
- ADC-based voltage acquisition
- Resistance calculation and OLED result display

## Hardware Configuration
- Microcontroller: STM32
- Measurement ADC: PA0
- Range selection: PB0, PB1, PB10, PB11
- Display: OLED via I²C

## Source Files

This module contains two source files:

| File | Purpose |
|---|---|
| `resistor.cpp` | Resistor measurement and processing implementation |
| `resistor.h` | Function declarations and header definitions |
