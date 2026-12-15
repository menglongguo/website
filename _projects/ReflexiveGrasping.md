---
title: Robotic Grasping with High-Bandwidth Reflexes
year: Spring 21 - Spring 22
order: 107
type: research
---

Alongside my main research project (the Robotic Hand), I worked with Andrew SaLoutos, Hongmin Kim, and Elijah Stanger-Jones under Professor Sangbae Kim at MIT's [Biomimetic Robotics Lab](https://biomimetics.mit.edu/).
The motivation of the project was to use high-frequency sensing and actuation to make robotic grasping more robust in cluttered environments.
My work focused primarily on the design, manufacturing, training, and integration of the fingertip sensor.

Below is a real-time demonstration of autonomous decluttering. The reflexes operate without continuous visual feedback during the grasp.

<iframe width="560" height="315" src="https://www.youtube.com/embed/f8Coo02Jvdg?start=75" title="Autonomous decluttering" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

The work was published at ICRA 2023 after I graduated from MIT in Spring 2022 and started working at Intuitive Surgical. It was also featured in [MIT News](https://news.mit.edu/2023/speedy-robo-gripper-reflexively-organizes-spaces-0427).

---
### Fingertip Sensor Design

The goal was to develop a compact sensor that could sense the location of contact and the direction and magnitude of forces while surviving repeated collisions.
The sensor uses 8 pressure sensors embedded in polyurethane, with a trained neural network mapping the pressure distribution to contact location and 3-axis forces.
The final design also incorporates proximity sensing in 3 directions and samples the sensors at up to 200 Hz.

<img src="/website/assets/images/40Cover.JPG" alt="Fingertip sensor" width="650"/>

<img src="/website/assets/images/42PressureDist.JPG" alt="Pressure distribution used to estimate contact forces" width="650"/>

A large portion of my work was improving the manufacturing and training process to make the sensors more repeatable and reliable.
Below is the manufacturing process:

<img src="/website/assets/images/41ProcessFull.jpg" alt="Fingertip sensor manufacturing process" width="650"/>

The spherical design was developed to increase the sensing area compared to the earlier hemispherical sensor.

<img src="/website/assets/images/43Sphere1.JPG" alt="Spherical sensor prototype" width="650"/>
<img src="/website/assets/images/43Sphere3.jpg" alt="Spherical sensor development" width="650"/>

For more details on the design iterations and troubleshooting, see my [Fingertip Sensor project]({{ site.baseurl }}/projects/FingertipSensor.html).

Below is a demo of the finger maintaining a contact force of 3 newtons while following a moving object.

<iframe width="560" height="315" src="https://www.youtube.com/embed/j2KS7hLpRJE" title="Contact force following" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

---
### Reflexive Grasping

Instead of relying on vision to plan every motion of the gripper, we split the control into a high-level planner operating at less than 1 Hz and reflex controllers operating above 300 Hz.
The high-level planner brings the hand towards the object while the reflexes use local sensor information to adjust the grasp during the last centimeter.

Below is a demonstration of rapid re-grasping using contact information, slowed down to 1/8 of the actual speed.

<iframe width="560" height="315" src="https://www.youtube.com/embed/zCNUWmhFmEU" title="Rapid re-grasping" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

The reflexive controller increased the region of successful grasps by 55% compared to the baseline controller.
In the autonomous clutter clearing experiment, the system achieved over 90% success across 117 attempts using a simple vision-based planner and local reflexes.

The full supplementary video is shown below:

<iframe width="560" height="315" src="https://www.youtube.com/embed/f8Coo02Jvdg" title="ICRA 2023 supplementary video" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

---
### Publications and Links

- [Towards Robust Autonomous Grasping with Reflexes Using High-Bandwidth Sensing and Actuation (ICRA 2023)](https://arxiv.org/abs/2209.11367) — [PDF](https://arxiv.org/pdf/2209.11367)
- [Design of a Multimodal Fingertip Sensor for Dynamic Manipulation (ICRA 2023)](https://arxiv.org/abs/2209.11368) — [PDF](https://arxiv.org/pdf/2209.11368)
- [MIT News: Speedy robo-gripper reflexively organizes cluttered spaces](https://news.mit.edu/2023/speedy-robo-gripper-reflexively-organizes-spaces-0427)
- [Andrew SaLoutos's project page](https://andrewsaloutos.com/projects/planar-autonomous-reflexes/)
