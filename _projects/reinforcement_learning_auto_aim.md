---
layout: page
title: Reinforcement Learning for Auto Aim
description: 2026 - Early development
card_meta: "Fall 2026 · Early development"
card_description: "Exploring reinforcement learning for robotic target selection and shot timing."
img: assets/img/rl-auto-aim.gif
avoid_scaling: true
importance: 2
category: work-in-progress
related_publications: false
---

For my Deep Reinforcement Learning class, I'm Developing a RL model with CU Robotics to improve how our robot's autoaim performs.

We're testing between:

- Improved selection and fire timing, using the original balisitcs equation
- A full end to end pitch yaw calculation
- Residual RL which adds adjustments to the balisitics to account for system noise

We currently have created a similar enviornment as the ARC Robotics compeition since that is what we are competiting in.

Here is our current simulator in progress

{% include video.liquid path="assets/video/rl-auto-aim.mp4" class="img-fluid rounded d-block" controls=true loop=true %}
