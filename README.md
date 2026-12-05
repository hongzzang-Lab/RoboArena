<h1 align="center">RoboArena</h1>

<p align="center">
  <strong>Bringing AI education to life through physical robotics games.</strong><br>
  An industry-collaborative educational game built around autonomous territory capture.
</p>

<p align="center">
  Kwangwoon University &nbsp;·&nbsp; Industry-Collaborative IC-PBL &nbsp;·&nbsp; 2026
</p>

<p align="center">
  <a href="#overview"><b>Project Overview</b></a> &nbsp;·&nbsp;
  <a href="#game-design"><b>Game Design</b></a> &nbsp;·&nbsp;
  <a href="#physical-arena"><b>Physical Arena</b></a> &nbsp;·&nbsp;
  <a href="assets/maps/arena_layout_en.svg"><b>Arena Map</b></a>
</p>

<p align="center">
  <img alt="Industry collaboration: IC-PBL" src="https://img.shields.io/badge/Industry%20Collaboration-IC--PBL-0969da?style=flat-square"/>
  <img alt="Platform: Physical robotics" src="https://img.shields.io/badge/Platform-Physical%20Robotics-238636?style=flat-square"/>
  <img alt="Domain: AI education" src="https://img.shields.io/badge/Domain-AI%20Education-8250df?style=flat-square"/>
  <img alt="Status: In development" src="https://img.shields.io/badge/Status-In%20Development-6e7781?style=flat-square"/>
</p>

---

## Overview

RoboArena is an educational robotics game being developed through industry collaboration. It is designed to introduce learners to computer vision, autonomous decision-making, and robot control through competitive territory capture on a physical playing field.

Two Quacky quadruped robots and two external cameras form the basis of the physical game. Each robot features eight servo motors and an ESP32-C3 controller with Wi-Fi connectivity. Simulation is used for development and preliminary validation.

> **Development status:** Work in progress. Physical gameplay integration and validation are ongoing. Source code is planned for public release after development and collaboration approval.

## Game Design

The objective is to capture and retain territories within the allotted game time while avoiding collisions with the opposing robot.

| Parameter | Specification |
| :--- | :--- |
| Robot platform | Quacky quadruped robots × 2 |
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
