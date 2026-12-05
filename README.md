<h1 align="center">RoboArena</h1>

<p align="center">
  <strong>A physical AI educational game for high school students.</strong><br>
  Developed through industry collaboration to teach AI and robotics through autonomous territory capture.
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

RoboArena is a physical AI learning game for high school students, where two Quacky quadruped robots compete for territory using camera-based vision.

> Under development. Open-source release planned after validation and collaboration approval.

## Game Design

The objective is to capture and retain territories within the allotted game time while avoiding collisions with the opposing robot.

<p align="center">
  <img src="assets/tables/game-specifications.svg" alt="Robot platform: Quacky quadruped robots × 2; Capture zones: 5; Capture duration: 3 seconds; Protection duration: 5 seconds; Minimum robot separation: 200 mm; Contested zones: First-arrival priority" width="560"/>
</p>

## Physical Arena

<p align="center">
  <img src="assets/maps/arena_layout_en.svg" alt="Physical arena reference map with four ArUco corner markers" width="480"/>
</p>

> English arena schematic showing camera placement, reference marker coordinates, and board dimensions. Gameplay zone markings are not included in this reference layout.

<p align="center">
  <img src="assets/tables/arena-specifications.svg" alt="Arena dimensions: 905 × 900 mm; Reference marker dictionary: ArUco DICT_4X4_50; Corner marker IDs: 0, 1, 2, 3; Marker size: 50 × 50 mm (black region); Marker card size: 70 × 70 mm" width="560"/>
</p>

[View arena map](assets/maps/arena_layout_en.svg)

## License

Original project code published in this repository is available under the [MIT License](LICENSE). Third-party code, dependencies, datasets and model weights retain their own licenses. The release of the implementation remains subject to validation and collaboration approval.
