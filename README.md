<div align="center">

<img src="https://readme-typing-svg.demolab.com/?font=JetBrains%20Mono&weight=500&size=24&duration=3200&pause=900&color=58E6D9&center=true&vCenter=true&width=820&height=50&lines=Embedded+systems+%C2%B7+Mobile+robotics+%C2%B7+Reinforcement+learning;STM32+%C2%B7+RT-Thread+%C2%B7+ROS+Noetic+%C2%B7+Gazebo;From+context+switch+to+move_base" alt="Typing SVG" />

**I build mobile robots across the whole stack — firmware, navigation, and the web console that drives them.**

<br>

![C](https://img.shields.io/badge/C-ARM_Compiler_5-1267a5)
![STM32](https://img.shields.io/badge/STM32-F407-1267a5)
![RT-Thread](https://img.shields.io/badge/RT--Thread-4.1.1-c43530)
![ROS](https://img.shields.io/badge/ROS-Noetic-22314e)
![Gazebo](https://img.shields.io/badge/Gazebo-Classic-e87524)
![Vue](https://img.shields.io/badge/Vue-3-24835b)

</div>

---

## About

I'm an embedded and robotics developer. I like problems that cross layers: a Cortex-M context switch, a PID loop on four motors, a ROS navigation goal, or a Vue dashboard that shows where the robot actually is. Most of my projects start in Gazebo and end on real hardware.

- 🔭 **Now** — building an autonomous logistics AGV: STM32 + RT-Thread chassis, ROS Noetic navigation, K230 QR-code sorting, Vue console
- 🧪 **Research** — TD3 laser avoidance fused with global path tracking, benchmarked against a TEB baseline
- 🛠 **RTOS** — writing a round-robin kernel from scratch to understand Cortex-M context switching
- 💬 **Ask me about** — RT-Thread, move_base, Gazebo, Cortex-M exception frames

## How the pieces fit

```mermaid
flowchart LR
    MCU["STM32F407<br/>RT-Thread"] <-->|"rosserial · UART"| ROS["ROS Noetic<br/>move_base"]
    ROS <-->|"rosbridge · WebSocket"| WEB["Vue 3<br/>dashboard"]
    SIM["Gazebo Classic<br/>TD3 policy"] -.->|"trained Actor"| ROS
```

## Projects

| Project | What it does |
| --- | --- |
| [RT-AGV](https://github.com/userjia123/RT-AGV) | Autonomous logistics AGV — STM32 + RT-Thread chassis, ROS Noetic navigation, K230 QR-code sorting, Vue web console |
| [td3-hybrid-navigation](https://github.com/userjia123/td3-hybrid-navigation) | Hybrid navigation in Gazebo — global path tracking plus TD3 laser avoidance, with a TEB baseline and training scripts |
| [mini-rtos-stm32](https://github.com/userjia123/mini-rtos-stm32) | A round-robin RTOS kernel written from scratch on Cortex-M4 — scheduler, context switching, Unicorn smoke tests |

## Tech

| Layer | Tools |
| --- | --- |
| Firmware | C, Arm assembly, STM32 HAL, RT-Thread 4.1.1, Keil MDK |
| Robotics | ROS Noetic, move_base, AMCL, Cartographer, rosserial, rosbridge |
| Simulation & RL | Gazebo Classic, PyTorch, TD3, Python |
| Web | Vue 3, Express, Node.js |
| Hardware | STM32F407VGT6/VET6, BMI270, K230, 2D LiDAR |

---

<div align="center">

*Build it in simulation first — then flash it to the board.*

<img src="https://streak-stats.demolab.com/?user=userjia123&background=0D1117&border=30363D&stroke=30363D&dates=E6EDF3&ring=58A6FF&fire=3FB950&currStreakLabel=E6EDF3&currStreakNum=E6EDF3&sideNums=8B949E&sideLabels=8B949E" alt="GitHub Streak" />

<img src="https://komarev.com/ghpvc/?username=userjia123&color=58a6ff&style=flat&label=profile%20views" alt="Profile views" />

</div>
