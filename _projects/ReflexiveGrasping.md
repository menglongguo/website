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

The spherical design was developed to increase the sensing area compared to the earlier hemispherical sensor. In addition to estimating contact location and 3-axis forces, the sensor measures proximity in 3 directions at up to 200 Hz. This allows the fingers to react both before and after contact.

<img src="/website/assets/images/43Sphere1.JPG" alt="Spherical sensor prototype" width="650"/>
<img src="/website/assets/images/43Sphere3.jpg" alt="Spherical sensor development" width="650"/>

For more details on the design iterations and troubleshooting, see my [Fingertip Sensor project]({{ site.baseurl }}/projects/FingertipSensor/).

---
### Reflexive Grasping

The challenge we were trying to solve was the last centimeter of a grasp, where the object can move or become occluded by the fingers. Our system separates the planner (<1 Hz) from the reflex controller (>300 Hz).

The platform uses a 7 DOF arm and two cable-driven fingers (4 DOF each). The gripper weighs approximately 1.2 kg.

The proximity sensors allow the fingers to avoid obstacles and follow the object's contour. Once contact is made, the tactile sensors allow the controller to estimate the object's position and decide whether to pull it in, reposition the fingertips, or wrap around it.

[See the hardware and control diagrams (Figures 2–4)](https://arxiv.org/html/2209.11367v2).

Below is a demonstration of rapid re-grasping using contact information, slowed down to 1/8 of the actual speed.

<iframe width="560" height="315" src="https://www.youtube.com/embed/zCNUWmhFmEU" title="Rapid re-grasping" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

---
### Experimental Results

We tested the gripper by moving a cup along a grid while keeping the commanded grasp location fixed. The area over which the robot could successfully grasp the cup increased as reflexes were added.

| Controller | Successful grasp area |
| --- | ---: |
| Baseline | 11,250 mm² |
| Partial reflexes | 14,530 mm² |
| Full reflexes | 17,500 mm² |

The full controller increased the successful grasp area by 55.6%. [See Figure 6 in the paper](https://arxiv.org/html/2209.11367v2#S5).

In the autonomous shelf clearing experiment, the robot successfully picked and placed 106 of 117 objects (90.6%), averaging 7.1 seconds per successful pick-and-place. The bowl was the most challenging object (68% success). Vision was used to identify the initial target location, but not to correct the grasp in real time.

---
### Publications and Links

The full reflexive grasping paper is available below:

<iframe src="https://arxiv.org/pdf/2209.11367" title="Towards Robust Autonomous Grasping with Reflexes" width="100%" height="650" loading="lazy"></iframe>

[Open or download the paper (PDF)](https://arxiv.org/pdf/2209.11367)


- [Towards Robust Autonomous Grasping with Reflexes Using High-Bandwidth Sensing and Actuation (ICRA 2023)](https://arxiv.org/abs/2209.11367) — [PDF](https://arxiv.org/pdf/2209.11367)
- [Design of a Multimodal Fingertip Sensor for Dynamic Manipulation (ICRA 2023)](https://arxiv.org/abs/2209.11368) — [PDF](https://arxiv.org/pdf/2209.11368)
- [MIT News: Speedy robo-gripper reflexively organizes cluttered spaces](https://news.mit.edu/2023/speedy-robo-gripper-reflexively-organizes-spaces-0427)
- [Andrew SaLoutos's project page](https://andrewsaloutos.com/publications/)
