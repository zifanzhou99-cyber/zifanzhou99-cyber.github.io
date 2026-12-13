---
layout: page
title: Autonomous Mobile Robot Navigation
description: LiDAR-based SLAM, autonomous navigation, path planning, and obstacle avoidance in industrial environments.
video: assets/img/projects/slam.mp4
importance: 6
category: research
selected: true
---

## 🤖 Project Overview

This project investigates autonomous mobile robot navigation in complex industrial environments, integrating simultaneous localization and mapping (SLAM), environmental perception, path planning, and obstacle avoidance.

Using a Jackal mobile robot in a simulated industrial environment, the system enables autonomous navigation between designated locations, including assembly lines, packaging areas, and parking lots.

The project explores both 2D and 3D LiDAR-based mapping approaches and integrates global and local planning algorithms to improve navigation performance in cluttered environments.

## 🛠️ Key Features

- 2D LiDAR-based SLAM using Gmapping and particle filter-based localization.
- 3D LiDAR-based SLAM using A-LOAM for environmental reconstruction.
- Point cloud processing and height-based filtering for occupancy grid map generation.
- Global path planning using Dijkstra, with comparative evaluation against A*.
- Local trajectory planning and obstacle avoidance using the Timed Elastic Band (TEB) algorithm.
- Global and local costmap optimization for navigation in narrow spaces.
- Restricted-area management and autonomous multi-destination navigation.
- Trajectory accuracy evaluation using EVO.

## 🎬 System Demonstration

<video width="100%" controls muted playsinline preload="metadata">
  <source src="{{ '/assets/img/projects/mobile-navigation.mp4' | relative_url }}" type="video/mp4">
</video>

## 📊 Experimental Evaluation

The project compares 2D and 3D LiDAR-based SLAM approaches in a simulated industrial environment.

Compared with 2D SLAM, the 3D SLAM approach with point cloud filtering reduces the absolute trajectory error by approximately 50% in the evaluated scenario.

The navigation system was further evaluated under different obstacle configurations, with particular attention to localization drift, narrow passages, wall proximity, and restricted areas.

## 💻 Technologies

ROS · Gazebo · RViz · LiDAR · SLAM · Gmapping · A-LOAM · Point Cloud Processing · Dijkstra · A* · TEB · AMCL · EVO

## 🎓 Project Background

ME5413 Final Group Project, National University of Singapore (NUS), 2023.

## 🔗 Source Code

[GitHub Repository](https://github.com/zzf-zzf/mobile_final_group12)
