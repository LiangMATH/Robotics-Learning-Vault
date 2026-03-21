# Practical Projects and Mini-Labs

These projects are designed to apply theoretical knowledge and help you build a portfolio. Start in simulation and move to hardware when comfortable.

## 1. Mobile Robot Navigation
Develop a 2D path planner for a differential-drive robot:
- Implement Dijkstra, A*, and D* Lite algorithms to navigate around obstacles on a grid map.
- Integrate an RRT or PRM planner for continuous environments.
- Use ROS Navigation stack or Python to simulate in Gazebo or a custom simulator.
- Extend the project by porting the planner to a TurtleBot or a self-built robot and compare performance on hardware.

## 2. EKF-SLAM
Implement Simultaneous Localization and Mapping using an Extended Kalman Filter:
- Fuse wheel odometry and range-bearing measurements from LiDAR or ultrasonic sensors.
- Represent landmarks using an occupancy grid or landmark map and update using the EKF equations.
- Evaluate performance on simulated data sets (e.g. Robotics Data Set Repository) and then collect your own data with a sensor suite.
- Compare EKF with Particle Filter SLAM and pose graph methods.

## 3. Manipulator Kinematics and Control
Build or simulate a simple robotic arm (e.g. 3-DOF):
- Derive forward and inverse kinematics using Denavit–Hartenberg parameters.
- Compute the Jacobian and implement resolved-rate motion control for end-effector velocity tracking.
- Use MoveIt in ROS or the MATLAB Robotics Toolbox for trajectory planning.
- Extend to force/torque control and grasp execution.

## 4. Reinforcement Learning for Locomotion
Explore reinforcement learning for robotic control:
- Use simulation environments such as PyBullet, MuJoCo, or Gazebo to train a quadruped or humanoid to walk or perform a task.
- Implement and compare algorithms such as DDPG, Proximal Policy Optimization (PPO) and Soft Actor-Critic (SAC).
- Investigate sim-to-real transfer by deploying trained policies on a physical robot.

## 5. Vision-Based Object Tracking
Integrate computer vision with robotic control:
- Use OpenCV to detect and track colored objects or AR markers.
- Implement visual servoing to move a camera or end-effector to follow the target.
- Extend to 3D pose estimation using stereo vision or depth cameras.

Feel free to adapt these projects based on available resources and interests. Document your design decisions, experimental results and lessons learned in your Obsidian vault.
