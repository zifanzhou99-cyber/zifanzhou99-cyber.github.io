---
layout: page
title: GUARD-EYE
description: An AI-powered wearable system for real-time eye health monitoring and context-aware behavioral feedback.
video: assets/img/projects/guard-eye.mp4
importance: 7
category: research
selected: false
---

## 👓 Project Overview

GUARD-EYE is a context-aware wearable AI system designed to monitor digital eye strain risk factors and promote healthier visual habits through intelligent, real-time feedback.

The system integrates multimodal sensing, computer vision, edge intelligence, and large language models (LLMs) to continuously understand the user's visual environment, including viewing distance, ambient lighting, and digital screen usage.

Unlike conventional reminder systems that rely on fixed time intervals, GUARD-EYE provides adaptive and personalized feedback based on the user's environmental context and viewing behavior.

## 🛠️ Key Features

- Multimodal environmental sensing using wearable headset sensors.
- Real-time screen detection using YOLO-based computer vision.
- Depth-based viewing distance estimation.
- Ambient lighting and screen usage monitoring.
- Real-time eye strain risk estimation.
- Context-aware audiovisual reminders.
- LLM-generated personalized behavioral feedback.
- LLM-based user simulation for evaluating intervention strategies.

## 🎬 System Demonstration

<video width="100%" controls muted playsinline preload="metadata">
  <source src="{{ '/assets/img/projects/guard-eye.mp4' | relative_url }}" type="video/mp4">
</video>

## 📊 Experimental Evaluation

The project investigates different feedback strategies using an LLM-based user simulation framework.

Across three simulated user compliance profiles, contextual alerts reduced the average fatigue burden index from 6.74 to 5.12 on a 10-point scale compared with the no-alert baseline.

These preliminary simulation results demonstrate the potential of context-aware interventions and motivate further evaluation with human participants.

## 💻 Technologies

Wearable AI · Computer Vision · YOLO · Large Language Models · Multimodal Sensing · Edge AI · Human-Computer Interaction · Context-Aware Computing

## 📄 Related Publication

**GUARD-EYE: Guiding User Awareness with Real-time Detection for EYe health and Engagement**

Thomas Montemayor, Zifan Zhou, Haowei Li, Jianan Jiang, Xiaozhen Wang, and Bin Li.

ACM Workshop on Mobile Immersive Computing, Networking, and Systems (ImmerCom), 2026.

[Read the Paper](https://sites.psu.edu/binli/files/2026/12/ImmerCom2026.pdf) | [ACM Digital Library](https://doi.org/10.1145/3842656.3843834)
