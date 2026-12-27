# Arduino Autonomous Robot Car

This repository contains the Arduino sketches developed for an autonomous robot car project.

## Project functions

- **Line following:** Uses three infrared (IR) sensors to detect the track and control the motors.
- **Ramp detection and 360-degree rotation:** Uses the MPU-6050 accelerometer and gyroscope to detect the ramp angle and measure rotation.
- **Obstacle detection:** Uses an HC-SR04 ultrasonic sensor to measure distance and stop the robot when an obstacle is within the programmed threshold.
- **Bluetooth control:** Provides a separate sketch for manually controlling the robot using Bluetooth commands.

## Source files

| File | Description |
|---|---|
| `LineFollowingCar.ino` | IR line following and rotary encoder distance measurement |
| `Ramp_360_Spin.ino` | MPU-6050 ramp detection and 360-degree spin |
| `ObstacleDetection.ino` | HC-SR04 obstacle detection |
| `BluetoothControlledCar.ino` | Bluetooth motor control |

## Hardware

- Arduino Uno
- L298N motor driver
- Four DC motors
- Three IR sensors
- Rotary encoder(s)
- HC-SR04 ultrasonic sensor
- MPU-6050 accelerometer and gyroscope
- Bluetooth module (for the Bluetooth control sketch)
- Battery power supply

## Arduino libraries

The ramp detection sketch uses:
- `Adafruit MPU6050`
- `Adafruit Unified Sensor`

The line-following sketch uses the Arduino `LiquidCrystal` library.

Install the required libraries through **Arduino IDE → Sketch → Include Library → Manage Libraries**.

## Uploading a sketch

These are separate Arduino sketches for different functions. Open the required `.ino` file in Arduino IDE, connect the Arduino board, select the correct board and port, then upload that sketch. The sketches should not be assumed to be one integrated program.

## Notes

Pin assignments and sensor logic are defined in each source file. Check the wiring against the pin definitions before uploading.
