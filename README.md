STM32 UART Communication Using DMA (Normal Mode)
 Project Overview

This project demonstrates how to implement UART communication using DMA (Direct Memory Access) on an STM32 microcontroller, focusing specifically on DMA Normal Mode for reception and transmission.

The goal of the project is to move from blocking and interrupt-based UART to a non-blocking, CPU-efficient DMA-based design, while understanding the design decisions and constraints that come with DMA.

🎯 Objectives

Implement UART RX using DMA in Normal Mode

Understand how DMA differs from interrupt-based UART

Learn how DMA completion is handled using callback functions

Explore why DMA Circular Mode is unsuitable for UART transmission

Build a solid foundation for more advanced techniques (IDLE line, Circular RX, etc.)

🧠 Key Learning Moments (Aha Moments)
1️ DMA Requires Callbacks — Just Like Interrupts

One major realization in this project was that:

DMA does not eliminate interrupts — it replaces per-byte interrupts with event-based callbacks.

Although DMA handles data movement autonomously, the CPU still needs to be notified when:

A buffer is full

A transfer is complete

An error occurs

This happens through DMA-related callback functions, such as:

HAL_UART_RxCpltCallback()
HAL_UART_TxCpltCallback()


This mirrors how interrupt-based UART works conceptually:

Interrupts → notify the CPU per byte or per event

DMA callbacks → notify the CPU per buffer or per transfer

DMA therefore shifts the CPU from reacting frequently to reacting meaningfully.

2️ Why UART Transmission Cannot Use DMA Circular Mode

A critical insight from this project was understanding why DMA Circular Mode is inappropriate for UART TX.

In circular mode:

DMA continuously retransmits the same memory buffer

Once the end is reached, it wraps back to the beginning automatically

For UART transmission, this leads to a serious problem:

Old data gets transmitted repeatedly without explicit intention.

This behavior is acceptable for:

ADC sampling

Continuous sensor data streams

But it is dangerous for UART TX, where:

Each transmission is intentional

Data must be sent once, not repeatedly

 Correct choice:
UART TX must use DMA Normal Mode, where:

Data is sent once

DMA stops after completion

Transmission restarts only when explicitly requested

This realization clarified an important design principle:

DMA mode must match the semantics of the peripheral, not just convenience.

 Implementation Details
UART RX (DMA Normal Mode)

Fixed-length buffer

DMA stops automatically after receiving N bytes

Completion handled in HAL_UART_RxCpltCallback()

DMA restarted manually inside the callback

UART TX (DMA Normal Mode)

Data transmitted once per request

Completion handled in HAL_UART_TxCpltCallback()

Prevents repeated or stale transmissions

 Design Constraints

Variable-length messages are not supported in this version

IDLE line detection is intentionally excluded to keep the design simple

Circular DMA mode is avoided for UART TX by design

 Why DMA Was Chosen

Using DMA instead of blocking or interrupt-based UART:

Frees the CPU from byte-by-byte handling

Improves real-time responsiveness

Scales better for robotics and control systems

Matches professional embedded system design practices

 Future Improvements

Add UART RX using DMA + IDLE line detection

Support variable-length command packets

Integrate DMA-based UART into a motor-control or robotic system

Add error handling and buffer overflow protection

 Conclusion

This project marks a transition from basic UART usage to efficient, scalable communication design.

More importantly, it reinforced that:

DMA is not “magic”

Correct mode selection is crucial

Callbacks are fundamental to non-blocking embedded systems

These insights form a strong foundation for advanced STM32 communication patterns.

Author,

Emmanuel Odongo.
