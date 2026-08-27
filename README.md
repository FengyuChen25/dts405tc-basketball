# YOLO Dataset README

## Overview

This dataset is provided for YOLO-style object detection.

Current structure:

```text
dataset/
├─ train/
│  └─ clip1.zip
└─ test/
   ├─ clip2.zip
   ├─ clip3.zip
   └─ clip4.zip
```

After extraction, each clip usually contains:

```text
clipX/
├─ classes.txt
├─ notes.json
├─ images/
└─ labels/
```

## Classes

The class order is:

```text
0 player
1 ball
2 referee
3 others
```

Keep this order unchanged in all YOLO configs and labels.

## Label Format

Each image should match one label file with the same base name:

```text
images/0001.jpg
labels/0001.txt
```

YOLO label format:

```text
class_id x_center y_center width height
```

The coordinates are normalized values.

## Recommended YOLO Layout

For training, reorganize the extracted data into a standard YOLO structure:

```text
basketball_yolo/
├─ images/
│  ├─ train/
│  ├─ val/
│  └─ test/
├─ labels/
│  ├─ train/
│  ├─ val/
│  └─ test/
└─ data.yaml
```

Suggested usage for this dataset:

- use `clip1` for `train` and `val`
- use `clip2`, `clip3`, and `clip4` for `test` or extra evaluation

## Example `data.yaml`

```yaml
path: E:/dataset/basketball_yolo
train: images/train
val: images/val
test: images/test

names:
  0: player
  1: ball
  2: referee
  3: others
```

## Training

Example with Ultralytics YOLO:

```bash
yolo detect train data=E:/dataset/basketball_yolo/data.yaml model=yolov8n.pt epochs=50 imgsz=640
```

## Evaluation

Example evaluation command:

```bash
yolo detect val model=runs/detect/train/weights/best.pt data=E:/dataset/basketball_yolo/data.yaml
```

Common reported metrics:

- `Precision`
- `Recall`
- `mAP@0.5`
- `mAP@0.5:0.95`

## Notes

- Ignore or remove files starting with `._`; they are usually macOS metadata files.
- Make sure every image has a matching label file.
- Some clips contain `.jpg` images, while `clip4` includes `.png` images.
- Keep image and label file names strictly aligned.
