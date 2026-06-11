# Motion-Activated Street Light

Smart street light that activates only on motion detection during night hours.

## Features
- Motion detection using PIR sensor
- Automatic day/night detection using LDR
- Light only activates at night — saves electricity
- No manual switching needed

## Components Used
- PIR Sensor
- LDR (Light Dependent Resistor)
- Relay Module
- Arduino
- Street Light Load

## How It Works
LDR continuously monitors ambient light level.
During daytime — system stays OFF regardless of motion.
During night — PIR sensor activates and triggers relay on motion detection.
Light stays ON for set duration then auto OFF.

## Skills Demonstrated
Arduino · PIR Sensor · LDR · Relay Control · Sensor Interfacing · Embedded C
