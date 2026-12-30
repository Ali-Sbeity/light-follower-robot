The robot uses three LDR sensors to detect light and move towards the brightest light source.

A push button for start-stop control and automatic light calibration, and two potentiometers to adujst speed and turning sensitivity.

The robot changes the left and right motor speeds accoding to the light difference between left and right LDR sensors to turn towards the light. It moves straight when the difference is small, slows down when getting closer to the light source, and stops when the light is strong enough.


## Components List

- **1×** Arduino Uno board
- **1×** L298N motor driver module
- **2×** 12v DC gear motor with wheels
- **3×** LDR light sensors
- **3×** 10Kohm Resistors
- **1×** LED
- **1×** 330ohm Resistor
- **1×** push button
- **2×** 10Kohm Potentiometers
- **2×** 18650 Li-ion batteries (3.7v each)
- **1×** 18650 battery holder
- **1×** 2WD robot chasis kit
- **1×** Bread board
- **30×** jumber wires

## Wiring diagram: 

[wiring-diagram.png](wiring-diagram.png)


## Source code: 

[code.ino](code.ino)

