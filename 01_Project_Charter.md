Universal Embedded Logic Analyzer
Project Charter

Document ID: DOC-001
Version: 1.0
Status: Draft
Project Phase: Initiation
1. Project Vision

Develop a low-cost, reusable USB-connected embedded test instrument that allows engineers to capture, visualize and analyze digital signals from embedded systems through a PC application.

The instrument aims to simplify embedded hardware testing by reducing the need for dedicated laboratory equipment and manually assembled test circuits.
2. Project Objectives

The initial product shall provide:

    Simultaneous digital signal acquisition.

    Real-time or post-capture waveform visualization.

    Digital signal timing measurements.

    Configurable edge triggering.

    UART protocol decoding.

    USB communication with a host PC.

Future capabilities may include SPI/I2C decoding, signal generation and automated hardware testing.
3. Initial Hardware Platform

Primary platform: STMicroelectronics NUCLEO-U575ZI-Q.

Secondary platform: Nordic Semiconductor nRF5340-DK.

The primary platform will be used to develop and validate the first prototype.
4. Project Scope
In Scope — Initial Release

    Four digital input channels.

    3.3 V logic compatibility.

    Digital acquisition.

    Capture buffering.

    USB data transfer.

    PC waveform visualization.

    Basic signal measurements.

    UART decoding.

Out of Scope — Initial Release

    Analog oscilloscope functionality.

    Precision analog measurements.

    High-voltage signal acquisition.

    USB protocol analysis.

    Advanced signal generation.

    Industrial-grade electrical protection.

5. Technical Constraints

    Reuse existing development boards.

    Avoid additional hardware purchases during the initial development phase.

    Use hardware-assisted acquisition wherever possible.

    Separate acquisition firmware from PC application software.

    Keep the architecture modular and extensible.

    Validate actual hardware performance before claiming specifications.

6. Development Environment

    Host OS: Ubuntu 24.04.

    Firmware language: C.

    Host application: Python.

    GUI framework: PySide6.

    Version control: Git.

    Hardware debugging: ST-LINK.

7. Success Criteria

The initial prototype will be considered successful when it can:

    Acquire four digital input signals.

    Preserve their timing information within the defined acquisition accuracy.

    Transfer captured data to a PC.

    Display waveforms correctly.

    Measure basic signal timing.

    Decode UART traffic.

    Operate reliably during repeated acquisition tests.

8. Project Strategy

Development will follow an iterative Scrum-based approach.

Each sprint will have:

    A defined sprint goal.

    Selected backlog items.

    Measurable acceptance criteria.

    Implementation and testing.

    Sprint review.

    Retrospective.

9. Approval

Project status: Initiation / Draft

The technical specifications remain subject to hardware feasibility validation.