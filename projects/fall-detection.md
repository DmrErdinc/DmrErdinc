# Video-Based Fall Detection — YOLOv9 + LSTM

**Academic computer vision / deep learning project**

## Problem

Identify potential fall events in video by analysing how detected human features change over time rather than relying only on individual frames.

## Approach

- Dataset: Le2i fall detection videos.
- Feature extraction: YOLOv9-based object detection and frame-level features.
- Temporal modelling: LSTM trained on sequences of 30 frames.
- Application layer: Python and FastAPI prototype.

```mermaid
flowchart LR
    A[Video frames] --> B[YOLOv9 feature extraction]
    B --> C[30-frame sequences]
    C --> D[LSTM classifier]
    D --> E[Fall / normal prediction]
```

## Engineering considerations

A key challenge is ensuring training-time features and live inference features use the same representation and preprocessing. False alarms, missed events, and evaluation across independent videos need careful investigation before any real-world deployment.

## Status

Model training was performed as part of the academic project. This is a portfolio case study, not a source-code release or a validated medical or emergency monitoring product. Original code, model weights, dataset and reproducible evaluation artifacts are not included here.

[Back to profile](../README.md)
