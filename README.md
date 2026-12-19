
# Arduino Line-Following Robot

## Project Overview

An educational robotics project using Arduino to build
an autonomous robot that detects and follows a white path.

The project combines programming, electronics, sensor
integration, and motor control.

## Technologies

- Arduino Uno
- Arduino C++
- Infrared (IR) sensors
- L298N motor driver
- DC geared motors

## Hardware Components

| Component | Quantity |
|---|---:|
| Arduino Uno | 1 |
| IR sensors | 2 |
| L298N motor driver | 1 |
| DC motors | 2 |
| Robot chassis | 1 |
| Wheels | 2 |
| Battery pack | 1 |
| Jumper wires | As required |

## Wiring

| Component | Arduino Pin |
|---|---|
| Left IR Sensor | D2 |
| Right IR Sensor | D3 |
| L298N ENA | D5 |
| L298N IN1 | D7 |
| L298N IN2 | D8 |
| L298N ENB | D6 |
| L298N IN3 | D9 |
| L298N IN4 | D10 |

## How It Works

1. The IR sensors detect the surface beneath the robot.
2. Arduino reads the sensor signals.
3. The program evaluates the sensor readings.
4. The motor driver controls the two DC motors.
5. The robot adjusts its movement to follow the path.

## Programming Concepts

- Variables and constants
- Digital input and output
- Conditional statements
- Functions
- Sensor reading
- Motor control
- Basic robotics logic

## Educational Applications

This project demonstrates how programming can control
physical devices.

It can introduce students to:
- Robotics fundamentals
- Sensors and electronic components
- If/else conditions
- Problem-solving
- Real-world applications of coding

## Source Code

See `LineFollowingRobot.ino`.

## Future Improvements

- Add more sensors for improved tracking.
- Implement adjustable motor speed.
- Add obstacle detection.
- Improve turning and path recovery.
