# Project Procyon: Autonomous Spacecraft Orbit Maintenance around Europa

## Overview

Project Procyon is a space robotics mission concept developed as part of the **SHE ORBITS Space Exploration Summer School 2026**. The project focuses on designing an autonomous spacecraft system capable of maintaining a stable orbit around Europa, one of Jupiter's moons, despite gravitational disturbances caused by Jupiter.

The proposed system combines orbital dynamics, state estimation, autonomous decision-making and fuel-efficient manoeuvre planning to maintain orbital stability while reducing unnecessary fuel consumption.

## Problem Statement

A spacecraft orbiting Europa experiences gravitational disturbances from Jupiter. These perturbations can gradually change its orbital position and velocity, potentially causing it to deviate from its desired orbit.

Since continuous ground-based control is difficult due to communication delays, an autonomous system is needed to monitor orbital conditions, predict deviations and determine suitable correction manoeuvres.

## Project Objectives

- Develop an autonomous orbit-maintenance mission concept for a Europa orbiter.
- Study the influence of Jupiter's gravitational perturbations.
- Establish a mathematical framework for modelling spacecraft motion.
- Design a sensing and decision-making architecture.
- Propose a fuel-efficient strategy for orbital correction manoeuvres.

## Methodology

### 1. Orbital Dynamics Modelling

Studied Europa-centred orbital motion using the **Restricted Three-Body Problem (R3BP)** framework.

The model considers:
- Europa's gravitational influence.
- Jupiter's gravitational perturbation.
- Coriolis acceleration.
- Centripetal acceleration in the rotating reference frame.

### 2. Autonomous System Architecture

Proposed a closed-loop autonomous spacecraft architecture:

1. **Sense:** Collect measurements using an IMU, star tracker and optical navigation camera.
2. **Estimate:** Determine the spacecraft's position, velocity and attitude.
3. **Predict:** Estimate future orbital behaviour using the gravitational model.
4. **Decide:** Identify orbital deviations and determine whether correction is required.
5. **Act:** Execute the selected correction using spacecraft propulsion.
6. **Communicate:** Send telemetry and spacecraft health information to the ground station.

### 3. Fuel-Efficient Manoeuvre Planning

Proposed **Dynamic Programming** as an optimization approach for evaluating possible correction manoeuvres.

The objective is to minimize cumulative fuel consumption while keeping the spacecraft within predefined orbital safety limits.

Candidate correction manoeuvres are evaluated based on orbital deviation and fuel usage.

## Proposed System Architecture

```text
       Navigation Sensors
     (IMU, Star Tracker,
    Optical Navigation Camera)
               |
               v
       State Estimation
               |
               v
       Orbital Prediction
               |
               v
     Deviation Identification
               |
               v
      Dynamic Programming
       (Manoeuvre Planning)
               |
               v
      Propulsion and Control
               |
               v
       Updated Orbital State
               |
               v
       Continuous Monitoring
```

## Key Engineering Concepts

- Space Robotics and Autonomous Systems
- Orbital Mechanics
- Restricted Three-Body Problem (R3BP)
- Gravitational Perturbation Analysis
- Rotating Reference Frames
- State Estimation
- Dynamic Programming
- Trajectory Optimization
- Autonomous Guidance and Control

## Engineering Challenges Considered

- Gravitational disturbances caused by Jupiter.
- Limited spacecraft fuel and onboard resources.
- Communication delays between spacecraft and ground stations.
- Sensor uncertainty and navigation errors.
- Safe autonomous decision-making and fault monitoring.

## Project Outcomes

The project resulted in a proposed autonomous spacecraft mission architecture and an engineering framework for Europa-centred orbit maintenance. It provided an understanding of how orbital dynamics, sensing, prediction and optimization can be integrated into autonomous space systems.

## Future Scope

- Implement numerical orbital propagation using Python.
- Develop a computational model of the Europa-centred orbital environment.
- Implement and evaluate Dynamic Programming-based manoeuvre optimization.
- Compare orbital deviations and fuel requirements under different correction strategies.
- Extend the framework towards higher-fidelity simulation and hardware-in-the-loop validation.

## Programme

**SHE ORBITS – Space Exploration Summer School 2026**

**Project:** Project Procyon – Autonomous Robotic Orbit Maintenance for a Europa Orbiter

**Domain:** Space Robotics and On-Orbit Servicing

---

*Note: This repository documents the mission concept, proposed system architecture and engineering approach. Numerical simulation, optimization implementation and experimental validation are future development activities.*
