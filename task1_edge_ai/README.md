# Task 1: Edge AI Prototype

## Overview
This task implements a lightweight image classification model for recognizing recyclable items, demonstrating Edge AI capabilities through TensorFlow Lite optimization.

## Objectives
- Train a lightweight CNN model for recyclable waste classification
- Convert the model to TensorFlow Lite format
- Test and evaluate model performance
- Demonstrate Edge AI benefits for real-time applications

## Dataset
**Recyclable Items Categories:**
- Cardboard
- Glass
- Metal
- Paper
- Plastic
- Trash (non-recyclable)

## Model Architecture
- Base: MobileNetV2 (efficient for edge devices)
- Custom classification head
- Optimized for low-latency inference

## Files
- `edge_ai_prototype.ipynb` - Main implementation notebook
- `data/` - Dataset directory (images organized by category)
- `models/` - Saved models (TensorFlow and TFLite formats)

## Results
Results including accuracy metrics, model size comparisons, and inference time benchmarks are documented in the notebook.

## How to Run
1. Install dependencies: `pip install -r ../requirements.txt`
2. Open and run `edge_ai_prototype.ipynb`
3. Follow the notebook sections sequentially

## Edge AI Benefits
- **Low Latency**: On-device inference eliminates network delays
- **Privacy**: Data processed locally, no cloud transmission
- **Reliability**: Works offline, no internet dependency
- **Cost-Effective**: Reduces cloud computing costs
- **Energy Efficient**: Optimized models consume less power
