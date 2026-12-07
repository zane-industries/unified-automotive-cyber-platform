# Unified Automotive Cyber Platform

> **Project presentation:** [Open the presentation (PDF)](Cyber_plateform_ppt.pdf)
>
> **Zonal architecture:** [Open the zonal architecture (PDF)](Archi_Zonale_finale.pdf)

A simulated zonal automotive architecture for testing cyber attacks in a controlled virtual/hybrid test environment. The platform enables research and experimentation across automotive cybersecurity scenarios, with reference to ISO/SAE 21434 and UNECE R155.

## Demonstrator

Educational automotive cybersecurity demonstrator with embedded hardware, CAN-bus vehicle-function simulation, and a graphical interface. The project represents vehicle functions such as door locks, headlights, turn signals, and speed. The CAN log in [CAN output.txt](CAN%20output.txt) shows example status changes.

## Technologies

- Raspberry Pi with Raspberry Pi OS
- STM32 Discovery board
- TouchGFX, STM32CubeMX / STM32CubeIDE, and FreeRTOS
- CAN bus
- Python, C, and C++
- PyQt5 graphical interface

The repository currently contains the presentation, example CAN output, technology notes, and project photos; it does not include firmware or application source code.
