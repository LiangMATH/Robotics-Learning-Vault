# Robotics Learning Path

## Overview
This repository provides a structured learning path for robotics, drawing inspiration from top university curricula (for example MIT 6.141 Robotics: Science and Systems). Robotics is interdisciplinary and combines mechanical design, control theory, computer vision, artificial intelligence and systems engineering. This path divides the subject into core domains including kinematics and dynamics, motion planning and control, perception and sensing, localization and mapping, manipulation, and systems integration.

## Core Domains and Topics
1. **Kinematics and dynamics**
   - Coordinate frames, rotation and translation matrices, Denavit–Hartenberg parameters.
   - Forward and inverse kinematics for manipulators and mobile robots.
   - Dynamics: Newton–Euler and Lagrangian methods, inertia, friction, actuator models, differential drive.
   - Trajectory generation and control (PID, feedforward, adaptive control).

2. **Motion planning and control**
   - Search and planning algorithms: Dijkstra, A*, D*, Rapidly exploring Random Trees (RRT), Probabilistic Roadmaps.
   - Optimal control and model predictive control.
   - Trajectory optimisation (time optimal, energy optimal).
   - Hybrid automata and state machines for behaviour sequencing.

3. **Perception, localization and mapping**
   - Sensors: wheel encoders, IMUs, GPS, LiDAR, cameras, sonar.
   - State estimation: extended Kalman filter, unscented Kalman filter, particle filters.
   - Simultaneous localisation and mapping (SLAM): occupancy grid mapping, graph‑SLAM, loop closure.
   - 3D reconstruction and point cloud processing.
   - Computer vision: feature detection, visual odometry, object recognition.

4. **Manipulation and grasping**
   - Rigid body dynamics, Jacobians, singularities, force and torque control.
   - Manipulator design and path planning in configuration space.
   - Grasp planning: friction cones, grasp quality metrics.
   - Compliant control and impedance or admittance control.

5. **Systems engineering and integration**
   - Robot architectures (Sense–Plan–Act, behaviour‑based).
   - ROS middleware, node communication, RViz visualisation, Gazebo simulation.
   - Software engineering practices: modular design, testing and version control.
   - Hardware interfacing, real‑time constraints and safety.

## Learning strategies
- **Theory and implementation:** After studying each concept, implement algorithms in a simulation environment (ROS + Gazebo, MATLAB/Simulink or Python frameworks). Begin with kinematics and control for simple mobile robots then progress to planning, SLAM and manipulation.
- **Hands‑on projects:** Build small robots (line follower, two‑wheel differential drive) and integrate sensors and microcontrollers (Arduino, Raspberry Pi). Use 3D printing and open source hardware kits.
- **Stay updated:** Follow robotics conferences (ICRA, IROS, Robotics Science and Systems), subscribe to robotics‑world newsletter and arXiv `cs.RO` email alerts.
- **Read papers:** Use S. Keshav’s three‑pass method for reading research papers to understand contributions and evaluate experiments. Summarise key insights in your notes and link them to related topics.
- **Obsidian note‑taking:** Use this repository as a vault; create notes for each algorithm and link across concepts (for example kinematics to control and linear algebra). Use tags for sensors, algorithms and projects. Maintain a log of experiments and code snippets.

## Directory structure
- `README.md` – this file.
- `links.md` – recommended textbooks, courses, simulation tools, communities and research resources.
- `projects.md` – suggested practical projects and mini‑labs.
- Additional folders can be added for notes or code (avoid storing large binary files). Place PDFs in a separate `resources` directory if needed.
