<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/hero-dark.svg?v=8"><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/hero-light.svg?v=8" width="100%" alt="Trịnh Nhựt Phát — Robotics · Mobile robots & UAVs · Embedded Rust. RAI Lab, HCMUTE."></picture>

<p align="center"><samp>
<a href="mailto:phatsuper14785@gmail.com">phatsuper14785@gmail.com</a> · RAI Lab, HCMUTE · Ho Chi Minh City · <b>open to robotics internships</b>
</samp></p>

### <samp>01 · SELECTED MISSIONS</samp>

<a href="https://github.com/David-Trinh-05/perchpilot"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/perchpilot-dark.svg?v=6"><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/perchpilot-light.svg?v=6" width="100%" alt="PerchPilot: quadrotor perching on a 55–70° plate on a moving cart (SITL at 65°); Rust inference p95 0.11 ms"></picture></a>

<a href="https://github.com/David-Trinh-05/QDrone_Control"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/qdrone-dark.svg?v=8"><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/qdrone-light.svg?v=8" width="100%" alt="QDrone Control: flight-control code for the Quanser QDrone with optical-flow assist and Kalman height estimation"></picture></a>

<a href="https://github.com/David-Trinh-05/aisleops-amr"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/aisleops-dark.svg?v=6"><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/aisleops-light.svg?v=6" width="100%" alt="AisleOps AMR: ROS 2 warehouse robot, median AMCL XY RMSE 5.6 cm over 11 nominal runs, 11 of 12 relocation recoveries resumed"></picture></a>

<a href="https://github.com/David-Trinh-05/swarm-dashboard-cbf-rl"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/swarm-dark.svg?v=8"><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/swarm-light.svg?v=8" width="100%" alt="Swarm Dashboard: two simulated PX4 drones with a CBF safety filter; 2 of 2 SITL vehicles online, CBF-RL 5 of 5 point-mass scenarios versus 3 of 5 for the baseline, 329 offline tests pass"></picture></a>

<a href="https://github.com/David-Trinh-05/iot-edge-gateway"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/gateway-dark.svg?v=7"><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/gateway-light.svg?v=7" width="100%" alt="iot-edge-gateway: Rust MQTT edge gateway, 0 of 1,000 events lost through SIGKILL and broker outage, 0 duplicate stored records despite 11 to 32 redeliveries, outbox drain in 3.5 to 5.6 s"></picture></a>

<details><summary><samp>+ smaller Rust tools</samp></summary>

| Repo | What it proves |
|---|---|
| [mini-kv-store](https://github.com/David-Trinh-05/mini-kv-store) | Checksummed write-ahead log; survives SIGKILL mid-batch, compacts 20 KB of log to 148 B |
| [telemetry-ingest](https://github.com/David-Trinh-05/telemetry-ingest) | HTTP 503 under backpressure; drains all 2,112 admitted records in order on SIGTERM |
| [telemetry-frame](https://github.com/David-Trinh-05/telemetry-frame) | `no_std`, zero-dependency UART framing + CRC-16; builds for `thumbv6m-none-eabi` |
| [button-debounce](https://github.com/David-Trinh-05/button-debounce) | Non-blocking GPIO debounce state machine for bare-metal |
| [http-pulse](https://github.com/David-Trinh-05/http-pulse) | Bounded concurrent HTTP health checks for deploy pipelines |
| [telemetry-replay](https://github.com/David-Trinh-05/telemetry-replay) | Replays timestamped sensor logs at adjustable speed |

</details>

### <samp>02 · SYSTEMS MAP</samp>

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/systems-dark.svg?v=8"><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/systems-light.svg?v=8" width="100%" alt="Five layers I work across: learning (PPO, CBF-RL), robotics (ROS 2, Nav2, SLAM, EKF), flight stack (PX4, MAVLink, Gazebo), systems (Rust, Tokio, Axum, MQTT), bare metal (no_std, UART, CRC, GPIO)"></picture>

### <samp>03 · TECH STACK</samp>

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/stack-dark.svg?v=5"><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/stack-light.svg?v=5" width="100%" alt="Tech stack. Languages: Rust, Python, C++, C, TypeScript, MATLAB. Robotics and simulation: ROS 2, PX4, Gazebo, Nav2, MAVLink, QGroundControl. AI and perception: PyTorch, NumPy, OpenCV, reinforcement learning, Kalman/EKF. Systems, data and web: Tokio, SQLite, MQTT, Mosquitto, FastAPI, React. Embedded and hardware: ESP32, Qt 6, Quanser QDrone, LoRa, UART/CRC. Tooling: Linux, Ubuntu, Git, GitHub Actions, CMake."></picture>

### <samp>04 · OPERATING PRINCIPLES</samp>

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/principles-dark.svg?v=8"><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/principles-light.svg?v=8" width="100%" alt="Gate before you actuate. Measure against ground truth. Assume the crash. Port it, then prove parity."></picture>

### <samp>05 · FLIGHT LOG</samp>

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/flight-log-dark.svg?v=8"><img src="https://raw.githubusercontent.com/David-Trinh-05/David-Trinh-05/main/assets/flight-log-light.svg?v=8" width="100%" alt="Latest commits across my repositories and what comes next"></picture>

<p align="center"><sub><samp>simulate it · verify it · then fly it</samp></sub></p>
