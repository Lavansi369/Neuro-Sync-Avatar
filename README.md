# Neuro-Sync-Avatar
# Neuro-Sync Avatar: Audio-Driven Facial Animation

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-1.12%2B-red)
![Status](https://img.shields.io/badge/Status-Refactoring-orange)
![License](https://img.shields.io/badge/License-MIT-green)

Overview

Neuro-Sync Avatar is a generative AI pipeline designed to synthesize photorealistic talking-head videos from a single static image and an arbitrary audio input. 

This project implements a GAN-based architecture (inspired by Wav2Lip) to synchronize lip movements with speech audio. By utilizing a pre-trained lip-sync expert discriminator, the model minimizes the synchronization loss between audio phonemes and visual lip movements, ensuring high temporal consistency and realistic facial expressions.

 Features

Audio-Visual Synchronization: Generates accurate lip movements aligned with input speech.
One-Shot Generation:Requires only a single reference image (identity) and an audio file (driving signal).
GAN-Based Architecture: Uses a generator-discriminator setup to ensure sharp, realistic video output.
Post-Processing: Integrated FFmpeg pipeline for frame stitching and audio merging.

 Tech Stack

Deep Learning: PyTorch, TorchVision
Computer Vision: OpenCV (cv2), Face Detection
Audio Processing:Librosa, FFmpeg
Model Architecture:Wav2Lip (Generator & Discriminator)

 Current Status & Usage

"Status: Code Refactoring & Cleanup"

The core experimentation and model inference were build in local Jupyter Notebooks. I am currently refactoring the codebase into a modular Python package for ease of use. 

The full source code, including the inference script and pre-trained checkpoints, will be added to this repository soon.

 Planned Updates
- [x] Core GAN Implementation
- [x] Audio-Visual alignment pipeline
- [ ] Code modularization and cleanup (In Progress)
- [ ] Streamlit Web UI for easy demo
- [ ] Docker containerization

References

This implementation is heavily inspired by the research paper:
A Lip Sync Expert Is All You Need for Speech to Lip Generation In The Wild (Wav2Lip).

Author

Lavansi Chawda Computer Science Engineering
