# Deep Learning-Based Side-Channel Analysis on AES Cryptographic Systems

## Overview

This project demonstrates the application of Deep Learning techniques for Side-Channel Analysis (SCA) on AES cryptographic systems. The application simulates AES encryption traces and uses a trained deep learning model to analyze leakage patterns through an interactive Flask web application.

This project was developed as an academic project to explore the intersection of Artificial Intelligence and Cybersecurity.

---

## Live Demo

🔗 https://aessidechannelanalysis-production.up.railway.app/

---

##  Features

- AES Encryption Demonstration
- Deep Learning-Based Side-Channel Analysis
- Interactive Flask Web Application
- TensorFlow Model Prediction
- Simple and User-Friendly Interface
- Educational Demonstration of AI in Cryptography

---

## Technologies Used

- Python
- Flask
- TensorFlow
- NumPy
- HTML5
- CSS3
- JavaScript

---

## Project Structure

```
AES-Side-Channel-Analysis
│
├── app.py
├── train_model.py
├── generate_dataset.py
├── requirements.txt
├── model/
├── static/
├── templates/
└── README.md
```

---

## Installation

```bash
git clone https://github.com/serymathew2005-star/AES-Side-Channel-Analysis.git

cd AES-Side-Channel-Analysis

pip install -r requirements.txt

python app.py
```

---

## Dataset

The original ASCAD dataset is **not included** in this repository because it is approximately **2 GB** in size.

You can download the official ASCAD dataset from:

https://github.com/ANSSI-FR/ASCAD

After downloading, place the dataset inside the `dataset/` folder before training the model.

---

##  Model

A pre-trained TensorFlow model is included for demonstration purposes.

---

##  Future Enhancements

- Improve prediction accuracy
- Add more visualization of side-channel traces
- Support multiple cryptographic algorithms
- Enhance UI/UX
- Integrate real-time trace analysis

---

## Author

**Sery Mathew**

B.Tech – Computer Science & Engineering (Artificial Intelligence & Machine Learning)

GitHub: https://github.com/serymathew2005-star
