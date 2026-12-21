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

## Currently

- **GPT-2 Inference Engine in CUDA**: a GPT-2 inference engine written from scratch in C and CUDA, with hand-written kernels for the core transformer operations (shared-memory tiled matmul, GELU, softmax, LayerNorm, attention), each validated against a CPU reference. INT8 weight quantization, KV caching, and a containerized API on Kubernetes are on the roadmap. I'm building it on a Pascal GPU to learn the GPU stack from the ground up rather than from a framework.

## Projects

**Did I Forget It?** · [demo](https://www.youtube.com/shorts/5BZGwjae34A)
ESP32-S3 cameras plus a vision/LLM pipeline that texts you a photo of what you left behind the moment you walk out the door. I built the entire server side: a Flask ingest pipeline with a background YOLO worker and backpressure, Claude-vision item detection that diffs each surface against a calibrated empty-frame photo, a rules engine, phone-geofence departure detection, and a Telegram bot you can ask "where are my keys?" from anywhere. About 97% of frames are filtered on-device, and the median forgotten-item alert lands ~0.76 s after I leave home. Python, MQTT, SQLite, YOLOv8n, Claude. EE 250L final project, with Pyotr Sysak.

**Computer-Vision Laser Tracking System**
A camera and laser rig that automatically tracks a target and aims a laser at it in real time. The camera and laser are physically offset, so where the target appears in the frame doesn't map cleanly to a servo angle, and the error changes with distance. I trained a linear-regression model on calibration data mapping the target's position and apparent size to pan/tilt commands, which handles both the offset and the varying distance from measured data. Python, OpenCV, scikit-learn, Arduino, PCA9685 servo driver. EE 105 final-project challenge.

**Coach AI** — iOS accountability coach
A native SwiftUI app where a Claude-powered coach turns your goals into plans, habits, and tasks, nudges you, and uses Apple Screen Time to shield distracting apps once you pass a limit. About 32k lines of Swift on an 851-line Firebase backend that keeps the model key server-side, caps AI spend per user, and gates every call on a RevenueCat subscription. Built and submitted to the App Store, with my brother.

**EE 202L Notch-Filter Guitar** — "The Corrupted Chord"
An active twin-T notch filter that strips the 196 Hz open-G fundamental out of a cigar-box guitar's pickup signal. Simulated in LTspice (~40 dB rejection at the notch), laid out and routed on a 4-layer KiCad board, hand-assembled with a solder-paste stencil and hot-plate reflow, and built into a guitar. LM324 op-amp with a TC7660 charge pump off a 9 V battery. With Josh Rodriguez.

**Punch Force** — punch analysis from video
Estimates punch speed and mechanics from 120 fps side-view iPhone video using MediaPipe Pose: it cleans the wrist track, auto-detects punch peaks, and extracts per-punch features like peak speed, snap, elbow angle, and hip/shoulder rotation. Python, MediaPipe, OpenCV, NumPy.

**AVR Speed-Trap** — EE 109 final project
A bare-metal embedded build on an ATmega328P: an ultrasonic rangefinder clocks a passing object's speed in mm/s, a rotary encoder sets a threshold saved to EEPROM, and the device drives a servo gauge, a buzzer, an RGB LED, and an LCD while transmitting readings over serial to a second unit. Three hardware timers run in parallel (buzzer, rangefinder/stopwatch, servo PWM) and the whole thing is interrupt-driven. AVR C, avr-gcc.

**IoT Sensor Board** — EE 250L
A custom sensor board I designed in KiCad (ESP32-S3 module with light, temperature, and vibration sensors, a button, and an LED) with ESP-IDF firmware that reads the photoresistor and thermistor over the ADC with calibration, counts vibration-switch edges, and reacts to the button in real time. C, ESP-IDF, KiCad.

## Experience

- **Alif Semiconductor** — Post-Silicon Validation Intern (Summer 2026). Bare-metal C firmware validation on Arm Cortex-M55 silicon: unified fragmented per-chip peripheral test code into one framework (UART, SPI, I2C, I3C, SD, MIPI), characterized peripherals across voltage and temperature up to 105 °C to find failure thresholds, and root-caused a TrustZone scatter-file BusFault in `SystemInit()`. Arm Compiler 6, CMSIS, J-Link/JTAG, Python.
- **Anvara** — Software Engineer Intern. Built the Campaigns feature end to end (data model, API, and UI) for a sports-sponsorship marketplace, and worked on the brand-to-opportunity recommendation scoring. React, TypeScript, GraphQL.
- **Nextware Technologies** — Software Engineer Intern. Front-end work on a wildfire-detection web portal (JavaScript/jQuery on a PHP backend).

## What I like building

- Software that runs close to the hardware
- Systems where vision, sensors, and the real world have to line up
- Fast, honest tools I'll actually use
- AI built from the bottom of the stack

## Links

[LinkedIn](https://www.linkedin.com/in/ryanekhalili/) · rekhalil@usc.edu
