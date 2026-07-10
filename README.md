# embedded-rtos

**Project 5 of 7** in my [embedded systems roadmap](https://github.com/BlindinShadow/embedded) — real-time systems with FreeRTOS, ported by hand (no code generators), plus the theory to reason about deadlines.

**Target:** STM32 Nucleo-F446RE · **Key text:** *Mastering the FreeRTOS Real Time Kernel*

## Goals

- FreeRTOS brought up from kernel source by hand: port selection, `FreeRTOSConfig.h`, SysTick/PendSV/SVC hooks
- Tasks, queues, semaphores, mutexes (priority inheritance), event groups, task notifications
- **Concurrency bug lab:** deliberately build, trace, and fix a race condition, a deadlock, and a priority inversion (the Mars Pathfinder bug)
- Latency/jitter measurement, rate-monotonic schedulability analysis, static allocation strategy
- Refactor Project 4's sensor dashboard onto a multi-task FreeRTOS architecture

## Definition of Done

- [ ] FreeRTOS running with zero generated code
- [ ] `bugs/race`, `bugs/deadlock`, `bugs/inversion` demonstrated and fixed, with write-ups
- [ ] RTOS dashboard with measured worst-case sensor-to-display latency and task-timing diagram

## Status

🔲 Not started — see the [roadmap plan](https://github.com/BlindinShadow/embedded/blob/main/PLAN.md) for full stage details.
