# DTS405TC Coursework 2 — Basketball Computer Vision Pipeline

YOLO-based detection of players, ball and referee on basketball videos, with homography-based court mapping and a full video processing pipeline. See `code/` for the main notebook and run instructions.

## Structure

```
code/
├── README.md                     # setup & how to run
├── basketball_pipeline.ipynb     # main notebook (full pipeline)
├── select_reference_points.ipynb # helper to pick court reference points
└── reference_points.json         # points selected from the demo video
```

## Data (not in this repository)

The original dataset (~14 GB of video clips, images and YOLO labels), the demo video, trained weights and output artifacts are course-provided / generated locally and are **not included** in this repo (see `.gitignore`). To reproduce:

1. Place the dataset at `basketball_yolo/` (repo root), in the standard YOLO layout (`images/` + `labels/`, split into `train`/`val`/`test`).
2. Place the demo video at the repo root as `Demo Video.mp4`.
3. Outputs are written to `output/`; the pretrained `yolo11n.pt` downloads automatically via Ultralytics.

Class order: `0 player, 1 ball, 2 referee, 3 others` (the dataset has no hoop class — see `code/README.md`).
