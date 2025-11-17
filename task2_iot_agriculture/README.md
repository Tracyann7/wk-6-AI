# Task 2: AI-Driven IoT Smart Agriculture System

## Overview
This task simulates a smart agriculture system that uses AI and IoT sensors to predict crop yields, demonstrating how AI can optimize farming operations.

## Objectives
- Design a sensor architecture for smart agriculture
- Generate realistic synthetic sensor data
- Build an AI model for crop yield prediction
- Create data flow diagrams showing system architecture

## Sensor Architecture
**Sensors Used:**
1. **Soil Moisture Sensor** - Measures water content in soil (%)
2. **Temperature Sensor** - Ambient and soil temperature (°C)
3. **Humidity Sensor** - Relative humidity (%)
4. **pH Sensor** - Soil acidity/alkalinity level
5. **Light Sensor** - Solar radiation intensity (lux)
6. **Rainfall Sensor** - Precipitation measurement (mm)

## AI Model
- **Type**: Regression model (Random Forest / Linear Regression)
- **Input**: Sensor readings over growing season
- **Output**: Predicted crop yield (kg/hectare)

## System Components
1. **Data Collection Layer** - IoT sensors gather environmental data
2. **Data Processing Layer** - Clean and aggregate sensor readings
3. **AI Inference Layer** - ML model predicts crop yields
4. **Visualization Layer** - Dashboard for farmers

## Files
- `iot_agriculture_simulation.ipynb` - Main implementation notebook
- `data/` - Synthetic sensor data (CSV files)
- `diagrams/` - System architecture and data flow diagrams

## How to Run
1. Install dependencies: `pip install -r ../requirements.txt`
2. Open and run `iot_agriculture_simulation.ipynb`
3. Follow the notebook sections sequentially

## Use Cases
- **Precision Agriculture**: Optimize irrigation and fertilization
- **Yield Forecasting**: Predict harvest quantities
- **Resource Management**: Reduce water and fertilizer waste
- **Early Warning**: Detect adverse conditions early
