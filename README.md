# STM32 Blue Pill - Push Button Controlled LED

**Name:** S Pavan Sundhar
**Class/Batch:** 1 oct 2026

## Objective
To interface a push button and an LED with the STM32 Blue Pill (STM32F103C8T6) using basic GPIO programming.

## Working
The LED turns ON when the push button is pressed and turns OFF when it is released.

| Button Status | LED Status |
|---------------|------------|
| Pressed       | ON         |
| Released      | OFF        |

## GPIO Pin Configuration
| Component   | Pin | Mode                 |
|-------------|-----|----------------------|
| Push button | PB0 | Input (internal pull-up) |
| LED         | PA1 | Output               |

## Circuit Connections
- PB0 to push button, other leg of button to GND
- PA1 to resistor R1, R1 other end to LED anode
- LED cathode to GND

## Explanation
The button pin uses the internal pull-up, so it reads HIGH when released and LOW when pressed. The program reads the pin with digitalRead(). If it reads LOW, the LED pin is set HIGH with digitalWrite(), otherwise it is set LOW. This runs continuously in the loop. Only basic GPIO is used, with no interrupts or timers.

## Files
- main.cpp - source code
- Circuit diagram screenshot

## Simulation Note
Wokwi does not support the STM32 Blue Pill, so a live simulation was not possible. The circuit diagram and code are provided.
