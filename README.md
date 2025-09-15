# 2DOF Haptic Manipulator

## Problem Statement
Control a 2-DOF haptic manipulator to follow desired joint trajectories using force feedback.

## Approach / Algorithm
- Use PID control with feedforward simulation
- Compute torque based on error between target and current joint positions
- Update joint angles iteratively to simulate control

## Implementation / Logic
- theta1, theta2: joint angles
- theta1_dot, theta2_dot: joint velocities
- torque1, torque2: control torques
- dt: time step for simulation
- Loop iterates over time, updating velocities and positions using control laws

## How to Run
- Compile with: `g++ main.cpp -o run`
- Run: `./run`
- Observe joint angles printed every 50 iterations

## Expected Results / Insights
- Console shows gradual convergence of joint angles to target values
- Can be extended for real hardware using sensor input and motor commands
