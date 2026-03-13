# PicoTick

A 4-digit 7-segment display clock built for the Raspberry Pi Pico (RP2040) using C and the Pico SDK.

## Features
- Hardware timer interrupts for non-blocking display updates.
- 12-hour AM/PM time format.
- GPIO multiplexing to control 4 digits with minimal pins.
- Built using the standard C <time.h> library.

## Hardware Setup
- MCU: Raspberry Pi Pico
- Display: 4-Digit 7-Segment Display (Common Cathode/Anode)
- Pins: Defined in `main.c` (A-G for segments, D1-D4 for digits)

## How It Works
The project uses a repeating timer callback that triggers every 5ms.
This ensures the display remains flicker-free by multiplexing the digits in the background while the CPU remains free for other tasks in the main loop.
