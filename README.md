# 👋 Hi, I'm Lorenzo Galatea

I'm an **embedded software engineer** based in Milan, Italy, with an MSc in Computer Science and Engineering from **Politecnico di Milano**. I enjoy working close to hardware, from soldering and wiring prototypes to debugging firmware on the target.

[![Download CV as PDF](https://img.shields.io/badge/Download_CV-PDF-0366A8?style=flat-square)](Lorenzo_Galatea_CV.pdf)
[![Connect on LinkedIn](https://img.shields.io/badge/Connect-LinkedIn-0A66C2?style=flat-square)](https://www.linkedin.com/in/lorenzo-galatea)
[![Email Lorenzo](https://img.shields.io/badge/Contact-Email-B33428?style=flat-square)](mailto:lorenzogalatea@gmail.com)

## Embedded experience

**Embedded software Engineer Intern · STMicroelectronics**  
*March–December 2026*

- Developed firmware in **embedded C** on **Stellar SR6 multicore automotive microcontrollers** running **FreeRTOS**.
- Ported **Zenoh-Pico** to **FreeRTOS+TCP** and integrated a transport using **shared memory and interrupts** for communication between cores, while keeping the publish/subscribe API unchanged.
- Built practical skills in **UART communication** and **on-target JTAG debugging** with **Segger Ozone** and **GDB**. Used the **GNU Arm toolchain**, **Make**, and **Git** in the firmware development workflow.

*The Zenoh-Pico implementation developed at STMicroelectronics is proprietary to the company.*

## 💻 Project portfolio

### Personal projects

#### [OFFGRID](https://github.com/LorenzoGalatea/OFFGRID) · November 2026

![Rust](https://img.shields.io/badge/Rust-A33D19?style=flat-square)
![Ubuntu](https://img.shields.io/badge/Ubuntu-772953?style=flat-square)

I built a Rust application for Ubuntu that blocks websites and manages distracting apps with daily limits, scheduled breaks, and timed unlocks.

#### [Underwater World](https://github.com/LorenzoGalatea/Raspberry-Pi-Rp-2040-illi9225-display-Animated-landscape) · April 2026

![MicroPython](https://img.shields.io/badge/MicroPython-276894?style=flat-square)
![RP2040](https://img.shields.io/badge/RP2040-AA1D52?style=flat-square)
![SPI](https://img.shields.io/badge/SPI-227071?style=flat-square)

I built an animated pixel art aquarium on a Raspberry Pi Pico with an ILI9225 TFT display. I soldered the headers, wired the display over SPI, and limited data transfers by redrawing only the regions that change.

### University projects · Politecnico di Milano

#### [Codex Naturalis](https://github.com/LorenzoGalatea/ing-sw-2024-quattrone-galatea-lamperti-lodetti) · 2024

![Java](https://img.shields.io/badge/Java-985500?style=flat-square)
![Grade 30 out of 30 cum laude](https://img.shields.io/badge/Grade-30%2F30_cum_laude-287646?style=flat-square)

**What we built.** As one of four developers, I contributed to a distributed version of the board game with graphical and terminal interfaces, sockets and RMI, persistence, and reconnection support. [Original team repository](https://github.com/Diego41ITA/ing-sw-2024-quattrone-galatea-lamperti-lodetti)

**What I learned.** Designing a client–server application with a team, using UML to discuss design choices, and testing game logic separately from user interaction.

#### [Highway route planner](https://github.com/LorenzoGalatea/PROVA-FINALE-PROGETTO-DI-ALGORITMI-E-STRUTTURE-DATI-) · Academic year 2022–2023

![C](https://img.shields.io/badge/C-32569B?style=flat-square)
![Grade 30 out of 30](https://img.shields.io/badge/Grade-30%2F30-287646?style=flat-square)

**What I built.** I wrote a C program that finds routes with the fewest legs between highway service stations, given the ranges of the vehicles available. It models station reachability as an implicit graph and stores the stations in a binary search tree.

**What I learned.** Translating a written specification into an algorithm, reasoning about time and memory trade-offs, and checking edge cases such as unreachable destinations and equal-length routes.

#### [Artificial Neural Networks and Deep Learning](https://github.com/LorenzoGalatea/AN2DL-2024-2025) · Academic year 2024–2025

![Python](https://img.shields.io/badge/Python-326998?style=flat-square)
![TensorFlow](https://img.shields.io/badge/TensorFlow-B34A08?style=flat-square)
![Keras](https://img.shields.io/badge/Keras-B91C30?style=flat-square)

**What we built.** Our team of four trained ConvNeXtSmall for [blood cell classification](https://github.com/LorenzoGalatea/AN2DL-2024-2025/blob/main/classification/classification.ipynb) across eight cell types. We also built a U-Net with dilated convolutions and channel attention for [semantic segmentation of Martian terrain](https://github.com/LorenzoGalatea/AN2DL-2024-2025/tree/main/segmentation), assigning one of five labels to each pixel.

**What I learned.** I compared optimizers to see how they affected training convergence. For the segmentation task, I inspected images and masks to identify and remove outliers before training.

#### [Memory sequence processor](https://github.com/LorenzoGalatea/vhdl-memory-sequence-processor) · February 2023

![VHDL](https://img.shields.io/badge/VHDL-613B9E?style=flat-square)
![Grade 30 out of 30 cum laude](https://img.shields.io/badge/Grade-30%2F30_cum_laude-287646?style=flat-square)

**What I built.** I designed a synthesizable VHDL state machine that reads samples from synchronous RAM, fills missing values, and writes back updated confidence scores.

**What I learned.** Designing a finite state machine around clocked memory timing and using a testbench to check the start and completion handshake and the data written to RAM.
