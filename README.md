<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/hero-dark.svg?v=10"><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/hero-light.svg?v=10" width="100%" alt="Trịnh Nhựt Phát. Robotics and AI, HCMUTE, RAI Lab."></picture>

I am a Robotics &amp; AI student working on UAV navigation, SLAM and embedded Rust. <b>I am looking for a robotics internship</b> in Ho Chi Minh City: <a href="mailto:phatsuper14785@gmail.com">phatsuper14785@gmail.com</a>

<br>

<h2>Projects</h2>

<h3><a href="https://github.com/David-Trinh-05/drone-clearance-slam">Drone Clearance SLAM</a></h3>
<p>Maps a warehouse with LiDAR, plans in 3D and flies the inspection mission.<br>
<b>7/7</b> waypoints in both SITL trials<br>
<sub>ROS 2 · FAST-LIO2 · PX4</sub></p>

<p align="center">
<a href="https://github.com/David-Trinh-05/drone-clearance-slam"><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/replay.gif?v=10" width="560" alt="Replay of a simulated drone flying its inspection route over the LiDAR map"></a><br><br>
<sub>Recorded PX4 SITL flight over the reconstructed LiDAR map</sub>
</p>

<h3><a href="https://github.com/David-Trinh-05/perchpilot">PerchPilot</a></h3>
<p>A quadrotor learns to perch on a tilted plate riding a moving cart.<br>
<b>0.11 ms</b> inference p95, simulation<br>
<sub>PPO · PX4 · Rust</sub></p>

<p align="center">
<a href="https://github.com/David-Trinh-05/perchpilot"><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/perch.gif?v=10" width="560" alt="Replay of a simulated quadrotor perching on a tilted plate on a moving cart, resting, then departing"></a><br><br>
<sub>PX4 SITL perch and departure, redrawn from simulation logs at 0.4× speed</sub>
</p>

<h3><a href="https://github.com/David-Trinh-05/QDrone_Control">QDrone Control</a></h3>
<p>Quanser QDrone flight-control code with optical-flow assist and Kalman height.<br>
<b>Real hardware:</b> runs on a Quanser QDrone in the lab<br>
<sub>MATLAB · Simulink · C</sub></p>

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/height-dark.svg?v=10"><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/height-light.svg?v=10" width="100%" alt="Barometric height log from the QDrone: filtering cuts sample-to-sample standard deviation from 0.46 m to 0.04 m"></picture>

<p align="center"><sub>Barometric height on the QDrone: filtering cuts sample-to-sample noise from 0.46 m to 0.04 m, but not the slow drift</sub></p>

<h3><a href="https://github.com/David-Trinh-05/diffdodge-rgb">DiffDodge-RGB</a></h3>
<p>Obstacle avoidance at 3 m/s from one RGB camera, trained through a differentiable simulator.<br>
<b>25/60</b> sealed SITL worlds cleared, against 40/60 with perfect depth<br>
<sub>PyTorch · Depth Anything V2 · PX4 SITL</sub></p>

<p align="center">
<a href="https://github.com/David-Trinh-05/diffdodge-rgb"><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/diffdodge.gif?v=11" width="560" alt="Top view of four simulated drones flying through the same obstacle field: two RGB policies reach the goal, follow-the-gap collides, the potential field climbs above the ceiling"></a><br><br>
<sub>One PX4 SITL test world, shown as an example: both RGB policies reach the goal, follow-the-gap (B2) collides, the potential field (B1) climbs above the 4 m ceiling</sub>
</p>

<p><sub>MORE</sub><br>
<a href="https://github.com/David-Trinh-05/aisleops-amr">AisleOps AMR</a> · <a href="https://github.com/David-Trinh-05/relocate-uav-slam">ReLocate</a> · <a href="https://github.com/David-Trinh-05/swarm-dashboard-cbf-rl">Swarm Dashboard</a> · <a href="https://github.com/David-Trinh-05/arctempo">ArcTempo</a> · <a href="https://github.com/David-Trinh-05/iot-edge-gateway">iot-edge-gateway</a></p>

