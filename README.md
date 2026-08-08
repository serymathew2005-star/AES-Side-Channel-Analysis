# Deep Learning Based Side-Channel Analysis on AES Cryptographic Systems

## Overview

This project demonstrates how Deep Learning techniques can be applied to Side-Channel Analysis (SCA) on AES cryptographic systems. The application simulates AES encryption traces and uses a trained deep learning model to analyze side-channel information through an interactive Flask web interface.

## Live Demo

https://aessidechannelanalysis-production.up.railway.app/

##  Features

- Deep Learning-based Side-Channel Analysis
- AES Encryption Demonstration
- Flask Web Application
- Interactive User Interface
- TensorFlow Model Integration
- Prediction using Trained Model

## Technologies Used

- Python
- Flask
- TensorFlow
- NumPy
- HTML
- CSS
- JavaScript

## Project Structure

```
AES-Side-Channel-Analysis/
│
├── app.py
├── train_model.py
├── generate_dataset.py
├── requirements.txt
├── model/
├── static/
└── templates/
```

## Installation

```bash
git clone https://github.com/serymathew2005-star/AES-Side-Channel-Analysis.git

cd AES-Side-Channel-Analysis

pip install -r requirements.txt

python app.py
```

##  Dataset

The original ASCAD dataset is **not included** in this repository because it is approximately **2 GB** in size.

You can obtain the official ASCAD dataset from the ANSSI ASCAD project repository. :contentReference[oaicite:0]{index=0}

After downloading it, place the files inside the `dataset/` directory before training the model.

##  Model

The project includes a pre-trained TensorFlow model (`cnn_model.h5`) for demonstration purposes.

##  Future Improvements

- Improve prediction accuracy
- Support additional cryptographic algorithms
- Add real-time trace visualization
- Enhance UI/UX
- Deploy updated models automatically

##  Author

**Sery Mathew**

B.Tech – Computer Science & Engineering (AI & ML)

