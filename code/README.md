# DTS405TC Coursework 2 — Basketball Computer Vision Pipeline

## Environment Setup

```bash
# Activate the basketball conda environment
conda activate basketball

# Verify installation
python -c "import torch; import ultralytics; import cv2; print('OK')"
```

## Dependencies

- **Python:** 3.12
- **PyTorch:** 2.12.0 (CPU)
- **Ultralytics:** 8.4.61
- **OpenCV:** 4.13.0
- **NumPy, Matplotlib, Scikit-learn, Seaborn, Pandas**

All packages are pre-installed in the `basketball` conda environment on D drive.

## File Structure

```
code/
├── README.md                        # This file
├── basketball_pipeline.ipynb        # Main notebook (full pipeline)
└── select_reference_points.ipynb   # Helper to pick homography reference points
```

## How to Run

### Step 1: Select Reference Points

**Critical:** Before running the full pipeline, you must select proper court reference points
from the demo video for homography computation (`Demo Video.mp4`, not included in this repo —
see root README):

```bash
jupyter notebook select_reference_points.ipynb
```

This opens the demo video and lets you click on 4-6 clear court markings (line intersections,
free-throw corners, etc.). The coordinates are saved to `reference_points.json`.

### Step 2: Run the Notebook

```bash
jupyter notebook basketball_pipeline.ipynb
```

Execute cells in order. Key sections:

1. **Cells 1-2:** Environment setup & imports
2. **Cells 3-5:** Dataset exploration & visualization
3. **Cells 6-9:** YOLO training (Task 1)
4. **Cells 10-13:** Model evaluation (mAP, F1, Precision, Recall)
5. **Cells 14-16:** Homography implementation (Task 2)
6. **Cells 17-19:** Full pipeline on demo video

### Step 3: Quick Test (Skip Training)

If you want to skip training and just test the pipeline, use a pretrained YOLO model:

```python
# In the notebook, replace the trained model with:
model = YOLO("yolo11n.pt")  # Pretrained COCO weights
```

Note: COCO-pretrained model does NOT detect "referee" or "others" — it will only detect
"person" (player) and "sports ball" (basketball). For full functionality, complete training.

## Dataset

- **Source:** `../basketball_yolo/` (relative to `code/`; the dataset itself is not in this repo)
- **Classes:** player(0), ball(1), referee(2), others(3)
- **Train:** 400 images (clip1, 80%)
- **Val:** 100 images (clip1, 20%)
- **Test:** 1499 images (clip2 + clip3 + clip4)

## Known Issue: Hoop Detection

The coursework requires detecting Players, Basketball, and **Hoop**, but the provided dataset
only annotates: player, ball, referee, others. There is no "hoop" class in the training data.

**Workaround options:**
1. Manually annotate hoop bounding boxes in the training images
2. Use a separate pretrained model for hoop detection
3. Treat the backboard area as a fixed reference region (since hoops don't move)

## Output Files

All outputs are saved to `../output/` (relative to `code/`):
- `training_curves.png`: Loss & metric curves
- `evaluation_metrics.png`: Bar chart of test set metrics
- `detection_results.png`: Sample detection visualizations
- `court_template.png`: The basketball court minimap template
- `pipeline_demo.png`: Single-frame pipeline demo
- `basketball_pipeline_output.mp4`: Full processed video
