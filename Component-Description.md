### Description of the components:
**WS2812B LEDs**
These LEDs have two benefits compared to normal RGB LEDs.

1. Only one Pin is needed to address all 6 sides individually
1. R G and B information is transmitted over one cable -> less cable salad

**Spark core:**  
Is basically a small Arduino with Wifi. Using Wifi allows us to basically control all smart home devices that can be controlled via smartphone app.  
60MOhm resistor (6x 10MOhm resister in a row) and copper foil:  
The Resistors in combination with the copper foil that surrounds the inside of each side of the cube allow to detect changes in the capacity which can be used to detect touch events.  
Basically how this works is: The Resistor connects two PINs (e.g. D4, output and D5, input). The copper foil is also connected to the second PIN. When D4 gets turned from LOW to HIGH the time is measured until D5 turns to HIGH. This time changes depending on the capacity, and the capacity increases when a hand hovers over or touches the copper foil.

**3D printed cube:**  
Printing the cube gave us the ability to test different approaches, and highly customize the design. Also this made it possible to have the electronics and battery distanced from the outside of the cube without throwing shadows.

**Vibration motor:**  
The vibration motor is used for tactical feedback, e.g. when you rotate the cube to reduce the brightness, a short vibration indicates the lowest dim setting, so I the cube is turned a little more after the vibration the lights are turned off.

**MPU6050:**   
This chip is a combination of a gyro and an accelerometer sensor. The accelerometer can be used to measure an acceleration in every direction, but since gravity is a constant acceleration downwards we use the accelerometer mostly to determine which side of the cube is on top.
The gyro sensor is used to detect when the cube is rotated around its vertical axis. It also measures the direction and acceleration of the rotation movement.

**Electret Microphon:**  
The microphone delivers an analog signal that represents the amplitude of the sounds it records. We only use the maximum and minimum amplitude (the “loudness”). If the difference of max-min is higher than a certain threshold we detect it as a clap. When it happens again within 1 second we detect it as a double clap.