---
layout: project
title: MAE 3260 Final Group Work: Exploring a System of Interest
description: 
technologies: [Systems]
image: "/assets/images/Client_Report.png"
---

---
#### MAE 3260 Final Group Work
---

We studied pitch-attitude control of a fixed-wing general-aviation aircraft (Ryan Navion). We built a nonlinear 3-degree-of-freedom longitudinal model in MATLAB, solved for straight-and-level trim, and linearized it numerically; the linear model matched the analytic stability-derivative model to within 0.1% and reproduced the known short-period (ωn = 3.57 rad/s, ζ = 0.70) and phugoid (period 29.5 s) modes. We then built a state-space model with elevator, throttle, gust-disturbance and sensor-noise inputs, using a Dryden turbulence model, an elevator servo with position and rate limits, and noisy attitude/rate sensors. From handling-quality standards and actuator limits we derived quantitative pitch-control requirements, and finally designed a PID controller and an LQR + Kalman filter (LQG) servo. Both controllers met every requirement when tested on the full nonlinear model in moderate turbulence, reducing pitch-attitude RMS error from 3.1° (open loop) to 0.14° and 0.08°, respectively.