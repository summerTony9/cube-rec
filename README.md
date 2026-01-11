# Magic Cube Recon

A Python-based project to recognize a Rubik's Cube via webcam, create a digital twin, and analyze solving steps (CFOP) in real-time.

## Features
- **Real-time Recognition**: Uses Computer Vision to detect cube state.
- **Digital Twin**: 3D visualization of the cube synchronized with the physical one.
- **Smart Timer**: Automatic timing for CFOP splits (Cross, F2L, OLL, PLL).

## Setup
1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Run the main application:
   ```bash
   python main.py
   ```

## Development
See [architecture_plan.md](architecture_plan.md) for the technical design.
