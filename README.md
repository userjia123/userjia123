[![userjia123 · Embedded systems and mobile robotics · RT-AGV illustrates TD3 obstacle avoidance by detouring around a cart, rejoining its route and scanning two stations](assets/rt-agv-profile.svg)](https://raw.githubusercontent.com/userjia123/userjia123/main/assets/rt-agv.png "View the full-size RT-AGV render. The electronics layout is illustrative.")

**I build firmware and navigation software for mobile robots.** I like tracing what happens between a click on a map and the next encoder tick.

[![RT-Thread packages · PR 2026 merged](https://img.shields.io/badge/RT--Thread_packages-PR_%232026_merged-8054bf?logo=github&logoColor=white)](https://github.com/RT-Thread/packages/pull/2026)
[![STM32 · Cortex-M4](https://img.shields.io/badge/STM32-Cortex--M4-1267a5)](https://github.com/userjia123/mini-rtos-stm32)
[![ROS · Noetic](https://img.shields.io/badge/ROS-Noetic-304469)](https://github.com/userjia123/RT-AGV)
[![Gazebo · TD3](https://img.shields.io/badge/Gazebo-TD3-057d75)](https://github.com/userjia123/td3-hybrid-navigation)

## [RT-AGV](https://github.com/userjia123/RT-AGV) · Transport and inspection

I work on a four-wheel robot to move goji berries between workstations. An operator can mark patrol stops on a map, send a delivery goal and review the camera snapshots from each stop.

| Plan a four-stop patrol | Arrange a warehouse in 3D |
| :---: | :---: |
| ![Four numbered waypoints on the RT-AGV patrol map](https://raw.githubusercontent.com/userjia123/RT-AGV/6006d3d64fa20cea32885e0384acaa70bd8ffa99/img/XJ_1.png) | ![Three.js warehouse editor with shelving and destination markers](https://raw.githubusercontent.com/userjia123/RT-AGV/6006d3d64fa20cea32885e0384acaa70bd8ffa99/img/WEB_DD.png) |

```mermaid
flowchart LR
    UI["Vue 3<br/>Patrol map"] <-->|rosbridge| ROS["ROS Noetic<br/>move_base"]
    ROS <-->|rosserial| MCU["STM32F407<br/>RT-Thread"]
    MCU -->|PWM| MOT["Four motors"]
    MOT -->|Encoders| MCU
```

[Browse recorded patrols](https://github.com/userjia123/RT-AGV#try-the-demo) · [Explore the 3D models](https://github.com/userjia123/RT-AGV#preview-the-models) · [Read the motor controller](https://github.com/userjia123/RT-AGV/blob/main/Chassis_drive/my_car/my_app/pid.c) · [中文指南](https://github.com/userjia123/RT-AGV/blob/main/docs/guide-zh.md)

## Open source · RT-Thread

I wrote [rt-bmi270](https://github.com/userjia123/rt-bmi270), an I²C driver for Bosch’s six-axis IMU. The chip responded on the bus but returned zeros until I loaded its 8 KiB configuration file. The driver now handles that step at startup and uses a Mahony filter to compute quaternions and Euler angles.

RT-Thread merged my [package submission #2026](https://github.com/RT-Thread/packages/pull/2026) into its [official package index](https://github.com/RT-Thread/packages/tree/master/peripherals/sensors/bmi270).

<details>
<summary>Watch the BMI270 start up and report orientation on an STM32F407</summary>

![RT-Thread MSH recording of the BMI270 sample reporting quaternion and Euler angles](https://raw.githubusercontent.com/userjia123/rt-bmi270/036281897b82762c05ba7087d5f52974d6ede30e/figures/msh_demo.gif)

[Sample code](https://github.com/userjia123/rt-bmi270/blob/main/examples/bmi270_sample.c)

</details>

## Selected projects

| Project | Where to start |
| --- | --- |
| [RT-AGV](https://github.com/userjia123/RT-AGV) | Follow a ROS velocity command through the [serial interface](https://github.com/userjia123/RT-AGV/blob/main/Chassis_drive/my_car/applications/mymain.cpp) to the wheel speed controllers. |
| [rt-bmi270](https://github.com/userjia123/rt-bmi270) | Inspect the [sensor driver](https://github.com/userjia123/rt-bmi270/blob/main/src/bmi270.c) for the configuration upload, I²C retries and attitude estimation. |
| [mini-rtos-stm32](https://github.com/userjia123/mini-rtos-stm32) | [Trace the first context switch](https://github.com/userjia123/mini-rtos-stm32#trace-a-switch) in a Cortex-M4 round-robin kernel. The [Unicorn tests](https://github.com/userjia123/mini-rtos-stm32/blob/main/tests/smoke.py) cover 6,200 simulated ticks across one- and two-task runs. |
| [td3-hybrid-navigation](https://github.com/userjia123/td3-hybrid-navigation) | Explore [how the controller switches](https://github.com/userjia123/td3-hybrid-navigation#how-the-controller-switches) between path tracking and TD3 obstacle avoidance in Gazebo. TEB runs separately as a baseline. |

<details>
<summary>How TD3 handles a blocked aisle in simulation (illustrated)</summary>

![Illustration of the local detour and return to the global path in an 8.8 m square warehouse](assets/navigation.svg)

The rack positions come from the [Gazebo world](https://github.com/userjia123/td3-hybrid-navigation/blob/main/src/aws_robomaker_small_warehouse_world/worlds/compact_training_warehouse.world). The route illustrates the [controller logic](https://github.com/userjia123/td3-hybrid-navigation/blob/main/src/drl_navigator/src/navigation_controller.cpp). [Simulation scope and limitations](https://github.com/userjia123/td3-hybrid-navigation#scope-and-limitations)

</details>

## Tools I use

| Area | Tools |
| --- | --- |
| Firmware | C, Arm assembly, STM32 HAL, RT-Thread, Keil MDK, Unicorn |
| Robotics | C++, ROS Noetic, move_base, AMCL, Cartographer, rosserial |
| Simulation and learning | Gazebo Classic, Python, PyTorch, TD3 |
| Web and mechanical design | Vue 3, Three.js, Node.js, Express, SOLIDWORKS |

## GitHub activity

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=userjia123&amp;background=0D1117&amp;border=30363D&amp;stroke=30363D&amp;dates=E6EDF3&amp;ring=58A6FF&amp;fire=3FB950&amp;currStreakLabel=E6EDF3&amp;currStreakNum=E6EDF3&amp;sideNums=8B949E&amp;sideLabels=8B949E" alt="GitHub contributions and activity streaks for userjia123" />
  <br/>
  <img src="https://komarev.com/ghpvc/?username=userjia123&amp;color=137c77&amp;style=flat&amp;label=Profile%20views" alt="Profile views" />
</p>

**Get in touch** · Feel free to open a project issue in English or Chinese.
