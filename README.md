# Campus helmet detection

A computer vision system that spots motorcycle riders without helmets at a campus gate and alerts safety staff. Individual 12-week project for the Computer Vision course (AI for Campus Safety) at KMITL.

**Status:** Week 2, proposal. No model has been trained yet.

## Scope

- Two classes: with helmet, without helmet
- One camera, one gate, daylight
- Drivers and passengers
- A guard decides what to do. The system never identifies or penalizes anyone.

## How it will work

1. Read video from a gate camera or an uploaded clip (OpenCV)
2. Detect heads with and without helmets (fine-tuned YOLOv8 nano), and motorcycles (pre-trained YOLOv8)
3. Track each rider's head across frames (ByteTrack)
4. Ignore people who are not on a motorcycle. Alert when at least 5 of the last 10 frames show no helmet
5. Show the alert, a blurred snapshot and counts (Streamlit)

## Data

| Dataset | Size | License | Role |
|---|---|---|---|
| [Helmet and no helmet rider detection](https://universe.roboflow.com/gw-khadatkar-and-sv-wasule/helmet-and-no-helmet-rider-detection) by GW Khadatkar and SV Wasule | 1,533 images | CC BY 4.0 | Training and baseline |
| [Motorcycle Helmet Detection Dataset](https://universe.roboflow.com/mapua-university/motorcycle-helmet-detection-dataset) by Mapua University | 1,649 images | CC BY 4.0 | Extra, after new head boxes are drawn |
| [HELMET dataset](https://doi.org/10.17605/OSF.IO/4PWJ8) by H. Lin and F. W. Siebert | 910 clips | CC BY 4.0 | Backup, tracking tests |

Datasets are not stored here. Campus images are private and must never be committed.

## Targets

| Measure | Target |
|---|---|
| mAP@50, public test set | 0.80 or higher |
| Recall, "without helmet" | 0.80 or higher |
| mAP@50 drop on campus images | 0.10 or less |
| Speed on a laptop | 10 frames per second or more |

## Roadmap

- [ ] Week 2: proposal and literature review
- [ ] Week 4: dataset and baseline model
- [ ] Week 7: improved model and error analysis
- [ ] Week 10: working prototype
- [ ] Week 12: final demo, report and defense

## Related work

- Siebert and Lin, 2020. [Detecting motorcycle helmet use with deep learning](https://doi.org/10.1016/j.aap.2019.105319)
- Lin et al., 2020. [Helmet use detection of tracked motorcycles using CNN-based multi-task learning](https://doi.org/10.1109/ACCESS.2020.3021357)
- Aboah et al., 2023. [Real-time multi-class helmet violation detection using few-shot data sampling technique and YOLOv8](https://arxiv.org/abs/2304.08256)
