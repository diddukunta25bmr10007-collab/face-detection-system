# Real-Time Face Detection System

A real-time face detection application developed using Python and OpenCV's Haar Cascade classifier.

## Features

- Real-time webcam face detection
- Detects multiple faces
- Draws bounding boxes around detected faces
- Displays the number of detected faces
- Simple and lightweight computer vision application

## Technologies Used

- Python
- OpenCV
- Haar Cascade Classifier

## How It Works

The application captures live video from a webcam using OpenCV. Each frame is converted to grayscale and processed using OpenCV's Haar Cascade face detection classifier.

When a face is detected, the system draws a bounding box around it and displays the total number of detected faces.

## Installation

```bash
pip install -r requirements.txt
