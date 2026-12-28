# Baraa Lazkani

**Robotics, AI and computer vision.** Fifth-year Robotics and Intelligent Systems student at Manara University, Syria, graduating in July 2027. I work on learning-based control and navigation for mobile robots, computer vision and AI safety.

**[Portfolio](https://baraalazkani.github.io/)** · **[CV](https://baraalazkani.github.io/assets/Baraa-Lazkani-CV.pdf)** · [LinkedIn](https://www.linkedin.com/in/baraa-lazkani-0692363a3/) · [Email](mailto:lazkani.baraa.official@gmail.com)

## Research

**Certified Gain-Policy Learning with Switching-Stability Guarantees for Waypoint-Halt Control of Differential-Drive Mobile Robots**<br>
Sole author · *International Journal of Control, Automation, and Systems* · accepted October 2026 · [Code](https://github.com/BaraaLazkani/certified-gain-policy-ddwmr)<br>
Proves stability for any learned policy whose gains stay within set limits. In simulation, on unseen targets, the best learned policy had a median task error of 288, against 445 for the best fixed gains tested and 633 for the earlier neural-network method.

**Machine Learning and Tabular Foundation Models for Aerosol Optical Depth Estimation From Sentinel-2 L1C Imagery Over the Middle East: Within-Region Skill and the Spatial Generalization Gap**<br>
With Modar Ibrahim, equal contribution · *Earth and Space Science* (AGU) · published December 2026 · [Paper](https://doi.org/10.1029/2026EA005451) · [Code](https://github.com/DualMind-Lab/middle_east_AOD_estimation) · [Dataset](https://doi.org/10.57967/hf/11249)<br>
Compares ten models on 6,183 satellite images. The best was accurate at known stations, but every model's error rose 2–4 times at unseen ones.

## Projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/BaraaLazkani/external-camera-robot-navigation"><img src="assets/three-camera.gif" width="100%" alt="Simulated robot driving around boxes, tracked by external cameras"></a>
<br><b><a href="https://github.com/BaraaLazkani/external-camera-robot-navigation">Three-camera localization and navigation</a></b>
<br>External cameras guide a robot with no onboard position sensors. In simulation: 1.47 cm error, and 33 of 36 trials reached the goal.
<br><b>My part:</b> proposed the learned triangulation and did much of the control. Team of 3.
</td>
<td width="50%" valign="top">
<a href="https://github.com/BaraaLazkani/REAL-TIME-ROBOT-NAVIGATION-WITH-QR-BASED--LOCALIZATION-AND-LIDAR-OBSTACLE-MAPPING"><img src="assets/aruco.gif" width="100%" alt="Small wheeled robot driving across a tiled floor between printed markers"></a>
<br><b><a href="https://github.com/BaraaLazkani/REAL-TIME-ROBOT-NAVIGATION-WITH-QR-BASED--LOCALIZATION-AND-LIDAR-OBSTACLE-MAPPING">ArUco localization and LiDAR navigation</a></b>
<br>A real indoor robot that combines visual markers with an IMU and avoids obstacles with LiDAR.
<br><b>My part:</b> mainly vision and the Kalman filter. Team of 4.
</td>
</tr>
<tr>
<td valign="top">
<a href="https://github.com/BaraaLazkani/hooky-robot"><img src="assets/hooky.jpg" width="100%" alt="Puck detections on the air hockey table"></a>
<br><b><a href="https://github.com/BaraaLazkani/hooky-robot">Hooky Robot</a></b>
<br>An air hockey robot that detects the puck, predicts its path and moves a real gantry to hit it.
<br><b>My part:</b> Arduino motor firmware and vision code since 2026. Club team project.
</td>
<td valign="top">
<a href="https://github.com/BaraaLazkani/From_Mapping_to_Motion_An_Integrated_Approach_to_Autonomous_Path_Planning"><img src="assets/mapping.gif" width="100%" alt="Simulated robot mapping a kitchen while driving around the table"></a>
<br><b><a href="https://github.com/BaraaLazkani/From_Mapping_to_Motion_An_Integrated_Approach_to_Autonomous_Path_Planning">From Mapping to Motion</a></b>
<br>LiDAR mapping, global and local planning, coordinated by behavior trees in Webots.
<br><b>My part:</b> the Webots simulation and the planners other than DWA. Team of 3.
</td>
</tr>
<tr>
<td valign="top">
<a href="https://github.com/BaraaLazkani/birds-from-captions"><img src="assets/birds.jpg" width="100%" alt="Bird images generated from text captions"></a>
<br><b><a href="https://github.com/BaraaLazkani/birds-from-captions">Birds from Captions</a></b>
<br>A 55.6M-parameter text-to-image diffusion transformer, trained from scratch on one 8 GB laptop GPU.
<br><b>My part:</b> the model, its training pipeline and the comparison. Team of 2.
</td>
<td valign="top">
<a href="https://github.com/BaraaLazkani/RoboPegasus_Team_WRO2026_Future_Engineers"><img src="assets/wro-2026.gif" width="100%" alt="The 2026 competition robot driving laps around red and green pillars"></a>
<br><b><a href="https://github.com/BaraaLazkani/RoboPegasus_Team_WRO2026_Future_Engineers">RoboPegasus, WRO 2026</a></b>
<br>A self-driving car that remembers the pillar layout after its first lap. 1st place nationally.
<br><b>My part:</b> coach. It builds on the <a href="https://github.com/BaraaLazkani/RoboPegasus_Team_WRO2025">2025 robot</a> I competed with, and I suggested its dual PID control.
</td>
</tr>
</table>

Also: a [multilingual RAG kiosk](https://github.com/BaraaLazkani/multi-site-rag-chatbot) that answers by text and voice and cites its sources (individual project). [See all projects](https://baraalazkani.github.io/#projects).

## World Robot Olympiad, Future Engineers (Syria)

| Season | Role | Result |
|---|---|---|
| [2026](https://github.com/BaraaLazkani/RoboPegasus_Team_WRO2026_Future_Engineers) | Coach | **1st place**, with the highest score across all categories |
| [2025](https://github.com/BaraaLazkani/RoboPegasus_Team_WRO2025) | Competitor | **2nd place** |
| [2024](https://github.com/BaraaLazkani/Syrian-WRO-Competition-Scud-Storm-sumbission-) | Coach | **3rd place** |

## Tools

**Programming:** Python, C++, MATLAB<br>
**Robotics:** ROS 2, Gazebo, Webots, CoppeliaSim, Arduino<br>
**AI and vision:** PyTorch, OpenCV, YOLOv8<br>
**Other:** Linux, Git
