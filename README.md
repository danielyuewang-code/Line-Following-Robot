# STM32 LiDAR Obstacle Avoidance Robot

This project implements a differential-drive robot using an STM32 microcontroller and a UART-based LiDAR sensor for real-time obstacle detection and navigation.

## 🔧 Features

- Embedded C firmware on STM32
- UART-based LiDAR integration
- Real-time obstacle avoidance logic
- PWM motor control
- Hardware bring-up and signal validation using oscilloscope and multimeter

---

## 🧠 System Overview

The robot uses a differential drive configuration (two independently driven wheels).  
LiDAR distance measurements are received over UART and parsed in real time.

Navigation logic:
- If obstacle distance > threshold → move forward
- If obstacle detected → turn toward free space
- Continuous update loop for smooth motion

---

## 🛠 Hardware

- STM32 microcontroller
- UART LiDAR sensor (e.g., TFmini / RPLiDAR)
- Dual DC motors
- Motor driver (L298N / similar)
- 7.4V LiPo battery
- Bench power supply (for bring-up)

---

## 🔬 Hardware Bring-Up

During testing:

- Verified 3.3V and 5V rails using multimeter
- Confirmed PWM motor outputs with oscillososcope
- Validated UART signal integrity
- Checked current draw under load

---

## 📂 Project Structure

