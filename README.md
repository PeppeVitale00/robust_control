# Robust Control

## Project Overview

This repository contains the implementation developed by Group 5 for the assigned control systems project.
The objective is to stabilize an inverted pendulum, i.e., maintain the pendulum in an inherently unstable (non-equilibrium) upright position.

## System Description

The system consists of a pendulum actuated by a motor.
In the initial state, the pendulum rests in its stable equilibrium position (hanging downward). By driving the motor and adjusting its rotation direction, a torque is applied to the pendulum, inducing oscillatory motion.

The control task involves:

- Regulating motor direction and angular velocity,

- Applying the required torque to swing the pendulum upward,

- Bringing the pendulum to the inverted equilibrium,

- Maintaining the pendulum balanced in that unstable configuration through appropriate feedback control.

The project aims to design, implement, and validate this control strategy.

## System Overview – Full Setup Photo



![](/assets/images/full_setup.jpg)

## Electric diagram

![](/assets/images/diagram.jpg)

## Part list

All the necessary part in listed above:
- **ESP32 Dual-core processor**
- **DC-DC Converter:**
  - Working range: 3/40 V 
  - Output 1,5/  - 35V
  - Adjustment Potentiometer
- **AS5600** use a contectless magnetic sensor to detect angula position of a rotatating magnet. 
The magnet is polarized along half of the circular perimeter.
- **Rotary encoder** that allow to measure the speed and the direction of the rotation
- **Electric 5V Motor** which drive the flywheel
- **BTS7960 driver motor**
- **12V Power Supply**

![](/assets/images/all_part.jpg)






