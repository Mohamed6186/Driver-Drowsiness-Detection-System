# Smart Driver Drowsiness Detection System

A Computer Vision-based system designed to monitor driver eye activity and detect signs of drowsiness in real time.

## Project Overview

The system uses an external camera to monitor the driver's face and eyes. When prolonged eye closure is detected, the system triggers visual and audio alerts to warn the driver.

## Key Features

- Real-time Face Detection.
- Eye State Detection (Open / Closed).
- Eye Aspect Ratio (EAR) calculation.
- Drowsiness Detection based on eye closure duration.
- Real-time visual alerts using bounding boxes.
- Hardware alerts using LCD, LED, and Buzzer.

## Technologies

**Software**
- Python
- OpenCV
- MediaPipe
- NumPy

**Hardware**
- External USB Camera
- Raspberry pi
- LCD Display
- Red LED
- Buzzer

## System Architecture

External Camera -> Computer Vision Processing -> Drowsiness Detection -> Raspberry pi -> Hardware Alerts

## Project Status

🚧 Currently under development.

## Future Improvements

- Yawning Detection.
- Head Pose Estimation.
- Enhanced Drowsiness Detection.
