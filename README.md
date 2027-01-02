<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/hero-dark.svg?v=10"><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/hero-light.svg?v=10" width="100%" alt="Trịnh Nhựt Phát. Robotics and AI, HCMUTE, RAI Lab."></picture>

**Robotics & AI student at HCMUTE** · SLAM and state estimation

I build **robotics software for SLAM and state estimation** in C++, Python and ROS 2. I study when a drone should trust a loop closure, how a camera recovers its pose and when a mobile robot should stop.

[CV · 1 page](https://github.com/David-Trinh-05/David-Trinh-05/blob/main/docs/Trinh-Nhut-Phat-CV.pdf) · [Portfolio · 9 pages](https://github.com/David-Trinh-05/David-Trinh-05/blob/main/docs/Trinh-Nhut-Phat-Portfolio.pdf) · [Email](mailto:phatsuper14785@gmail.com)

## SLAM and localization

[LiDAR mapping](https://github.com/David-Trinh-05/drone-clearance-slam) · [Visual relocalization](https://github.com/David-Trinh-05/relocate-uav-slam) · [AMR recovery](https://github.com/David-Trinh-05/aisleops-amr)

### [Drone Clearance SLAM](https://github.com/David-Trinh-05/drone-clearance-slam)

I integrated FAST-LIO2 with a 4-DoF pose graph and point-to-plane ICP. The graph corrects the global map while the local planner stays in the odometry frame. The simulated drone reached **7/7 waypoints** in both PX4 trials.

<p align="center">
  <a href="https://github.com/David-Trinh-05/drone-clearance-slam/blob/main/media/warehouse-replay.mp4"><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/replay.gif?v=10" width="560" alt="Simulated PX4 flight over a reconstructed warehouse map"></a>
</p>

**[Optimizing a ROS 2 pose graph](https://github.com/David-Trinh-05/drone-clearance-slam/tree/main/results/ros2/performance/)** I built a C++17 GTSAM backend and parallelized LiDAR verification. Across 45 replay scenarios, iSAM2 cut P95 service latency on loop insertions from **25.64 to 8.29 ms**. Frames without an insertion cost 0.38 ms more at P95. Both solvers matched all 8,163 loop decisions. [Run the Jazzy demo](https://github.com/David-Trinh-05/drone-clearance-slam/tree/main/ros2) · [Latency and memory](https://github.com/David-Trinh-05/drone-clearance-slam/blob/main/media/performance.png)

**[Can a drone verify loops sooner?](https://github.com/David-Trinh-05/drone-clearance-slam/tree/main/results/ros2/early/)** I measured [where the delay came from](https://github.com/David-Trinh-05/drone-clearance-slam/tree/main/results/ros2/latency/) and released proposals early when the last vote could no longer change the verdict. On 195 shared SBS 01 pairs, P95 fell from **3.22 to 2.26 s**. With simulated height drift, the graph kept all 12 insertions and position RMSE rose by 0.41 mm.

**[Can a drone correct height drift sooner?](https://github.com/David-Trinh-05/drone-clearance-slam/blob/main/docs/adaptive.md)** I combined two LiDAR height estimates in a GTSAM pose graph. With 50 cm of synthetic upward drift on a held-out NTU VIRAL flight, the first vertical correction came **29 seconds earlier** and 3D position RMSE fell from **10.51 to 10.18 cm**. A fixed 13 cm threshold gave the same result on that flight. [Compare five flights](https://github.com/David-Trinh-05/drone-clearance-slam/blob/main/media/adaptive.png) · [Reproduce 360 trials](https://github.com/David-Trinh-05/drone-clearance-slam/tree/main/results/slam/adaptive/)

<details>
<summary>More experiments on loop verification, graph optimization, trajectory evaluation and planning</summary>

**[Catching a bad height correction with LiDAR](https://github.com/David-Trinh-05/drone-clearance-slam/blob/main/docs/height.md)** I used LiDAR points excluded from ICP to reject two biased loop closures on nya_01. I froze the rule before testing sbs_02, where it rejected four more corrections and restored position RMSE from **12.39 to 7.28 cm**. With 50 cm of injected upward drift on sbs_02, RMSE fell from **13.87 to 9.06 cm** versus horizontal checks alone. [Compare four flights](https://github.com/David-Trinh-05/drone-clearance-slam/blob/main/media/height.png) · [Replay the experiment](https://github.com/David-Trinh-05/drone-clearance-slam/tree/main/results/slam/height/)

**[Can a drone correct its position earlier?](https://github.com/David-Trinh-05/drone-clearance-slam/blob/main/docs/bounded.md)** I tested a loop closure rule on a held-out NTU VIRAL flight inside Nanyang Auditorium. With synthetic drift, the first correction came **89 seconds earlier** and position RMSE during replay fell from **14.56 to 11.98 cm**. I capped each correction at 5 cm per keyframe. The rule missed purely vertical drift. [Compare three flights](https://github.com/David-Trinh-05/drone-clearance-slam/blob/main/media/bounded.png) · [Replay the experiment](https://github.com/David-Trinh-05/drone-clearance-slam/tree/main/results/slam/bounded) · [Failure cases](https://github.com/David-Trinh-05/drone-clearance-slam/blob/main/docs/bounded.md#stress-tests-and-limits)

**[When two LiDAR loops agree on the wrong altitude](https://github.com/David-Trinh-05/drone-clearance-slam/blob/main/docs/observability.md)** I added full 4×4 information matrices to my C++ GTSAM solver and evaluated 484 verified matches. An altitude gate helped all three flights with synthetic vertical drift. On the original nya_01 recording, two extra loops raised position RMSE from **7.13 to 10.84 cm**. I isolated each loop and kept the gate experimental. [Compare the weights](https://github.com/David-Trinh-05/drone-clearance-slam/blob/main/media/observability.png) · [Reproduce the failure](https://github.com/David-Trinh-05/drone-clearance-slam/tree/main/results/slam/observability)

**[Can a 100 ms LiDAR sweep distort a drone trajectory?](https://github.com/David-Trinh-05/drone-clearance-slam/blob/main/docs/deskew.md)** I used per-point timestamps and interpolated FAST-LIO2 poses to correct for motion. Holding 267 loop pairs and ICP seeds fixed across two NTU VIRAL flights, I reduced position RMSE from **11.63 to 10.19 cm** and **16.65 to 12.34 cm**. Odometry alone still performed better on both. [Compare the flights](https://github.com/David-Trinh-05/drone-clearance-slam/blob/main/media/deskew.png) · [Replay two real scan pairs](https://github.com/David-Trinh-05/drone-clearance-slam/tree/main/results/slam/deskew)

**[When should a drone act on a loop closure?](https://github.com/David-Trinh-05/drone-clearance-slam/blob/main/docs/loop-activation.md)** I built a gate that waits for three compatible corrections. On NTU VIRAL eee_02 with synthetic drift, the first correction came after 261 seconds. Final trajectory RMSE improved from 10.26 to **7.55 cm** versus always accepting verified loops, but error on the poses emitted during replay rose from 11.11 to **13.61 cm**. [Compare the timelines](https://github.com/David-Trinh-05/drone-clearance-slam/blob/main/media/loop-activation.png) · [Replay the experiment](https://github.com/David-Trinh-05/drone-clearance-slam/tree/main/results/slam/activation)

**[Do closely spaced loops deserve less weight?](https://github.com/David-Trinh-05/drone-clearance-slam/blob/main/docs/loop-density.md)** I ran 592 GTSAM solves and eight odometry baselines on two flights. Reducing loop weight helped both. With a five-second window, local weighting fell just behind a uniform reduction with the same total weight. [Compare the controls](https://github.com/David-Trinh-05/drone-clearance-slam/blob/main/media/loop-density.png) · [Replay the graphs](https://github.com/David-Trinh-05/drone-clearance-slam/tree/main/results/slam/density)

**[Can LiDAR recognize a street in reverse?](https://github.com/David-Trinh-05/drone-clearance-slam/blob/main/docs/place-recognition.md)** My Scan Context implementation ranked a correct match first on **37/41 revisits** across KITTI 08 and 09, up from 19 with a radial histogram. Only 29 of 146 proposals above the cutoff were correct. [See why a false match scored higher](https://github.com/David-Trinh-05/drone-clearance-slam/blob/main/media/place-recognition.png).

**[When do loop closures help a drone?](https://github.com/David-Trinh-05/drone-clearance-slam/blob/main/docs/cross-dataset.md)** I connected LiDAR place recognition and ICP to my C++ GTSAM backend and tested the pipeline on five recordings. On NTU VIRAL eee_02, 142 of 149 measurable matches were within 8 m, yet position RMSE rose from **7.43 to 11.63 cm**. With injected drift, the same constraints reduced it from **15.84 to 12.04 cm**. [Compare both flights](https://github.com/David-Trinh-05/drone-clearance-slam/blob/main/media/cross-dataset.png) · [Replay the graph](https://github.com/David-Trinh-05/drone-clearance-slam/tree/main/results/slam/cross)

**[Can four scans verify a loop?](https://github.com/David-Trinh-05/drone-clearance-slam/blob/main/docs/temporal-verification.md)** I added temporal voting and SE(3) checks to my [geometric verifier](https://github.com/David-Trinh-05/drone-clearance-slam/blob/main/docs/geometric-verification.md). In a separate KITTI 00 stress test, inaccurate acceptances fell from 44 to 34 across nearby and forced distant queries.

**[When does a pose graph trust a bad loop?](https://github.com/David-Trinh-05/drone-clearance-slam/blob/main/docs/robust-transfer.md)** I compared four methods on five recordings from NTU VIRAL, KITTI, Newer College and TUM RGB-D. Across 32 injected 2 m faults on KITTI 06, switchable constraints cut mean trajectory RMSE from **1.38 m to 0.47 m** versus Gaussian weighting.

**[Does yaw calibration transfer to new routes?](https://github.com/David-Trinh-05/drone-clearance-slam/blob/main/docs/yaw-calibration.md)** A fixed yaw scale learned on KITTI 06 reduced worst-case RMSE on 05 from **3.06 m to 1.79 m** across 32 injected 2 m faults. Splitting the scale by turn rate slightly increased mean error on both 05 and 07.

**[When do fixed loops help?](https://github.com/David-Trinh-05/drone-clearance-slam/blob/main/docs/solver-study.md)** I implemented a 4-DoF C++ factor for GTSAM and compared batch optimization, iSAM2 and SciPy. On `eee_02`, four loops raised RMSE from 7.37 to 9.18 cm on recorded odometry and cut it from 15.78 to 8.91 cm with injected drift.

**[Trajectory evaluation with evo](https://github.com/David-Trinh-05/drone-clearance-slam/blob/main/docs/upstream/README.md)** My proposed patch selected the same 2,537 pose pairs on the 5 m test for `eee_02` in 1.82 ms versus 17.93 ms (medians). All 150 unit tests passed locally. The [patch](https://github.com/David-Trinh-05/drone-clearance-slam/blob/main/docs/upstream/evo-path.patch) awaits human review before submission.

**[From a LiDAR map to a timed route](https://github.com/David-Trinh-05/drone-clearance-slam/blob/main/docs/retiming.md)** · I connected 3D A* to ArcTempo on a saved simulation map. A shelf blocked the direct crossing. The planner found a 12.02 m detour and produced a 33.90 s reference with a stop at the turn.

</details>

[C++ switch factor](https://github.com/David-Trinh-05/drone-clearance-slam/blob/main/slam/gtsam/switch_factor.hpp) · [4,136 solves](https://github.com/David-Trinh-05/drone-clearance-slam/tree/main/results/slam/robust) · [Innovation gate](https://github.com/David-Trinh-05/drone-clearance-slam/blob/main/docs/loop-stress.md) · [Individual loop effects](https://github.com/David-Trinh-05/drone-clearance-slam/blob/main/docs/loop-ablation.md) · [Reproduce](https://github.com/David-Trinh-05/drone-clearance-slam/blob/main/REPRODUCE.md)

### [ReLocate](https://github.com/David-Trinh-05/relocate-uav-slam) · Stereo relocalization

When two corridors look alike after a camera outage, ReLocate tracks both candidate poses until the evidence favors one. In nine held-out simulations, ReLocate and ORB-SLAM3 each returned six correct first poses. ReLocate recorded **three timeouts and no false poses**. ORB-SLAM3 returned three false poses.

<p align="center">
  <a href="https://github.com/David-Trinh-05/relocate-uav-slam/blob/main/demo/relocate.mp4"><img src="https://raw.githubusercontent.com/David-Trinh-05/relocate-uav-slam/main/demo/confirm.gif" width="560" alt="A delayed stereo cue distinguishes two similar corridors in a synthetic replay"></a>
</p>

**[Cross-flight transfer](https://github.com/David-Trinh-05/relocate-uav-slam/blob/main/docs/transfer.md)** · On ten EuRoC queries, spreading 96 map frames over a longer source flight increased correct first poses from **3 to 6** and introduced **one false pose**. All 3,423 processed frames across five conditions matched on repeat.

**[Profiling and concurrency](https://github.com/David-Trinh-05/relocate-uav-slam/blob/main/docs/parallel-replay.md)** · Four workers cut p95 processing time from 62.42 to 46.93 ms at higher CPU cost. With four competing processes, 226 of 227 frames missed the 50 ms budget.

[Three same-flight maps](https://github.com/David-Trinh-05/relocate-uav-slam/blob/main/docs/room1.md) · [C++ matcher](https://github.com/David-Trinh-05/relocate-uav-slam/blob/main/native/orb_match.cc) · [CPU contention test](https://github.com/David-Trinh-05/relocate-uav-slam/blob/main/docs/cpu-load.md) · [Paired comparison](https://github.com/David-Trinh-05/relocate-uav-slam/blob/main/docs/week6.md)

### [AisleOps AMR](https://github.com/David-Trinh-05/aisleops-amr) · ROS 2 and Nav2

I built a C++ monitor that checks 2D LiDAR scans against a warehouse map. After localization loss, three distinct scans must agree on a pose before the system resets AMCL and verifies the new estimate.

<p align="center">
  <a href="https://github.com/David-Trinh-05/aisleops-amr/blob/main/demo/recovery.mp4"><img src="https://raw.githubusercontent.com/David-Trinh-05/aisleops-amr/main/demo/recovery.gif" width="560" alt="Gazebo and RViz replay of a warehouse delivery and localization recovery"></a>
</p>

Across 30 paired Gazebo trials, recovery finished **11/12 recoverable trips** and waited for help in **12/12 ambiguous or repeated-fault cases**. I [investigated two unexpected startup holds](https://github.com/David-Trinh-05/aisleops-amr/blob/main/docs/startup.md) and fixed the mission’s misleading retry error.

**[ROS 2 runtime and shutdown](https://github.com/David-Trinh-05/aisleops-amr/blob/main/docs/runtime.md)** · I instrumented CPU, memory and callback duration, then tested three ways to stop Nav2. The collision monitor crashed in 6 of 16 original shutdowns and exited cleanly in all 16 managed attempts. One startup failed and one shutdown acknowledgement timed out.

[C++ architecture](https://github.com/David-Trinh-05/aisleops-amr/blob/main/docs/architecture.md) · [Docker deployment](https://github.com/David-Trinh-05/aisleops-amr/blob/main/docs/deployment.md) · [Benchmark](https://github.com/David-Trinh-05/aisleops-amr/blob/main/benchmarks/recovery/results/warehouse/report.md) · [Integration tests](https://github.com/David-Trinh-05/aisleops-amr/blob/main/.github/workflows/ros.yml)

## Motion planning

### [ArcTempo](https://github.com/David-Trinh-05/arctempo) · Rust and MuJoCo

I investigated why a simulated arm exceeded acceleration limits even when its planned trajectory passed every reference check. Estimating the load from static torque and adding 3% to motion time reduced overruns **from 28/42 to 0/42**. The planner refused another 12 cases at the gravity check. A larger sensor bias exposed the method’s limits in a separate test.

[Controller study and failure cases](https://github.com/David-Trinh-05/arctempo/blob/main/docs/motion.md) · [RRT-Connect and spline replay](https://github.com/David-Trinh-05/arctempo/blob/main/sim/obstacles.py) · [Rust S-curve](https://github.com/David-Trinh-05/arctempo/blob/main/src/scurve.rs)

## Robot learning

**[DiffDodge-RGB](https://github.com/David-Trinh-05/diffdodge-rgb/blob/main/docs/learning.md)** · On 98 paired PX4 simulations, calibrating monocular depth raised successful flights from **41 to 56**. Collisions fell from 56 to 24, while timeouts rose from 1 to 17. I also trained six smaller controllers with 87% fewer parameters. They completed 82–85 of 100 development worlds versus 87 for the teacher in a separate point-mass simulator.

**[PerchPilot](https://github.com/David-Trinh-05/perchpilot/blob/main/docs/replay/README.md)** · I checked 90 simulated perching trials. The Rust node passed 10/10 touch checks and completed 9/10 full cycles at 1.5 m/s. The failed trial held and rearmed but missed recovery.

[Flight records](https://github.com/David-Trinh-05/diffdodge-rgb/blob/main/results/replay/flights.jsonl) · [Replay the compact models](https://github.com/David-Trinh-05/diffdodge-rgb/blob/main/experiments/replay_student.py) · [PyTorch and Rust parity tests](https://github.com/David-Trinh-05/perchpilot/blob/main/rs/perch_core/tests/parity.rs)

## Hardware and team projects

As a student researcher at **RAI Lab, HCMUTE**, I have worked on robot kinematics, hardware communication and prototype testing since 2024.

- [**Quanser QDrone**](https://github.com/David-Trinh-05/QDrone_Control) · I analyzed barometer logs and found that filtering reduced short-term variation while slow drift persisted. [Measurements](https://github.com/David-Trinh-05/QDrone_Control/issues/2#issuecomment-7564507764) · [Validation protocol](https://github.com/David-Trinh-05/QDrone_Control/blob/main/docs/validation-review.md)
- [**AeroLink ground station**](https://github.com/David-Trinh-05/aerolink-ground-station) · I designed the team's C++/Qt interface for live position, attitude, battery level and flight mode.

## Related work

- **Sensor fusion** · [Target tracking EKF](https://github.com/David-Trinh-05/swarm-dashboard-cbf-rl/blob/master/target_fusion_ekf.py)
- **Systems** · [Rust UART framing](https://github.com/David-Trinh-05/telemetry-frame) · [IoT edge gateway](https://github.com/David-Trinh-05/iot-edge-gateway)

<details>
<summary>Technical stack</summary>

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

</details>
