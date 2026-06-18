# MorpholoBee 🐝  
**Geometric surrogates for region-resolved insect wing aeroelastic inference from landmark geometry (video or pose data-only).**

MorpholoBee is a MATLAB workflow that turns tracked wing landmarks (e.g., DeepLabCut keypoints) into **local, triangle-based geometric surrogates** of deformation and aeroelastic load sensitivity. The goal is a practical, noninvasive “first-pass scan” of wing mechanics from video. But beyond wings, this could be used for analysis of any membranous structures for which you have time-varying pose or video data for and can reliably discretize and track moving discretized features.

This code accompanies the manuscript (direct submission):  
**Nnoka, C., Fernandes, C. F., & Bayandor, J.** *Prescient insect wing aeroelastics from noninvasive, ultralow-cost geometric surrogates.* **PNAS** (2026), submitted.

> **Archive vs. live development**  
> The Zenodo DOI at the end corresponds to the **archived release** used for the PNAS submission.  
> This GitHub repository hosts ongoing updates (e.g., future GUI/App versions).

> _written by Chi Nnoka (June 11, 2026)_

---

## Package contents (this repo)

- `README.md` (this file)
- `MorpholoBee.zip` containing:
  - `MorpholoBee.m` (main script, which is very well-commented already in fact!)
  - `calibrateScale.m` (milimeter/pixel calibration helper)
  - `trioLookup.m` (triad utility)
  - `visualizeVisiblePoints3D.m` (optional movie visualizer for helpful quality control: points/outline/trails)

---

## What it computes

Given time-resolved landmark tracks, _MorpholoBee_ creates functionally motivated triangles (hereafter
referred to as geometric surrogates) from sets of three landmark points across the wing or membrane structure and
tracks their geometry and computes useful parameters:

- Area, perimeter
- Aspect ratio, compactness, internal-angle dispersion
- Second-moment proxy (geometry-only) / size-free moment
- Triangle centroid kinematics (velocity/acceleration)
- Relative dynamic-pressure proxy, $\(\tilde{q}\)$ and an aeroelastic load-sensitivity index $\(\kappa\)$ which is the slope of the distribution of $\tilde{J}$ vs. $\tilde{q}$.

---

## Requirements

- MATLAB (recent versions recommended)
- **Optional:** Statistics and Machine Learning Toolbox (`robustfit`).  
  If unavailable, you can switch to `polyfit` (or a simple linear fit) for slope estimation.

---

## Input CSV format

Column 1 is **time** (or frame index). Remaining columns repeat per landmark as either:

- **2D:** `(x, y, likelihood)`  
- **3D:** `(x, y, z, likelihood)`

So if your data file on the positions of a discretized wing or membrane has 3D data for 5 points on your surface, you'd have a file with time as the first column, and then x, y, z, and likelihood values in that order and repeated by the number of points which would be 5 in this example. Thus, youd have 1 + 20 coulmns of data; and the rows woud be your time series so that length would depend on how long your video clips (or positions sets) are.

Set `data_dim = 2` or `3` in the script to match your file.

---

## Calibration (mm/px)

If you want real units:

1) Save an image frame containing a known distance.
2) Run:
```matlab
[s, info] = calibrateScale('pathToFrame.png', knownDistance_mm);
```
3) Set in `MorpholoBee.m`:
```matlab
units = "real"; % s = <mm_per_pixel>;
```

If you do not have calibration:
```matlab
units = "pixels";
```

---

## Quick start

1) Unzip `MorpholoBee.zip` into a folder on your MATLAB path.

2) Open `MorpholoBee.m` and set the user parameters near the top:
- `units` → `"pixels"` or `"real"` (if `"real"`, provide calibration value `s`. See code comments in main script, `MorpholoBee.m` for more.)
- `results_format` → `"plain"` or `"normalized"`
- `flightMode_name` → the name you want to save the flight sequence you're analyzing as
- `sequence_secs` → your flight sequence total time, in seconds (for real-world time scaling)
- `csv_file_path` → the file path to your landmark CSV set
- `thr` → likelihood threshold (e.g., 0.10)
- `data_dim` → `2` or `3`
- `trios` → your own defined list of trios/triads (sets of 3 points) that define the different triangles spanning your multi-point membrane you're analyzing. So if your membrane has 20 points tracked and you want to make sense of that data, you could choose to make triangles across trios "1-13-9" or "20-4-7" or whatever combination effectively lets you cover an area of your surface that you want to investigate. The choice is yours!

> Optionally, you can also choose to run the 3D visualizer I made to help visualize the dynamic point cloud over your time series (it's a crude visualizer but I tried to make it nice! Sorry in advance lol). See the `playViz3D` variable and accompanying variables in that little section for more. 

> Furthermore, the critical data automatically get saved from the analysis run neatly to structs I made. But if you want the additional option to write them to custom directories (named by the filename you set) along with complimentary saving of vector files of the figures made from the geometric analyses, then check out the saving section of the preamble of the code for more details on whether you want to flip that switch on or not (see variables `gotData` and `gotFigs`).

3) Run `MorpholoBee.m`.
> That's all folks! At least for the typical usage of the main script. Feel free to read through all of it if you like as it is very well commented to allow for understanding and manipulation if you want to do fun things with the code like try using different shapes for your surrogates or try using different geometrical and environmental parameters in order to study different physical properties on your structure of interest. Happy hunting o7
---


## Optional QC visualizer (sanity checking)

The visualizer can display visible points over time and optionally:
- connect an outline (e.g., wing margin indices)
- show short trails

Example call (inside `MorpholoBee.m`):
```matlab
visualizeVisiblePoints3D(realworldTime, X, Y, Z, L, thr, units, s, saveViz3D, vizOutfile, vizFps, ...
    'ConnectOutline', true, ...
    'OutlineIdx', [1 2 3 4 5 6], ...
    'TrailLen', 12, ...
    'ShowPoints', true);
```

---

## How to cite this research

### Primary Citation
If you use this work, the data, or the core methodology in your research, please cite our primary paper:

> Nnoka, C., Fernandes, C. F., & Bayandor, J. (2026). *Prescient insect wing aeroelastics from noninvasive, ultralow-cost geometric surrogates.* **PNAS**, submitted.

### Software Citation
Additionally, if you specifically use or modify the `MorpholoBee` software package, you can also cite the specific code repository release:

> Nnoka, C. (2026). MorpholoBee v1.0.0: Code, landmark datasets, and videos for geometric-surrogate analysis of insect wing aeroelasticity (1.0.0). Zenodo. https://doi.org/10.5281/zenodo.20685593

---

## License
Apache-2.0.

---

## Contact
> Chi Nnoka: `chi.evolves@gmail.com`
