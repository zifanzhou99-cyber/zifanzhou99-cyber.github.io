---
layout: page
title: CARLA-Twin
description: A large-scale digital twin platform for networked systems research and intelligent transportation.
video: assets/img/projects/carla.mp4
importance: 5
category: research
selected: false
---

## 🚗 Project Overview

CARLA-Twin is a large-scale digital twin research platform designed to investigate the interplay between communication networks, digital twin synchronization, and intelligent decision-making.

Built upon the CARLA autonomous driving simulator, the platform employs a dual-computer architecture in which two independent CARLA instances represent the physical world and its virtual twin, respectively.

Through real-time bidirectional communication, the twin world dynamically reconstructs the simulated physical environment, analyzes global information, and provides feedback to support physical-world decision-making.

The platform enables controlled and reproducible experiments for investigating how communication constraints affect the reliability, efficiency, and safety of digital twin-enabled applications.

## 🛠️ Key Features

- Dual-CARLA architecture representing physical and virtual environments.
- Real-time digital twin synchronization and dynamic object management.
- MQTT-based bidirectional communication and structured data exchange.
- Configurable network latency, packet loss, and sensor noise modeling.
- Closed-loop decision-making using global information from the twin world.
- Large-scale traffic simulation and performance evaluation.

## 📊 Experimental Results

Using digital twin-assisted city traffic management as a case study, the platform was evaluated under three communication scenarios:

- Without Digital Twin Assistance.
- Digital Twin with Ideal Communication.
- Digital Twin with Defective Communication.

Under ideal communication conditions, compared with the baseline without digital twin assistance:

- Approximately **95% reduction in vehicle collision frequency**.
- Approximately **2.8× average vehicle speed**.

The experiments further demonstrate how network latency and packet loss degrade digital twin-assisted decision-making, highlighting the importance of reliable and low-latency communication.

## 💻 Technologies

CARLA · Python · MQTT · Digital Twins · Network Simulation · Cyber-Physical Systems · Intelligent Transportation · Closed-Loop Decision-Making

## 📄 Related Publication

**CARLA-Twin: A Large-Scale Digital Twin Platform for Advanced Networking Research**

IEEE INFOCOM Workshop on Digital Twins over NextG Wireless Networks (DTWIN), London, United Kingdom, 2025.

[Read the Paper](https://sites.psu.edu/binli/files/2025/03/INFOCOM_workshop_Digital-Twin2025.pdf)
