# EV ADAS Dashboard

An Advanced Driver Assistance System (ADAS) dashboard project for EVs, combining embedded firmware simulation with a real-time Python-based visualization dashboard.

## Overview

This project simulates and monitors ADAS-related parameters on an STM32F103C8T6 microcontroller, using PicSimLab for hardware simulation and a Python dashboard for live data visualization and monitoring.

## Tech Stack

- **Microcontroller:** STM32F103C8T6 (Blue Pill)
- **Firmware IDE:** STM32CubeIDE
- **Configuration:** STM32CubeMX (`ev_dash.ioc`)
- **Simulation:** PicSimLab
- **Dashboard:** Python

## Project Structure 
## How to Run

### 1. Firmware (STM32CubeIDE)
1. Open STM32CubeIDE.
2. Import this project via **File → Open Projects from File System**.
3. Build the project.
4. Flash to an STM32F103C8T6 board, or run it in **PicSimLab** for simulation.

### 2. PicSimLab Simulation
1. Open PicSimLab.
2. Load the board configuration matching the STM32F103C8T6 setup.
3. Load the compiled firmware binary from the `Debug/` or `Release/` build output.
4. Run the simulation.

### 3. Python Dashboard
1. Navigate to the `python/` folder:
```bash
   cd python
```
2. Install any required dependencies (add a `requirements.txt` if not already present):
```bash
   pip install -r requirements.txt
```
3. Run the dashboard:
```bash
   python ev_dash.py
```

## Features

- Real-time sensor/parameter monitoring via simulated STM32 hardware
- Live dashboard visualization built in Python
- Modular firmware structure using STM32 HAL drivers

## Author

**Vishala Valige**

## License

This project is for academic/internship purposes.
