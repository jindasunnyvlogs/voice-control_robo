# Voice-Controlled Home Robot (Offline, Raspberry Pi)

## Project Overview

This project is a **Voice-Controlled Home Robot** built with Raspberry Pi, capable of understanding offline voice commands, moving autonomously, and giving voice feedback. It is designed for hobbyists, makers, and Hack Club enthusiasts who want to learn robotics, offline AI, and embedded systems.

**Features:**

* Offline voice recognition (no cloud required)
* Voice feedback using TTS
* Obstacle detection and avoidance
* Differential drive movement
* Expandable (camera, LEDs, wake word)



## Hardware Requirements

| Component                   | Quantity | Approx. Cost | Notes                               |
| --------------------------- | -------- | ------------ | ----------------------------------- |
| Raspberry Pi 4 (8GB)        | 1        | $115         | Main control unit                   |
| USB Microphone              | 1        | $15          | Voice input                         |
| Speaker + Amp               | 1        | $15          | Voice output                        |
| TB6612 Motor Driver         | 1        | $15          | Motor control                       |
| DC Motors + Wheels          | 2        | $35          | Drive system                        |
| Ultrasonic Sensor (HC-SR04) | 1        | $10          | Obstacle detection                  |
| IMU (MPU6050)               | 1        | $8           | Orientation sensing                 |
| Li-ion Battery Pack + BMS   | 1        | $30          | Portable power                      |
| Buck Converter              | 1        | $8           | Step down voltage to 5V for Pi      |
| 3D Print Material           | Various  | $25          | Chassis, mounts, brackets           |
| Wires, screws, misc         | Various  | $20          | Electrical connections and assembly |

## Software Requirements

* Raspberry Pi OS Lite
* Python 3
* Vosk (offline speech recognition)
* eSpeak or Festival (text-to-speech)
* RPi.GPIO
* smbus2
* sounddevice

## Project Structure

```
robot/
├── main.py
├── voice/
│   ├── listen.py
│   ├── commands.py
├── motion/
│   ├── motors.py
│   ├── avoid.py
├── sensors/
│   ├── ultrasonic.py
│   ├── imu.py
├── speech/
│   ├── tts.py
├── config.py
```

