## [00:00 – 00:45] Slide 1: Title & Introduction

"Hello to who is listening. My name is Ahmet Fatih Yegen, and today I am proud to present the outcomes of my 6-month, 900-hour professional work experience as an Industrial Software and Automationeer at Alpler Agriculture Inc.

Over the past six months, my primary mission was to bridge the gap between our physical machinery, Delta PLCs, and industrial robotics—and our enterprise management systems. Today, I’ll walk you through how we designed custom edge IoT hardware, integrated legacy production cells, and engineered modern software layers to bring our manufacturing floor into the digital era."

## [00:45 – 01:30] Slide 2: Context & The Core Problem
"Let’s begin with the factory status at start. Alpler is a massive manufacturing facility specializing in agricultural machinery and heavy structural fabrication. However, our physical machines operated as isolated data islands.

Critical production metrics—such as machine operating hours, cycle runtimes, completed part counts, and fault reasons—were tracked by operators using manual paper clipboards. This manual workflow introduced severe bottlenecks: our ERP was updated with at least a 24-hour delay, and critical downtime causes were frequently lost in the paperwork.

First engineering goal was clear: design a cost-effective, zero-latency hardware and software pipeline that extracts telemetry directly from machine registers and feeds it reliably into centralized controlled software FUXA Scada."

## [01:30 – 02:25] Slide 3: Custom IoT Hardware & Edge Data Highway
"To solve this, rather than purchasing rigid, expensive commercial gateways, I designed and built a modular Modbus scanner and reporter IoT unit powered by the ESP32 microcontroller.

At the physical layer, I interfaced with machine controllers using MAX485 transceiver modules over RS485 and Modbus RTU, as well as Modbus TCP via local network links. Because every machine in the plant has a different memory layout, I built a dynamic command-based configuration architecture. Each ESP32 reads specific text-based command definitions, allowing it to poll target memory addresses dynamically, regardless of the underlying machine vendor.

As shown on the slide, this firmware architecture extracts machine-specific data registers, validates the incoming frames, and wirelessly transmits structured payloads directly to our centralized FUXA SCADA software."

## [02:25 – 03:10] Slide 4: IFS Automation & Delta PLC Interfacing
"Moving to the machine control layer: a significant portion of our plant relies on Delta PLCs.

I investigated proprietary machine programs to identify exactly which internal registers, coils, and counters held critical signals—such as stroke completions, cycle times, and operational alarms.

By mapping these registers directly into our ESP32 polling profiles, after using FUXA SCADA software transformed legacy metalworking machines into connected smart assets without disrupting active production cycles."

## [03:10 – 03:55] Slide 5: Industrial Robotics (KUKA KR210)
"Beyond traditional PLCs, I worked hands-on with our high-payload KUKA KR210 industrial robot cell.

When I was assigned to this project, the robot cell was inactive, missing crucial hardware components from prior repair cycles. My responsibility was to diagnose the missing subsystems, analyze online technical documentation and operator manuals which service manuals was unavailable, and source the required replacement parts to safely recommission the controller.

Once operational, I focused on integrating the robot's cycle and safety telemetry with our plant network, unlocking new potential for automated handling lines."

## [03:55 – 04:35] Slide 6 & 7: SvelteKit ERP Middleware & Vision AI
"In parallel with hardware integrations, I explored computer vision prototypes using Ultralytics YOLO and OpenCV, focusing on vehicle tracking and facility security intelligence.

More importantly, On the human interaction layer. Gathering planning-pricing-KPI(Key Performance Indicator) operations for our IFS ERP environment required building a dedicated middleware server communicating via IFS OData REST APIs. On top of this, I am developing intuitive operator terminals and Dashboard interfaces built with Shadcn/UI, Svelte and SvelteKit.
Which automatically converts any needed openApi class and method to automatic recurs ive table queries to table'izing spiral structure of the OData IFS. 

Utilizing a strict Role-Based Access Control (RBAC) architecture, these lightweight, cross-platform views empower operators and supervisors to report shift activities, initiate job orders, record halting states, and monitor real-time job status with single-touch simplicity."

## [04:35 – 05:00] Slide 8: Impact & Reflection
"To summarize our technical and business impact:

We are on track to achieve a 70% reduction in manual paper shift reporting.

Machine operational telemetry now syncs to backend databases with sub-second latency.

I have successfully completed over 900 hours of full-time, hands-on industrial engineering.

Reflecting on my experience: what made this possible was the foundation built. Navigating undocumented hardware, writing low-level C code, debugging memory and hardware timing issues, and solving complex problems autonomously are the exact core skills.

Thank you for your time and attention. I am now open to any questions."