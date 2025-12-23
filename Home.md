# PPG Peak Detection on FPGA

This project implements a low latency, hardware-accelerated peak detection system for Photoplethysmography (PPG) signals. Developed as part of the CS4363 - Hardware Description Languages module at the University of Moratuwa, the system addresses the critical need for real-time physiological monitoring with minimal latency and high energy efficiency.

## Project Overview

## What is Photoplethysmography (PPG)?

Photoplethysmography (PPG) is a non-invasive optical technique used to detect volumetric changes in blood within the microvascular tissue bed. 

## Motivation

### Why FPGA for PPG Signal Processing?

1. Processing Latency
2. Power Consumption
3. Privacy and Security
4. Deterministic Performance

## Project Goals

This project aims to:

1. Design a Modular Signal Processing Pipeline
2. Achieve Real-Time Performance
3. Optimize Resource Utilization
4. Validate Against Reference Implementations
5. Enable Hardware Deployment


## Application Scenarios

- Wearable Health Monitors
- Medical Devices
- Research Platforms



## System Requirements

### **Hardware**
- Xilinx Basys3 FPGA board (Artix-7 family)
- MAX30102 PPG sensor module
- I2C connections (SDA, SCL)
- Power supply (USB or external)

### **Software Tools**
- **GHDL**: Open-source VHDL simulator
- **GTKWave**: Waveform viewer for debugging
- **Vivado/ISE**: FPGA synthesis and implementation
- **Python 3.x**: Reference implementation and validation
- **NumPy/SciPy**: Numerical processing and filter design
- **Matplotlib**: Visualization and analysis
