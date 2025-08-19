# Planet Simulator

Author: Keanan Scarbro
Initial Development Date: 8/16/2022 <br>

___
## Overview
This program is a sandbox environment for exploring orbital mechanics. It models Newtonian gravity using the Euler integration method and provides both data output and an interactive interface. The simulator runs in a Pygame window where users can create planets and apply forces by dragging with the mouse.

Three modes of operation are supported:
1. Simulation mode - Runs a preconfigured system and outputs data/plots of trajectories
2. Interactive mode - Create and manipulate planets in real time
3. Hybrid mode - Interactive simulation with trajectory data output
___
## Installation:
Clone the repository:
```bash
git clone https://github.com/KSHobbyProjs/planet_simulator.git"
```
Install dependencies:
```bash
pip install matplotlib pygame pandas
```
___
## Usage
1. Configure simulation settings in `config.txt`.
2. Run the program with:
```bash
python main.py
```
3. Depending on the mode selected, data files and simulation states will be written to `output/` and `restart/` respectively.
### Configuration (`config.txt`)
- `NAME`: Simulation name
- `RESTART`: Dump file to restart from, or `none`
- `OUTPUT`: Output frequency in days
- `DUMP`: Dump frequency in days
- `DURATION`: Total simulation time in days
- `DIMENSION`: 2D or 3D
- `MODE`: 1 (data only), 2 (interactive only), or 3 (hybrid)
### Output
- `.dat` files contain time, position, and velocity data (ordered in columns)
- `.hst` files log diagnostic information
- Dump files (`.pkl`) in `restart/` allow resuming simulations
See the README's extended sections for file format details.
___
## Notes on Physics & Scaling
- Gravitational forces are computed with real planetary paramters.
- Orbital distances in interactive mode are scaled by `100/AU` to fit the window.
- Planet radii are scaled by an internal function (`_rad_scaling`) to remain visible in the window.
- Collisions are determined by scaled radii.
- The timestep defaults to 1 day and can be changed in `constants.py`.
- Screen resolution for Interactive mode can also be adjusted in `constants.py`.

The program is configured with `config.txt`, and the program is run with `main.py`. Data on planet positions and velocities over time is printed in the form of .dat files into an `output` directory. Dump files are printed as .pkl files into the `restart` directory; these files allow you to start a new simulation from a save point of a previous simulation. 

