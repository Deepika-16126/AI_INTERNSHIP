# Week 4 — Car Detection Dataset Creation

## Objective

Created a custom YOLO-compatible dataset for vehicle detection using manually annotated road traffic images.

## Dataset Preparation

* Extracted image frames from traffic videos using ffmpeg.
* Split dataset into train and validation sets.
* Organized images into YOLO directory structure.

## Annotation

* Used Label Studio for manual annotation.
* Annotated bounding boxes for vehicle classes.
* Exported annotations in YOLO object detection format.

## Dataset Structure

* images/train
* images/val
* labels/train
* labels/val
* data.yaml

## Output

Generated a complete labeled dataset ready for YOLO training and object detection tasks.

## Tools Used

* ffmpeg
* Label Studio
* YOLO Format
* Python
