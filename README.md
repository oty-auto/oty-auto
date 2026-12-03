# Taeyoung Oh

I’m an Electronic Engineering senior at Tech University of Korea. I build and test embedded control systems that connect software, sensors, and actuators.

[K-City vehicle pretest video](https://github.com/oty-auto/nssur-autonomous-vehicle#k-city-vehicle-pretest) · [C++17 ROS 2 intersection follower](https://github.com/oty-auto/nssur-autonomous-vehicle/tree/main/cpp_ros2) · [Ubuntu build and integration test](https://github.com/oty-auto/nssur-autonomous-vehicle/actions/runs/46911367768) · [NSSUR path-delay investigation](https://github.com/oty-auto/nssur-autonomous-vehicle/blob/main/path-update-delay.md) · [Python reproduction](https://github.com/oty-auto/nssur-autonomous-vehicle/blob/main/path_update_replay.py)

## Selected engineering work

### Autonomous vehicle control · Team NSSUR project lead

- Led the student team’s electrical and software work. Integrated camera, LiDAR, GNSS and IMU in ROS 2 with Python and linked the controller to STM32F439 C firmware for steering, braking and drive over 500 kbit/s CAN. Designed the controller interface PCB, laid out the board, fabricated it and checked its operation.
- Reproduced path loss at 10 Hz path updates and a 150 ms follower delay. Revised path retention and source matching, and verified the change in offline regressions. Added an initial steering-direction guard and observed the wheel response on the vehicle.
- The follow-up C++17 ROS 2 Humble intersection follower was built on Ubuntu. Its seven output topics matched the archived Python node across 16 integration scenarios.
- Tuned Pure Pursuit using recorded data. K-City pretests covered straight driving, intersection turns, restart after a three-second stop, and straight passage through a signalized intersection without manual intervention. The official braking test was a separate event.

### Go2 control integration · SkyAutoNet internship

- Diagnosed a DDS runtime conflict between ROS 2 Foxy and the C++ Unitree SDK. Restored command execution by splitting them into two processes connected over local UDP.
- Tested movement and stop on a physical Go2. Interrupted incoming commands and compared logs with observed behavior to check a one-second timeout and three-second watchdog stop. Enabled the D435i’s 720p/30 fps input mode and confirmed video appeared on the monitoring interface.

### Formula Student electrical systems · Team NSSUR

- Built two engine wiring harnesses and traced an engine no-start condition to intermittent and open connections using continuity measurements. Repaired the affected joints.
- Implemented an STM32H747I-DISCO CAN dashboard in C++ to display RPM, coolant temperature and gear. Inspected RPM and wheel-speed sensor signals with an oscilloscope.

### Automatic sun visor · Graduation project lead

- Implemented STM32F746ZG firmware that received a teammate’s vision output over UART and controlled two stepper motors. Used accumulated step counts to limit travel and return to the starting position. Checked motion, stopping and return on the prototype.

## Tools and platforms

- C, C++, Python, STM32CubeIDE, ROS 2, rosbag, RViz2, CARLA
- STM32, CAN, UART, UDP, KiCad, EasyEDA, oscilloscope, multimeter
- Training in AURIX TC275 peripherals, CAN FD, CANoe and CAPL

## Conference work

- First author and poster presenter · *Design and Implementation of a Control System for a Self-Built Autonomous Vehicle for Lane and Intersection Driving* · 2026 KSAE Fall Conference and Exhibition
- First author and poster presenter · *Vehicle Automatic Sun Visor System Based on Driver Facial Shadow Recognition* · 2026 KICS Fall Conference
