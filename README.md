
# 🤖 Obstacle Avoiding, Bluetooth & Voice Controlled Robot Car

An Arduino-based smart robot car that can move autonomously, avoid obstacles, and be controlled wirelessly using Bluetooth commands and voice commands.

This project combines **Arduino, ultrasonic sensors, Bluetooth communication, servo motors, and a four-wheel drive motor system** to build a multifunctional smart robotic car.

---

## 📌 Project Overview

The main objective of this project is to develop a smart robotic vehicle capable of operating in three different modes:

1. **Obstacle Avoidance Mode:** The robot automatically detects obstacles using an ultrasonic sensor and changes its direction to avoid collisions.
2. **Bluetooth Control Mode:** The robot can be controlled wirelessly using a smartphone connected through Bluetooth.
3. **Voice Control Mode:** The robot responds to voice commands sent from a smartphone through a Bluetooth application.

The robot uses an Arduino-compatible motor driver shield to control four DC motors and a servo motor to rotate the ultrasonic sensor for obstacle detection.

---

## ✨ Features

- 🚗 Four-wheel drive robotic car.
- 📡 Wireless Bluetooth control.
- 🎙️ Voice command operation.
- 📏 Ultrasonic obstacle detection.
- 🔄 Automatic direction changing.
- ⚙️ Servo motor-based sensor scanning.
- 🛑 Automatic stopping and collision avoidance.
- 🔋 Arduino-based control system.

---

## 🛠️ Components Required

| Component | Purpose |
|---|---|
| Arduino Uno | Main controller |
| L293D Motor Driver Shield (AFMotor) | Controls four DC motors |
| 4 DC Gear Motors | Robot movement |
| Ultrasonic Sensor (HC-SR04) | Obstacle detection |
| Servo Motor (SG90) | Rotates ultrasonic sensor |
| Bluetooth Module (HC-05/HC-06) | Wireless communication |
| Robot Car Chassis | Physical structure |
| Battery Pack | Power supply |
| Jumper Wires | Electrical connections |

---

## 📸 Project Images

### 1. Complete Robot Car
Add your robot's final assembled picture here.

![Robot Car](images/robot-car.jpg)

### 2. Circuit Connections
Add the circuit or wiring diagram here.

![Circuit Diagram](images/circuit-diagram.jpg)

### 3. Hardware Components
Add pictures of the components used in this project.

![Hardware Components](images/components.jpg)

### 4. Project Demonstration
Add your project working video or GIF here.

![Robot Working](images/robot-working.gif)

---

## ⚙️ Working Principle

### 1. Obstacle Avoidance

- The ultrasonic sensor continuously measures the distance between the robot and nearby objects.
- If an obstacle is detected within 12 cm, the robot stops.
- The robot moves backward briefly.
- The servo motor rotates the ultrasonic sensor to scan different directions.
- The Arduino compares the available distances.
- The robot turns toward the direction with more available space.

### 2. Bluetooth Control

The robot receives commands through the Bluetooth serial connection.

| Command | Action |
|---|---|
| F | Move Forward |
| B | Move Backward |
| L | Turn Left |
| R | Turn Right |
| S | Stop |

### 3. Voice Control

The smartphone converts voice commands into predefined characters and sends them through Bluetooth.

| Command | Action |
|---|---|
| ^ | Move Forward |
| - | Move Backward |
| < | Turn Left |
| > | Turn Right |
| * | Stop |

---

## 🔌 Pin Configuration

| Component | Arduino Pin |
|---|---|
| Ultrasonic Trig | A1 |
| Ultrasonic Echo | A0 |
| Servo Signal | Digital Pin 10 |
| Motor 1 | Motor Driver Port M1 |
| Motor 2 | Motor Driver Port M2 |
| Motor 3 | Motor Driver Port M3 |
| Motor 4 | Motor Driver Port M4 |

**Note:** The Bluetooth module communicates through the serial interface at 9600 baud. Actual wiring depends on your motor shield and Bluetooth module configuration.

---

## 💻 Software Requirements

- Arduino IDE
- Arduino Uno Board Package
- AFMotor Library
- Servo Library
- Bluetooth Controller Application
- Voice Control Application

### Required Libraries

```cpp
#include <Servo.h>
#include <AFMotor.h>
```

---

## 🚀 Installation & Setup

1. Download or clone this repository.

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
```

2. Open the Arduino IDE.
3. Install the required AFMotor library.
4. Connect the Arduino board to your computer.
5. Upload the Arduino source code (`.ino` file).
6. Connect the Bluetooth module.
7. Pair your smartphone with the Bluetooth module.
8. Send commands using a Bluetooth control or voice control application.
9. Power the robot and test its movement.

---

## 🧠 Technologies Used

- Arduino Programming (C/C++)
- Embedded Systems
- Bluetooth Communication
- Ultrasonic Distance Measurement
- Servo Motor Control
- DC Motor Control
- Robotics and Automation

---

## 🎯 Applications

- Educational robotics projects.
- Basic autonomous navigation.
- Wireless robotic vehicle control.
- Robotics and embedded systems learning.
- Introduction to automation and sensor-based systems.

---

## 🔮 Future Improvements

- Add an ESP32 or Wi-Fi-based control system.
- Integrate an AI-based voice assistant.
- Add a camera for live video streaming.
- Implement GPS-based navigation.
- Improve obstacle detection and path planning.
- Add a rechargeable battery monitoring system.

---

## 👨‍💻 Author

**Piyush Verma**

B.Tech – Computer Science and Engineering (CSE)

Lovely Professional University

---

## ⭐ Acknowledgement

This project was developed as a practical implementation of robotics, embedded systems, automation, and wireless communication.

If you like this project, don't forget to give this repository a ⭐!
