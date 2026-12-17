# Hi, I'm Zihan Zhang 👋

**Embedded systems · Computer vision · Engineering automation**

I'm an undergraduate studying Process Equipment and Control Engineering. I work on electronics and controls in a robotics lab. Lately I've been working on turning analog distance sensor readings into millimeters the robot can use, from ADC sampling and calibration to communication between two STM32 boards.

我是张子涵，过程装备与控制工程专业本科生，在机器人实验室做电控。最近在折腾红外测距。把电压换算成毫米只需要一个公式，弄清楚这个公式在哪段距离内可信，才是标定里最有意思的部分。

## Projects / 项目

- **STM32F4 HAL CAN** — A reusable CAN communication library. 把常用的 CAN 收发逻辑整理成库，方便在不同项目里复用。
- **YOLOv8 + API 579** — Weld defect detection and fitness-for-service assessment. 从焊缝图像中的缺陷识别，到设备适用性评估。
- **md-to-pdf** — A tool for turning Markdown notes into printable PDFs. 为了打印复习资料和技术文档，我把反复写转换脚本的过程做成了工具。

## Tools / 常用工具

C · C++ · Python · STM32 · FreeRTOS · OpenCV · PyTorch · SolidWorks

## Why I document bugs / 为什么写踩坑记录

I once spent five hours tracking down a timeout that never expired. A blocking call inside an interrupt handler was waiting for a tick that a lower-priority interrupt couldn't deliver. That's the kind of bug I like to document for the next person on the team.

有一次，我花了五个小时排查一个永远不会超时的 HAL 调用。中断里等着 SysTick 计时，SysTick 优先级又太低，根本抢占不了当前中断。后来我把排查过程整理成了 AI Agent 也能复用的 Skill。

> I don't mind spending five hours solving a problem. I mind seeing someone else spend another five hours solving the same one.
>
> 我不介意花五个小时解决一个问题。我介意的是，另一个人还得花五个小时解决同一个问题。
