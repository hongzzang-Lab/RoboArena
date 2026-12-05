# RoboArena

![Status: In Development](https://img.shields.io/badge/Status-In%20Development-d29922)
![Domain: Educational Robotics](https://img.shields.io/badge/Domain-Educational%20Robotics-0969da)
![Project: IC-PBL](https://img.shields.io/badge/Project-IC--PBL-8250df)

#### Vision-based physical robotics game for interactive AI education.

**Real Robots · Real Arena · Autonomous Gameplay**

Kwangwoon University | Industry-Collaborative IC-PBL | 2026

## Overview

RoboArena is an educational robotics game being developed through industry collaboration. It is designed to introduce learners to computer vision, autonomous decision-making, and robot control through competitive territory capture on a physical playing field.

Two Duckbert walking robots and two external cameras form the basis of the physical game. Simulation is used for development and preliminary validation.

> **Development status:** Work in progress. Physical gameplay integration and validation are ongoing. Source code is planned for public release after development and collaboration approval.

## Game Design

The objective is to capture and retain territories within the allotted game time while avoiding collisions with the opposing robot.

| Parameter | Specification |
| :--- | :--- |
| Robot platform | Duckbert walking robots × 2 |
| Capture zones | 5 |
| Capture duration | 3 seconds |
| Protection duration | 5 seconds |
| Minimum robot separation | 200 mm |
| Contested zones | First-arrival priority |

## Physical Arena

<p align="center">
  <img src="assets/maps/arena_layout_en.svg" alt="Physical arena reference map with four ArUco corner markers" width="700"/>
</p>

> English arena schematic showing camera placement, reference marker coordinates, and board dimensions. Gameplay zone markings are not included in this reference layout.

| Parameter | Specification |
| :--- | :--- |
| Arena dimensions | 905 × 900 mm |
| Reference marker dictionary | ArUco DICT_4X4_50 |
| Corner marker IDs | 0, 1, 2, 3 |
| Marker size | 50 × 50 mm (black region) |
| Marker card size | 70 × 70 mm |

[View arena map](assets/maps/arena_layout_en.svg)
