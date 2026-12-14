# Autonomous Obstacle Detection Robot

### Adaptive Speed and Precision Control Based on Environmental Context

## Overview

This project presents the design and development of an autonomous obstacle detection robot capable of detecting nearby objects and adjusting its movement based on the surrounding environment.

The robot uses an Arduino Uno microcontroller and an HC-SR04 ultrasonic sensor to measure the distance between the robot and obstacles. Based on the measured distance, the control system adjusts the motor speed, changes the robot's movement and stops the motors when an obstacle is detected within a critical distance.

The project demonstrates the practical implementation of embedded systems, ultrasonic sensing, motor control and autonomous navigation.

## Project Objectives

- Developed an autonomous two-wheel-drive mobile robot.
- Implemented real-time obstacle detection using ultrasonic sensing.
- Measures obstacle distance using sound-wave reflection.
- Implemented distance-based adaptive speed control.
- Controlling motor direction and speed using an L298N motor driver.
- Reduced collision risk through automatic stopping and turning.

## Hardware Components

| Component   | Description                   |
| ----------- | ----------------------------- |
| Arduino Uno | Main microcontroller          |
| HC-SR04     | Ultrasonic distance sensor    |
| L298N       | Dual H-bridge motor driver    |
| ZK-2WD      | Two-wheel-drive robot chassis |
| DC Motors   | Robot movement                |
| Battery     | 6 × 1.5V power supply         |

## Working Principle

The HC-SR04 ultrasonic sensor transmits ultrasonic waves and receives their reflections from nearby objects. The Arduino calculates the distance using the time taken by the ultrasonic signal to travel to the object and return.

The measured distance is processed by the control algorithm, which determines the appropriate motor response.

### Adaptive Speed Control

The robot uses three distance-based operating conditions:

| Obstacle Distance       | Robot Behaviour       |
| ----------------------- | --------------------- |
| Greater than 40 cm      | Move forward          |
| Between 20 cm and 40 cm | Reduce speed and turn |
| Less than 20 cm         | Stop motors           |

This allows the robot to respond dynamically to obstacles detected in front of it.

## Pin Configuration

| Arduino Pin | Connection      |
| ----------- | --------------- |
| D2          | HC-SR04 Trigger |
| D3          | HC-SR04 Echo    |
| D5          | L298N ENA       |
| D6          | L298N ENB       |
| D8          | L298N IN1       |
| D9          | L298N IN2       |
| D10         | L298N IN3       |
| D11         | L298N IN4       |

## System Architecture

1. The ultrasonic sensor measures the distance to nearby objects.
2. The Arduino receives and processes the distance measurement.
3. The control algorithm selects the required movement.
4. The L298N motor driver controls the DC motors.
5. The robot moves forward, reduces speed and turns, or stops depending on the measured distance.

## Technologies Used

- Arduino programming (C/C++)
- Embedded systems
- Ultrasonic sensing
- Pulse Width Modulation (PWM)
- DC motor control
- Autonomous robotics

## Applications

- Educational robotics
- Autonomous mobile robots
- Warehouse automation concepts
- Obstacle avoidance systems
- Embedded control applications

## Limitations

- Uses a single front-facing ultrasonic sensor.
- Does not include camera-based object recognition.
- Does not implement mapping or advanced path planning.
- Detection accuracy may be affected by object shape and surface characteristics.

## Future Improvements

- Integration of additional ultrasonic sensors.
- Camera-based object detection.
- Improved navigation and path-planning algorithms.
- Wheel encoders for accurate motion control.
- Integration of machine learning for intelligent navigation.

## Conclusion

This project demonstrates an embedded autonomous robotic system that combines ultrasonic distance measurement and adaptive motor control. It provides practical experience in robotics, microcontroller programming, sensor integration and autonomous obstacle avoidance.

## Author

Arjun Chinnaramannagari

MSc Applied Artificial Intelligence – University of Greenwich, UK

B.Tech Electrical and Electronics Engineering

Project Contributions

Designed and developed the autonomous obstacle detection robot.

Implemented ultrasonic distance measurement using the HC-SR04 sensor.

Developed Arduino-based embedded control logic.

Integrated the L298N motor driver for DC motor speed and direction control.

Implemented distance-based adaptive speed control and obstacle avoidance.

Tested the robot's movement and obstacle response under different conditions.

Areas of Interest

Artificial Intelligence | Robotics | Embedded Systems | Machine Learning | Autonomous Systems

GitHub: https://github.com/crarjun9989-boop

## License

This project is available under the MIT License.
