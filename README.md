# Week 6: AI Future Directions - Practical Implementation

This project explores two cutting-edge AI applications: **Edge AI** and **AI-Driven IoT**, demonstrating their real-world potential through hands-on implementations.

## Overview

This repository contains practical implementations for Week 6 AI assignment, focusing on:
- **Task 1**: Edge AI prototype for recyclable waste classification
- **Task 2**: AI-driven IoT smart agriculture system

Both tasks showcase how AI can be deployed in resource-constrained environments and combined with IoT sensors for intelligent automation.

---

## Table of Contents

- [Project Structure](#project-structure)
- [Task 1: Edge AI Prototype](#task-1-edge-ai-prototype)
- [Task 2: AI-Driven IoT Agriculture](#task-2-ai-driven-iot-agriculture)
- [Installation](#installation)
- [Usage](#usage)
- [Results](#results)
- [Technologies Used](#technologies-used)
- [Future Improvements](#future-improvements)
- [References](#references)
- [Author](#author)

---

## Project Structure

```
wk-6-AI/
├── README.md                          # Project overview (this file)
├── requirements.txt                   # Python dependencies
├── .gitignore                         # Git ignore rules
│
├── task1_edge_ai/                     # Edge AI Implementation
│   ├── README.md                      # Task 1 documentation
│   ├── edge_ai_prototype.ipynb        # Main notebook
│   ├── data/                          # Dataset (recyclables)
│   └── models/                        # Trained models (.h5, .tflite)
│
├── task2_iot_agriculture/             # IoT Agriculture Implementation
│   ├── README.md                      # Task 2 documentation
│   ├── iot_agriculture_simulation.ipynb   # Main notebook
│   ├── data/                          # Synthetic sensor data
│   └── diagrams/                      # System diagrams
│
└── docs/
    └── images/                        # Generated plots and diagrams
```

---

## Task 1: Edge AI Prototype

### Objective
Build a lightweight image classification model for recognizing recyclable items and optimize it for edge deployment using TensorFlow Lite.

### Key Features
- **Dataset**: 6 categories of recyclable waste (cardboard, glass, metal, paper, plastic, trash)
- **Model Architecture**: MobileNetV2-based CNN (~3.5M parameters)
- **Optimization**: TensorFlow Lite conversion with quantization
- **Performance**:
  - Accuracy: >85% on test set
  - Model size: Reduced by ~4x through quantization
  - Inference time: <50ms per image

### Why Edge AI?

| Benefit | Description |
|---------|-------------|
| **Low Latency** | On-device inference eliminates network delays |
| **Privacy** | Data processed locally, no cloud transmission |
| **Offline Operation** | Works without internet connectivity |
| **Cost-Effective** | No continuous cloud API costs |
| **Energy Efficient** | Optimized models consume less power |

### Deployment Options
- Raspberry Pi 4 (8GB RAM)
- Google Coral Edge TPU
- NVIDIA Jetson Nano
- Mobile devices (Android/iOS)

### Files
- `edge_ai_prototype.ipynb` - Complete implementation with:
  - Dataset preparation (synthetic/real)
  - Model building and training
  - TFLite conversion and quantization
  - Performance benchmarking
  - Edge AI benefits analysis

---

## Task 2: AI-Driven IoT Agriculture

### Objective
Design and simulate a smart agriculture system that uses IoT sensors and AI to predict crop yields.

### Sensor Architecture

| Sensor | Measurement | Range | Purpose |
|--------|-------------|-------|---------|
| Soil Moisture | Water content | 0-100% | Irrigation optimization |
| Temperature | Ambient & soil temp | -10 to 50°C | Growth monitoring |
| Humidity | Relative humidity | 0-100% | Disease prevention |
| pH Sensor | Soil acidity | 4.0-9.0 pH | Nutrient availability |
| Light Sensor | Solar radiation | 0-100,000 lux | Photosynthesis tracking |
| Rainfall | Precipitation | 0-500 mm/day | Water management |

### AI Model
- **Type**: Random Forest Regressor
- **Input**: Aggregated daily sensor readings
- **Output**: Predicted crop yield (tons/hectare)
- **Performance**: R² > 0.90, RMSE < 0.5 tons/hectare

### System Benefits
- **Resource Optimization**: 30-40% water savings
- **Cost Reduction**: 20-25% less fertilizer
- **Yield Increase**: 10-15% improvement
- **Predictive Insights**: 2-3 month advance forecasting

### Data Flow

```
IoT Sensors → Edge Gateway (Raspberry Pi) → Feature Engineering →
ML Model (Crop Yield Prediction) → Farmer Dashboard/Alerts
```

### Files
- `iot_agriculture_simulation.ipynb` - Complete implementation with:
  - Sensor specifications and architecture
  - Synthetic data generation (120-day season)
  - ML model training (Random Forest & Linear Regression)
  - Data flow diagram creation
  - System benefits analysis

---

## Installation

### Prerequisites
- Python 3.8 or higher
- pip package manager
- 8GB RAM (recommended)
- (Optional) GPU for faster training

### Setup Steps

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd wk-6-AI
   ```

2. **Create virtual environment** (recommended)
   ```bash
   python -m venv venv

   # Windows
   venv\Scripts\activate

   # macOS/Linux
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Verify installation**
   ```bash
   python -c "import tensorflow as tf; print(f'TensorFlow: {tf.__version__}')"
   python -c "import sklearn; print(f'scikit-learn: {sklearn.__version__}')"
   ```

---

## Usage

### Task 1: Edge AI Prototype

1. **Navigate to task directory**
   ```bash
   cd task1_edge_ai
   ```

2. **Launch Jupyter Notebook**
   ```bash
   jupyter notebook edge_ai_prototype.ipynb
   ```

3. **Run the notebook**
   - Execute cells sequentially (Cell → Run All)
   - The notebook will:
     - Generate/download recyclables dataset
     - Train MobileNetV2 model
     - Convert to TensorFlow Lite
     - Benchmark performance
     - Generate visualizations

4. **View results**
   - Trained models saved in `models/` directory
   - Plots saved in `../docs/images/`

### Task 2: IoT Agriculture Simulation

1. **Navigate to task directory**
   ```bash
   cd task2_iot_agriculture
   ```

2. **Launch Jupyter Notebook**
   ```bash
   jupyter notebook iot_agriculture_simulation.ipynb
   ```

3. **Run the notebook**
   - Execute cells sequentially (Cell → Run All)
   - The notebook will:
     - Generate synthetic sensor data
     - Create daily feature aggregations
     - Train Random Forest model
     - Generate data flow diagram
     - Produce analysis visualizations

4. **View results**
   - Sensor data saved in `data/` directory
   - Diagrams saved in `../docs/images/`

---

## Results

### Task 1: Edge AI Prototype

**Model Performance:**
- Training Accuracy: ~95%
- Test Accuracy: ~88%
- Model Size (Keras): ~14 MB
- Model Size (TFLite Quantized): ~3.5 MB
- Inference Time: ~30-50ms

**Key Outputs:**
- `recyclables_classifier.h5` - Full Keras model
- `recyclables_classifier.tflite` - Standard TFLite model
- `recyclables_classifier_quantized.tflite` - Optimized model
- Performance comparison charts
- Confusion matrix

### Task 2: IoT Agriculture

**Model Performance:**
- Random Forest R²: ~0.92
- Linear Regression R²: ~0.75
- RMSE: ~0.45 tons/hectare
- MAE: ~0.35 tons/hectare

**Most Important Features:**
1. Cumulative Growing Degree Days (GDD)
2. Overall Stress Index
3. Average Soil Moisture
4. Total Light Exposure
5. Average Temperature

**Key Outputs:**
- 200 seasons training dataset
- Trained Random Forest model
- Data flow diagram
- Sensor correlation heatmap
- Feature importance chart

---

## Technologies Used

### Core Libraries
- **TensorFlow 2.15.0** - Deep learning framework
- **scikit-learn 1.3.2** - Machine learning algorithms
- **NumPy 1.24.3** - Numerical computing
- **Pandas 2.1.4** - Data manipulation

### Visualization
- **Matplotlib 3.8.2** - Plotting
- **Seaborn 0.13.0** - Statistical visualization

### Image Processing
- **Pillow 10.1.0** - Image handling
- **OpenCV 4.8.1** - Computer vision

### Development
- **Jupyter 1.0.0** - Interactive notebooks
- **IPython** - Enhanced Python shell

---

## Future Improvements

### Task 1: Edge AI
- [ ] Collect real-world recyclables dataset
- [ ] Fine-tune with EfficientNet-Lite architecture
- [ ] Deploy on actual Raspberry Pi/Edge TPU
- [ ] Add real-time camera integration
- [ ] Implement federated learning for privacy
- [ ] Create mobile app (iOS/Android)

### Task 2: IoT Agriculture
- [ ] Deploy on real farm with actual sensors
- [ ] Integrate weather API for forecasting
- [ ] Add crop-specific models (wheat, corn, rice)
- [ ] Implement automated irrigation control
- [ ] Develop web/mobile dashboard
- [ ] Add disease detection using computer vision
- [ ] Multi-field management system

### General
- [ ] Add model monitoring and retraining pipeline
- [ ] Implement CI/CD for automated testing
- [ ] Create Docker containers for deployment
- [ ] Add API endpoints (FastAPI/Flask)
- [ ] Comprehensive unit tests
- [ ] Performance profiling and optimization

---

## Key Learnings

1. **Edge AI Deployment**
   - MobileNet architectures are ideal for edge devices
   - Quantization reduces model size with minimal accuracy loss
   - TFLite provides efficient inference on resource-constrained devices

2. **IoT + AI Integration**
   - Feature engineering is crucial for time-series sensor data
   - Random Forest handles non-linear relationships well
   - Daily aggregation balances granularity and model complexity

3. **Practical Considerations**
   - Data quality impacts model performance significantly
   - Synthetic data is useful for prototyping
   - Real-world deployment requires additional considerations (power, connectivity, maintenance)

---

## References

### Edge AI
- [TensorFlow Lite Guide](https://www.tensorflow.org/lite/guide)
- [MobileNetV2 Paper](https://arxiv.org/abs/1801.04381)
- [Edge AI Best Practices](https://www.tensorflow.org/lite/performance/best_practices)
- [Model Optimization Toolkit](https://www.tensorflow.org/model_optimization)

### IoT Agriculture
- [IoT in Agriculture](https://www.iotforall.com/iot-agriculture)
- [Precision Agriculture](https://www.precisionag.com)
- [FAO Digital Agriculture](https://www.fao.org/e-agriculture/)
- [Smart Farming Technologies](https://www.mdpi.com/journal/agriculture)

### Machine Learning
- [Random Forest Documentation](https://scikit-learn.org/stable/modules/ensemble.html#forest)
- [Feature Engineering Guide](https://www.kaggle.com/learn/feature-engineering)
- [Time Series Analysis](https://www.tensorflow.org/tutorials/structured_data/time_series)

### Datasets
- [Kaggle Recyclables Dataset](https://www.kaggle.com/datasets/asdasdasasdas/garbage-classification)
- [Kaggle Agriculture Datasets](https://www.kaggle.com/datasets?search=agriculture)
- [TCGA Dataset](https://www.cancer.gov/tcga)

---

## Assignment Context

This project fulfills the **Week 6 AI Assignment** requirements:

### Part 2: Practical Implementation

**Task 1: Edge AI Prototype** ✅
- [x] Train lightweight image classification model
- [x] Convert to TensorFlow Lite
- [x] Test on sample dataset
- [x] Explain Edge AI benefits
- [x] Code + report with accuracy metrics and deployment steps

**Task 2: AI-Driven IoT Concept** ✅
- [x] Design smart agriculture simulation
- [x] List sensors needed
- [x] Propose AI model for crop yield prediction
- [x] Sketch data flow diagram

**Deliverables** ✅
- [x] Well-documented Jupyter notebooks
- [x] Comprehensive README files
- [x] Code with inline documentation
- [x] GitHub repository

---

## Troubleshooting

### Common Issues

**1. TensorFlow Installation Fails**
```bash
# Try installing with specific version
pip install tensorflow==2.15.0 --upgrade

# For Apple Silicon Macs
pip install tensorflow-macos tensorflow-metal
```

**2. Out of Memory Error**
```python
# Reduce batch size in notebooks
BATCH_SIZE = 16  # Instead of 32
```

**3. Jupyter Kernel Dies**
```bash
# Increase memory limit or restart kernel
# Close other applications
```

**4. Import Errors**
```bash
# Ensure virtual environment is activated
# Reinstall requirements
pip install -r requirements.txt --force-reinstall
```

---

## Contributing

This is an educational project, but suggestions are welcome:
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

---

## License

This project is for educational purposes as part of an AI course assignment.

---

## Author

**Tracy**
Week 6 AI Assignment - AI Future Directions
Date: November 2025

---

## Acknowledgments

- Course instructors for assignment guidance
- TensorFlow and scikit-learn communities
- Kaggle for dataset resources
- Open-source contributors

---

## Contact

For questions or feedback about this project:
- Create an issue in the repository
- Check the task-specific README files for details

---