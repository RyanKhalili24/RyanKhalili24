# Ryan Khalili

Junior studying Electrical & Computer Engineering at USC, looking for a Summer 2027 internship in embedded systems, firmware, chips, or AI.

I like working on the line where software meets hardware: bare-metal C on a brand-new chip, CUDA kernels on a GPU, a camera and a servo that have to agree on where something is in the real world. Last summer I did post-silicon validation at Alif Semiconductor, debugging firmware on new Arm Cortex-M55 silicon. The projects below are mostly me chasing that same boundary from the other side. Long term, I want to build an AI hardware company.

## Tech Stack

![C](https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=for-the-badge&logo=nvidia&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Swift](https://img.shields.io/badge/Swift-F05138?style=for-the-badge&logo=swift&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Arm Cortex-M](https://img.shields.io/badge/Arm_Cortex--M-0091BD?style=for-the-badge&logo=arm&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00878F?style=for-the-badge&logo=arduino&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![SwiftUI](https://img.shields.io/badge/SwiftUI-0071E3?style=for-the-badge&logo=swift&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=next.js&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![KiCad](https://img.shields.io/badge/KiCad-314CB0?style=for-the-badge&logo=kicad&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

## Projects

**Computer-Vision Laser Tracking System**
- Real-time computer-vision system in Python and OpenCV that tracks a moving target and aims a two-axis laser mount
- The camera and laser sit in different spots, so pixel position doesn't map to a servo angle and the error shifts with distance
- Trained a linear-regression model on calibration data mapping target position and apparent size to pan/tilt commands, correcting the offset and distance from measured data
- Streams predictions to an Arduino and a PCA9685 driver running the servos
- `Python` · `OpenCV` · `scikit-learn` · `Arduino`

**GPT-2 Inference Engine in CUDA** *(in progress)*
- A GPT-2 inference engine written from scratch in C and CUDA, hand-written kernels instead of a framework
- Kernels for the core transformer ops (tiled matmul, GELU, softmax, LayerNorm, attention), each validated against a CPU reference
- Roadmap: INT8 weight quantization, KV caching, and a containerized API on Kubernetes
- Built on a Pascal GPU to learn the GPU stack from the ground up
- `C` · `CUDA` · `Python`

**Active Notch-Filter Guitar** — "The Corrupted Chord"
- Active twin-T notch filter that strips the 196 Hz fundamental out of a guitar pickup's signal
- Simulated in LTspice (~40 dB rejection at the notch), then laid out and routed a 4-layer board in KiCad
- Hand-assembled the SMD board with a solder-paste stencil and hot-plate reflow, built into a playable cigar-box guitar
- LM324 op-amp with a TC7660 charge pump off a 9 V battery and two trimmers to tune the notch
- `Analog design` · `LTspice` · `KiCad` · `SMD assembly`

**Did I Forget It?** · [demo](https://www.youtube.com/shorts/5BZGwjae34A)
- ESP32-S3 cameras plus a vision/LLM pipeline that texts you a photo of what you left behind the moment you leave home
- Built the entire server: a Flask ingest pipeline with a background YOLO worker, Claude-vision item detection that diffs each surface against a calibrated empty-frame photo, a rules engine, phone-geofence departure, and a Telegram bot you can ask "where are my keys?" from anywhere
- About 97% of frames are filtered on-device; median forgotten-item alert lands ~0.76 s after I leave
- `Python` · `MQTT` · `SQLite` · `YOLOv8n` · `Claude` · built with Pyotr Sysak

**Punch Force** *(in progress)*
- Estimates punch speed and mechanics from 120 fps side-view video using MediaPipe Pose
- Cleans the wrist track, auto-detects punch peaks, and extracts per-punch features (peak speed, snap, elbow angle, hip/shoulder rotation)
- Next: a force model trained on IMU-labeled impacts
- `Python` · `MediaPipe` · `OpenCV`

**Coach AI** — iOS accountability coach
- Native SwiftUI app where a Claude-powered coach turns your goals into plans, habits, and tasks, nudges you, and shields distracting apps via Apple Screen Time
- ~32k lines of Swift on an 851-line Firebase backend that keeps the model key server-side, caps AI spend per user, and gates every call on a RevenueCat subscription
- Built and submitted to the App Store, with my brother
- `Swift/SwiftUI` · `Firebase` · `Claude` · `RevenueCat` · `Screen Time`

**AVR Speed-Trap**
- Bare-metal embedded build on an ATmega328P: an ultrasonic rangefinder clocks a passing object's speed in mm/s
- A rotary encoder sets a threshold saved to EEPROM; the device drives a servo gauge, buzzer, RGB LED, and LCD, and transmits readings over serial to a second unit
- Three hardware timers run in parallel (buzzer, rangefinder/stopwatch, servo PWM), fully interrupt-driven
- `AVR C` · `avr-gcc`

**IoT Sensor Board**
- Custom sensor board designed in KiCad: an ESP32-S3 module with light, temperature, and vibration sensors, a button, and an LED
- ESP-IDF firmware reads the photoresistor and thermistor over the ADC with calibration, counts vibration-switch edges, and reacts to the button in real time
- `C` · `ESP-IDF` · `KiCad`

### Also building

**WrapClub** *(in progress)*
- A mobile app that gets Jewish college students to put on tefillin daily: a morning photo builds a streak (Shabbat and holidays don't break it), with leaderboards by school and community
- `React Native (Expo)` · `Supabase`

**Pilly** *(in progress)*
- An iOS supplement-reminder app that schedules doses around your wake, meal, and sleep times and sends actionable reminders
- `Swift/SwiftUI` · `SwiftData`

## Experience

- **Alif Semiconductor** — Post-Silicon Validation Intern (Summer 2026). Bare-metal C firmware validation on Arm Cortex-M55 silicon: unified fragmented per-chip peripheral test code into one framework, characterized peripherals across voltage and temperature up to 105 °C, and root-caused a TrustZone scatter-file BusFault in `SystemInit()`. Arm Compiler 6, CMSIS, J-Link/JTAG, Python.
- **Anvara** — Software Engineer Intern. Built the Campaigns feature end to end (data model, API, and UI) for a sports-sponsorship marketplace, plus work on brand-to-opportunity recommendation scoring. React, TypeScript, GraphQL.
- **Nextware Technologies** — Software Engineer Intern. Front-end work on a wildfire-detection web portal (JavaScript/jQuery on a PHP backend).

## What I like building

- Software that runs close to the hardware
- Systems where vision, sensors, and the real world have to line up
- Fast, honest tools I'll actually use
- AI built from the bottom of the stack

## Links

[LinkedIn](https://www.linkedin.com/in/ryanekhalili/) · rekhalil@usc.edu
