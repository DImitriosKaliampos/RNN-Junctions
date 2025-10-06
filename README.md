# RNN Traffic Prediction

This repository contains a Jupyter Notebook for traffic prediction using Recurrent Neural Networks (RNN). The model analyzes traffic flow data at a junction to make predictions about future vehicle counts.

## Project Structure

```
RNN-predictions.ipynb  # Main Jupyter Notebook with RNN implementation
junction.csv          # Dataset containing traffic data
RNN Juntion Analysis.ipynb # An analysis of the dataset
```

## Dataset

The dataset (`junction.csv`) contains traffic data with the following columns:
- **DateTime**: Timestamp of the observation (format: DD/MM/YYYY HH:MM)
- **Junction**: Junction identifier (all records are for junction 1)
- **Vehicles**: Number of vehicles passing through the junction
- **ID**: Unique identifier for each record

## Features

- Time series analysis of traffic patterns
- RNN model for traffic prediction
- Data preprocessing and visualization
- Model training and evaluation
- Future traffic flow forecasting

## Requirements

The notebook is configured to run with:
- Python 3
- GPU acceleration (T4 GPU)
- Common data science libraries (TensorFlow/Keras, Pandas, NumPy, Matplotlib, etc.)

## Usage

1. Upload the `junction.csv` file when prompted by the notebook
2. Run the cells sequentially to:
   - Load and preprocess the data
   - Visualize traffic patterns
   - Build and train the RNN model
   - Make predictions on future traffic

## Model Details

The notebook implements a Recurrent Neural Network (RNN) architecture suitable for time series forecasting, leveraging the temporal dependencies in hourly traffic data to predict future vehicle counts.

## Note

This notebook was developed in Google Colab with GPU acceleration enabled, but can be adapted to run in other environments with appropriate configuration.

---

*For detailed implementation and code, please refer to the Jupyter Notebook.*
