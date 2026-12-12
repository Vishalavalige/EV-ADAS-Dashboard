**Embedded Systems Internship Project | Emertxe Information Technologies**

A real-time Electric Vehicle (EV) dashboard with integrated ADAS (Advanced Driver Assistance System) monitoring, built on an STM32F103C8T6 microcontroller and visualized through a live animated Python cockpit UI.

🎥 [Demo Video](https://youtu.be/3P8i4TWapYc?si=nhLKrWHRZDze6fuQ)

## Overview

The STM32 Blue Pill (simulated via PICSimLab) streams live telemetry over UART, which the Python dashboard parses and renders as an animated, cockpit-style display, similar to a real EV instrument cluster combined with an ADAS overlay.

## Tech Stack

- **Microcontroller:** STM32F103C8T6 (Blue Pill)
- **Firmware IDE:** STM32CubeIDE
- **Configuration:** STM32CubeMX (`ev_dash.ioc`)
- **Simulation:** PicSimLab
- **Dashboard:** Python (Matplotlib animated UI, PySerial for UART)

## Features

The dashboard displays six live panels:

- **Speedometer:** animated dial (0 to 200 km/h) with color-coded zones (green/orange/red)
- **Battery (SOC):** state of charge bar, estimated range, and drive mode (ECO / NORMAL / SPORT)
- **Speed History:** rolling trend graph of recent speed values
- **EV Metrics Panel:** live torque, accelerator %, brake %, motor temperature, alarm level, and fault code
- **ADAS Bird's-Eye View:** top-down view of the vehicle showing:
  - Front obstacle distance and Time-To-Collision (TTC)
  - Left/right Blind Spot Detection (BSD) with distance readouts
  - Collision alert severity (color-coded)
- **Alarm banner:** dashboard flashes on CRITICAL alarm state

## Project Structure

```
EV-ADAS-Dashboard/
├── Core/          # STM32 application code
├── Drivers/       # STM32 HAL drivers
├── python/        # Python dashboard (ev_dash.py)
├── ev_dash.ioc    # STM32CubeMX configuration
└── requirements.txt
```

## How to Run

### 1. Firmware (STM32CubeIDE)
1. Open STM32CubeIDE → **File → Open Projects from File System** → select this repo.
2. Build the project.
3. Flash to a physical STM32F103C8T6 board, or load into **PicSimLab** for simulation.

### 2. PicSimLab Simulation
1. Open PicSimLab and load the STM32F103C8T6 board configuration.
2. Load the compiled firmware binary.
3. Run the simulation. It streams telemetry over a virtual/physical UART.

### 3. Python Dashboard
Install dependencies:
```bash
pip install -r requirements.txt
```

Run connected to real/simulated hardware:
```bash
python python/ev_dash.py --port COM3
```

Or run in standalone demo mode (no hardware required):
```bash
python python/ev_dash.py --demo
```

## Telemetry Protocol

The STM32 sends two UART lines repeatedly, parsed by the dashboard:

| Field | Meaning |
|---|---|
| SPD | Speed (km/h) |
| SOC | State of charge (%) |
| TRQ | Motor torque (Nm) |
| TMP | Motor temperature (°C) |
| RNG | Estimated range (km) |
| ACC / BRK | Accelerator / brake pedal (%) |
| F / L / R | Front / left / right obstacle distance (cm) |
| TTC | Time-to-collision (s) |
| COL | Collision alert level |
| BSD | Blind-spot detection (left, right) |
| ALM | Alarm severity (0 = none, 3 = critical) |
| FLT | Fault code (hex) |

## Author

**Vishala Valige**
[LinkedIn](https://www.linkedin.com/in/valige-vishala-6b49102a2) · vishalavalige@gmail.com

## License

This project is for academic/internship purposes.