<h2>Tech stack</h2>
<p><sub><b>LANGUAGES</b></sub><br>
<code><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/ic-rust.svg?v=11" width="14" height="14" align="absmiddle">&nbsp;Rust</code> <code><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/ic-python.svg?v=11" width="14" height="14" align="absmiddle">&nbsp;Python</code> <code><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/ic-cplusplus.svg?v=11" width="14" height="14" align="absmiddle">&nbsp;C++</code> <code><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/ic-c.svg?v=11" width="14" height="14" align="absmiddle">&nbsp;C</code><br>
<code><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/ic-typescript.svg?v=11" width="14" height="14" align="absmiddle">&nbsp;TypeScript</code> <code><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/ic-mathworks.svg?v=11" width="14" height="14" align="absmiddle">&nbsp;MATLAB</code></p>
<p><sub><b>ROBOTICS &amp; SIMULATION</b></sub><br>
<code><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/ic-ros.svg?v=11" width="14" height="14" align="absmiddle">&nbsp;ROS&nbsp;2</code> <code><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/ic-g-px4.svg?v=11" width="14" height="14" align="absmiddle">&nbsp;PX4</code> <code><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/ic-g-gazebo.svg?v=11" width="14" height="14" align="absmiddle">&nbsp;Gazebo</code><br>
<code><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/ic-g-nav2.svg?v=11" width="14" height="14" align="absmiddle">&nbsp;Nav2</code> <code><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/ic-g-mavlink.svg?v=11" width="14" height="14" align="absmiddle">&nbsp;MAVLink</code><br>
<code><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/ic-g-qgroundcontrol.svg?v=11" width="14" height="14" align="absmiddle">&nbsp;QGroundControl</code></p>
<p><sub><b>AI &amp; PERCEPTION</b></sub><br>
<code><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/ic-pytorch.svg?v=11" width="14" height="14" align="absmiddle">&nbsp;PyTorch</code> <code><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/ic-numpy.svg?v=11" width="14" height="14" align="absmiddle">&nbsp;NumPy</code> <code><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/ic-opencv.svg?v=11" width="14" height="14" align="absmiddle">&nbsp;OpenCV</code><br>
<code><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/ic-g-rl.svg?v=11" width="14" height="14" align="absmiddle">&nbsp;RL</code> <code><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/ic-g-kalmanekf.svg?v=11" width="14" height="14" align="absmiddle">&nbsp;Kalman&nbsp;/&nbsp;EKF</code></p>
<p><sub><b>SYSTEMS, DATA &amp; WEB</b></sub><br>
<code><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/ic-tokio.svg?v=11" width="14" height="14" align="absmiddle">&nbsp;Tokio</code> <code><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/ic-sqlite.svg?v=11" width="14" height="14" align="absmiddle">&nbsp;SQLite</code> <code><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/ic-mqtt.svg?v=11" width="14" height="14" align="absmiddle">&nbsp;MQTT</code><br>
<code><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/ic-eclipsemosquitto.svg?v=11" width="14" height="14" align="absmiddle">&nbsp;Mosquitto</code> <code><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/ic-fastapi.svg?v=11" width="14" height="14" align="absmiddle">&nbsp;FastAPI</code><br>
<code><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/ic-react.svg?v=11" width="14" height="14" align="absmiddle">&nbsp;React</code></p>
<p><sub><b>EMBEDDED &amp; HARDWARE</b></sub><br>
<code><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/ic-espressif.svg?v=11" width="14" height="14" align="absmiddle">&nbsp;ESP32</code> <code><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/ic-qt.svg?v=11" width="14" height="14" align="absmiddle">&nbsp;Qt&nbsp;6</code><br>
<code><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/ic-g-quanserqdrone.svg?v=11" width="14" height="14" align="absmiddle">&nbsp;Quanser&nbsp;QDrone</code> <code><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/ic-g-lora.svg?v=11" width="14" height="14" align="absmiddle">&nbsp;LoRa</code><br>
<code><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/ic-g-uartcrc.svg?v=11" width="14" height="14" align="absmiddle">&nbsp;UART/CRC</code></p>
<p><sub><b>TOOLING</b></sub><br>
<code><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/ic-linux.svg?v=11" width="14" height="14" align="absmiddle">&nbsp;Linux</code> <code><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/ic-ubuntu.svg?v=11" width="14" height="14" align="absmiddle">&nbsp;Ubuntu</code> <code><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/ic-git.svg?v=11" width="14" height="14" align="absmiddle">&nbsp;Git</code><br>
<code><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/ic-githubactions.svg?v=11" width="14" height="14" align="absmiddle">&nbsp;GitHub&nbsp;Actions</code> <code><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/ic-cmake.svg?v=11" width="14" height="14" align="absmiddle">&nbsp;CMake</code></p>
