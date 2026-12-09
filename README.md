# Hi, I'm Anjali Komaranchath 👋

I'm a student building software for **robots that move, see and decide**. I'm looking for a
**Summer 2027 software engineering internship in robotics**, with computer vision as a
second interest.

Each project below runs on a laptop with no hardware, has tests and CI, and includes a
write-up of the design decisions, what I measured and what I'd do next.

## Projects

| | Project | What it shows |
|---|---|---|
| <img src="media/patrol.gif" width="220"> | **[ROS 2 Patrol Robot](https://github.com/anjalirosie/ros2-patrol-robot)**<br>ROS 2 Jazzy package: lidar simulator node and a patrol node with reactive obstacle avoidance | ROS 2 topics, services, TF, QoS, launch files, colcon, integration tests, Docker |
| <img src="media/tracking.gif" width="220"> | **[PID vs MPC Path Tracking](https://github.com/anjalirosie/pid-vs-mpc-control)**<br>Linear time-varying MPC cuts tracking error 4x compared with a tuned PID on a car-like robot | Control theory, convex optimisation (cvxpy), vehicle models |
| <img src="media/particle_filter.gif" width="220"> | **[Particle Filter and EKF Localization](https://github.com/anjalirosie/robot-localization)**<br>Finding a robot from noisy landmarks, including from a completely unknown start | Probabilistic robotics, Bayes filters, vectorised numpy |
| <img src="media/rrt_star.gif" width="220"> | **[Path Planning: A\* and RRT\*](https://github.com/anjalirosie/path-planning)**<br>Search and sampling planners, plus a C++ A\* about 20x faster than Python | Algorithms, C++17, benchmarking |
| <img src="media/ur5_ik.gif" width="220"> | **[Robot Arm Kinematics](https://github.com/anjalirosie/robot-arm-kinematics)**<br>DH forward kinematics, Jacobians and damped least-squares IK for a UR5, with a C++/Eigen port at 0.08 ms per solve | Linear algebra, numerical methods, C++/Eigen |
| <img src="media/localization.gif" width="220"> | **[Camera Calibration and Marker Localization](https://github.com/anjalirosie/aruco-pose-estimation)**<br>3 mm camera localization from ArUco markers, measured against exact ground truth | Computer vision, OpenCV, PnP, experiment design |
| <img src="media/fridge_week.gif" width="220"> | **[Fridge Tracker](https://github.com/anjalirosie/fridge-tracker)**<br>Finds the food in fridge photos and warns you before it expires | PyTorch CNN, detection, multi-object tracking |
| <img src="media/session.gif" width="220"> | **[Posture Coach](https://github.com/anjalirosie/posture-coach)**<br>Webcam pose estimation that nudges you when you slouch, without nagging | MediaPipe, feature engineering, ML from scratch, product thinking |

## Tools

**Languages:** Python, C++17
**Robotics:** ROS 2 (rclpy, colcon, launch, TF), motion planning, state estimation, control, kinematics
**Vision and ML:** OpenCV, PyTorch, MediaPipe, numpy, SciPy, cvxpy
**Engineering:** Git, GitHub Actions CI, pytest, CMake, Docker, Linux

## Contact

🌐 [anjalirosie.github.io](https://anjalirosie.github.io) · 💼 [LinkedIn](https://www.linkedin.com/in/anjalikomaranchath) · ✉️ [anjalikomaranchath@gmail.com](mailto:anjalikomaranchath@gmail.com)
