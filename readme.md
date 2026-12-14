# Ski Trajectory Analysis with MovingPandas

This is a  short tutorial walking through how to load a GPX workout route, clean GPS outliers, compute movement metrics (distance, duration, speed, and stops), and plot the path colored by speed over a satellite basemap. It was made for the course GIS analysis techniques 2 at the University of Graz.

## Tutorial Overview

This repository accompanies a 3–5 minute video walkthrough and Jupyter Notebook built around `ski_track.ipynb`.
It focuses on one end-to-end workflow:

- Wrap GPS track points into a `MovingPandas` `Trajectory`
- Remove unrealistic GPS speed spikes with `OutlierCleaner`
- Compute speed (`km/h`) and detect stops with `TrajectoryStopDetector`
- Print summary statistics and render a speed-colored map over an Esri satellite basemap using `contextily`

## Dataset & Things to Watch Out For

The script expects a GPX file set via `GPX_FILE` (for example, `route.gpx`).

## How to Run

1. **Clone the repository and open a terminal in the project folder:**
   ```bash
   git clone https://github.com/lordlolo111/GAT_2_Video_Ski_Track.git
   cd <your-repo-folder>
   ```

2. **Create and activate a virtual environment (recommended):**
   ```bash
   python -m venv .venv
   source .venv/bin/activate   # On Windows: .venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
 

4. **Set your GPX path and run the notebook:**
   Open `ski_track.ipynb` in Jupyter / VS Code, verify `GPX_FILE` points to a valid `.gpx` file, and run all cells.
