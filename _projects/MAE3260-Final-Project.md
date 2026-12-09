---
layout: project
title: MAE 3260 Final Group Work
description:
technologies: 
image: "/assets/images/Client_Report.png"
---


*Joseph Gavacs*

*Fall 2026*


---

#### [view PDF]({{ "/assets/images/final-gw.pdf" | relative_url }})

---

We studied pitch-attitude control of a fixed-wing general-aviation aircraft (Ryan Navion). We developed a nonlinear longitudinal aircraft model in MATLAB, determined the trim conditions for straight-and-level flight, and linearized the equations of motion. The linearized model was used to identify the short-period and phugoid modes and develop a state-space representation incorporating elevator and throttle inputs, wind disturbances, actuator dynamics, and sensor noise. Performance requirements were established based on response time, stability, disturbance rejection, and actuator limitations. Finally, a cascade PID controller was designed and evaluated using the nonlinear aircraft model. The controller satisfied the reported performance requirements and reduced the pitch-attitude RMS error in moderate turbulence from 3.1° to 0.14°.

---