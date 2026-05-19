<div align="center">

# 🚀 RTOS on STM32F446RE

### Embedded Systems + FreeRTOS Experiments on STM32F446RE Cortex-M4

![STM32](https://img.shields.io/badge/MCU-STM32F446RE-blue)
![FreeRTOS](https://img.shields.io/badge/RTOS-FreeRTOS-green)
![ARM](https://img.shields.io/badge/Core-ARM_Cortex_M4-red)



From **Bare-Metal GPIO Programming** to **Real-Time Multitasking and Synchronization**

</div>

---

# 📖 About The Project

This repository contains a series of embedded systems experiments developed using:

- STM32F446RET6
- FreeRTOS
- STM32CubeIDE
- STM32 HAL
- CMSIS-RTOS V2

The project demonstrates:

✅ Peripheral interfacing  
✅ RTOS task scheduling  
✅ Queue-based communication  
✅ Interrupt synchronization  
✅ Resource management  
✅ Real-time debugging  

---

# 🎯 Skills Demonstrated

| Embedded Systems | RTOS |
|---|---|
| GPIO Programming | Task Scheduling |
| Timer Configuration | Task Priorities |
| PWM Generation | Binary Semaphore |
| USART Communication | Counting Semaphore |
| Sensor Interfacing | Queue IPC |
| Interrupt Handling | Deferred Processing |

---

# 🛠 Hardware Setup

| Component | Specification |
|------------|--------------|
| MCU | STM32F446RET6 |
| Core | ARM Cortex-M4 @ 180MHz |
| Flash | 512 KB |
| RAM | 128 KB |
| IDE | STM32CubeIDE |
| RTOS | FreeRTOS |
| Board | Nucleo-F446RE |

---

# 📂 Repository Structure

```text
RTOS-ON-STM32F446RE/
│
├── 01_GPIO_LED_Blink
├── 02_Button_LED_Toggle
├── 03_HCSR04_USART
├── 04_PWM_LED_Control
├── 05_FreeRTOS_SingleTask
├── 06_FreeRTOS_TaskPriority
├── 07_SWV_ITM_Tracing
├── 08_BinarySemaphore
├── 09_Queue_IPC
├── 10_CountingSemaphore
│
└── README.md
```

---

# 🔬 Experiments Overview

| Experiment | Description |
|------------|-------------|
|   EXP_1 | Digital output using GPIO |
|  EXP_2 | GPIO input with debounce |
|  EXP_3 | Distance measurement |
|  EXP_4 | Duty cycle variation |
|  EXP_5 | Basic task creation |
|  EXP_6 | Priority scheduling |
|  EXP_7 | Real-time task monitoring |
|  EXP_8 | Task synchronization |
|  EXP_9 | Producer-consumer IPC |
|  EXP_10 | Shared resource control |

---

# 🧩 RTOS Concepts Covered

### Task Scheduling
```text
Task Creation
      ↓
Task Ready State
      ↓
Scheduler
      ↓
Running Task
      ↓
Blocked/Waiting
```

### Queue Communication

```text
Producer Task
      ↓
   Queue FIFO
      ↓
Consumer Task
```

### Semaphore Synchronization

```text
Interrupt
    ↓
Semaphore Release
    ↓
Task Unblocks
    ↓
Execute Task
```

---

# 📌 Pin Reference

| Pin | Function |
|------|----------|
| PA5 | Onboard LED |
| PA6 | External LED |
| PC13 | User Button |
| PA2 | USART2 TX |
| PA3 | USART2 RX |

---

# 🚀 Getting Started

## Clone Repository

```bash
git clone https://github.com/Krishika4552/RTOS-ON-STM32F446RE.git
```

## Open in STM32CubeIDE

1. Open STM32CubeIDE

2. Select:

```text
File
   ↓
Import
   ↓
Existing Projects Into Workspace
```

3. Select experiment folder

4. Build Project:

```bash
Ctrl+B
```

5. Debug:

```bash
F11
```

---

# 🔮 Future Improvements

- Mutex implementation
- Software timers
- Event groups
- UART DMA with RTOS
- Task notifications
- SEGGER SystemView integration
- Low power modes

---

# 👨‍💻 Author

**Krishika**

GitHub:
https://github.com/Krishika4552

Embedded Systems • STM32 • FreeRTOS • ARM Cortex-M4

---

# ⭐ Support

If you found this repository useful:

⭐ Star the repository  
🍴 Fork the repository  
📢 Share with embedded learners

---
