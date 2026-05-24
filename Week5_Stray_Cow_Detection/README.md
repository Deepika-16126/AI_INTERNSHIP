# Week 5 — Stray Cow Detection using YOLOv8

## Problem Statement

Developed a Computer Vision pipeline for detecting stray cows on roads using a custom-trained YOLOv8 model. The objective was to simulate a road safety application capable of identifying animals in traffic environments.

## 05WT1 — Dataset Creation & Annotation

* Selected a real-world road traffic video containing stray cows.
* Extracted image frames using ffmpeg at 5 FPS.
* Split frames into train, validation, and test datasets.
* Annotated cow bounding boxes using Label Studio.
* Exported labels in YOLO object detection format.

## 05WT2 — Preprocessing

* Resized all dataset images using ffmpeg while preserving aspect ratio.
* Created YOLO-compatible dataset structure.
* Configured training using data.yaml.

## 05WT3 — Training

* Fine-tuned a pretrained YOLOv8 model on the custom dataset.
* Monitored training and validation metrics including:

  * box loss
  * precision
  * recall
  * mAP
* Generated custom-trained weights (`best.pt`).

## 05WT4 — Inference & Evaluation

* Ran inference on unseen test images and road video footage.
* Detected stray cows with bounding boxes and confidence scores.
* Experimented with confidence thresholds to reduce false positives.

## 05WT5 — Final Detection Video

* Generated annotated output video using the trained YOLOv8 model.
* Produced a demo showcasing real-time stray cow detection.

## Tools Used

* Python
* ffmpeg
* Label Studio
* Ultralytics YOLOv8
* OpenCV
