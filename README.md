# Table Tennis Spatial AI & Match Scouting System

An open-source, 100% software-based computer vision and physics pipeline for automated table tennis match analysis, tactical scouting, and stroke biomechanics—powered by single-camera smartphone footage (1080p 120fps).

## Overview
Instead of expensive multi-camera setups or specialized sensors, this system uses a single tripod-mounted smartphone capturing both sides of the table to extract match intelligence from raw training sessions:
1. **Rally Segmentation:** Automatically strips away dead time (ball picking, toweling) so deep learning models only run on active rallies.
2. **Spatial 3D Court Calibration:** Maps 2D pixel coordinates onto official ITTF table dimensions ($2.74\text{m} \times 1.525\text{m}$, net height $15.25\text{cm}$) via 4-point perspective homography.
3. **High-Speed Ball Tracking & Spin Physics:** Tracks the 40mm ball at 120fps and fits aerodynamic projectile trajectories (gravity, drag, and Magnus lift) to estimate ball speed ($\text{km/h}$), net clearance, bounce locations, and topspin vs. backspin curvature.
4. **Player Biomechanics:** Uses MediaPipe Pose to analyze hip recovery, shoulder rotation, and contact timing for both players.
5. **Tactical Scouting Report:** Aggregates rally outcomes into actionable feedback—highlighting personal stroke adjustments and opponent directional/spin weaknesses.

## Repository Structure
```text
├── CLAUDE.md                 # Project architecture & hardware rules for Claude Code
├── pyproject.toml            # Python dependencies managed via uv
├── data/                     # Local video clips & outputs (gitignored)
│   ├── raw/                  # Input 1080p 120fps .MOV / .mp4 recordings
│   └── processed/            # Segmented rallies & JSON trajectory logs
└── src/
    ├── calibration/          # 4-point table corner selection & homography mapping
    ├── tracking/             # Rally segmentation & TrackNetV3 / YOLO + Kalman tracking
    ├── physics/              # 3D trajectory fitting, speed, net clearance & spin estimation
    ├── biomechanics/         # MediaPipe Pose extraction & footwork recovery metrics
    └── scouting/             # Heatmaps, pattern mining & match scouting report generator
