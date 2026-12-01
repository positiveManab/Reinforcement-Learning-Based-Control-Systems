# Reinforcement Learning Based Control Systems

### Autonomous Navigation | Intelligent Robotics | Nonlinear Control

![Python](https://img.shields.io/badge/Python-3.11-blue)
![RL](https://img.shields.io/badge/Reinforcement-Learning-orange)
![Control](https://img.shields.io/badge/Control-Systems-green)
![Status](https://img.shields.io/badge/Research-Ongoing-purple)

## Overview

This repository presents a collection of reinforcement learning-based control systems developed to investigate intelligent decision-making, autonomous navigation and nonlinear system stabilization.

The research progresses from discrete state-action optimization using tabular Q-learning to deep reinforcement learning and continuous control applications.

## Research Projects

| Project | Methodology | Objective |
|---|---|---|
| Grid Path Planning | Q-Learning | Optimal navigation and obstacle avoidance |
| Robot Soccer | Deep Q-Network | Autonomous ball navigation and goal scoring |
| Inverted Pendulum | Reinforcement Learning | Swing-up and upright stabilization |

## Project 01 — Autonomous Grid Path Planning

An intelligent navigation system that learns a feasible and efficient path through an obstacle-filled environment.

### Key Features

- 15 × 15 discrete grid environment
- 35 randomly placed obstacles
- Tabular Q-learning
- Reward-based path optimization
- Obstacle avoidance
- Training and evaluation
- Animated path visualization

### Project Directory

[Explore Grid Path Planning](./01_Grid_Path_Planning)

## Project 02 — Intelligent Robot Soccer

A deep reinforcement learning-based autonomous robot that learns to approach a soccer ball, navigate it towards the goal and score.

### Key Features

- Deep Q-Network architecture
- Eight-dimensional state representation
- Four discrete control actions
- Random initial robot and ball positions
- Reward-based autonomous decision-making
- Real-time simulation and visualization

### Training Performance

| Parameter | Result |
|---|---:|
| Training Episodes | 5,000 |
| Successful Goals | 4,533 |
| Training Success Rate | 90.66% |
| Average Reward | 323.94 |
| Average Steps | 70.83 |
| Final Epsilon | 0.05 |

The reported training success rate includes epsilon-greedy exploration. Fully greedy evaluation has shown lower performance due to occasional repetitive action loops.

### Project Directory

[Explore Robot Soccer](./02_Robot_Soccer)

## Project 03 — Inverted Pendulum Control

A reinforcement learning-based nonlinear control system designed to swing up and stabilize an inverted pendulum around its upright equilibrium.

### Key Features

- Nonlinear system dynamics
- Reinforcement learning-based control
- Pendulum swing-up
- Upright stabilization
- Pretrained controller
- Real-time simulation
- Performance visualization

### Project Directory

[Explore Inverted Pendulum](./03_Inverted_Pendulum)

## Research Progression

Grid Path Planning → Robot Soccer → Inverted Pendulum → Risk-Sensitive Reinforcement Learning

The projects demonstrate the progression from discrete navigation problems to intelligent robotic decision-making and nonlinear control applications.

## Ongoing Research

Current research focuses on improving controller performance under stochastic disturbances using risk-sensitive reinforcement learning.

Planned extensions include:

- Exponentially distributed disturbances
- Disturbance rejection and recovery
- Mean and variance analysis
- Value at Risk (VaR)
- Conditional Value at Risk (CVaR)
- Risk-sensitive policy optimization
- Comparison of risk-neutral and risk-sensitive controllers

## Technologies

- Python
- NumPy
- Matplotlib
- Deep Reinforcement Learning
- Neural Networks
- Mathematical Modelling
- Control System Simulation
- Visual Studio Code

## Getting Started

Clone this repository and navigate to the required project directory.

Install the dependencies listed in the project's requirements.txt file.

Refer to the individual project README for training, pretrained model loading, simulation and evaluation instructions.

## Author

**Manab Mondal**

Electrical Engineering — Power System Engineering

National Institute of Technology Patna

## Research Interests

Reinforcement Learning, Intelligent Control Systems, Autonomous Robotics, Risk-Sensitive Optimization and Power System Engineering.

## Acknowledgement

This repository is developed for academic learning and research in reinforcement learning-based control systems.
