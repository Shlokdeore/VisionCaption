# VisionCaption — Image Caption Generation

An end-to-end deep learning system that automatically generates natural-language
captions for images using CNN-based feature extraction, LSTM sequence modeling,
and an attention mechanism.

## Overview

The system uses a pretrained CNN to extract visual features from an image and
an LSTM-based captioning model with attention to generate captions word by word.

### Key Components

- CNN-based image feature extraction using **MobileNetV2**
- **LSTM** for sequential caption generation
- **Attention mechanism** for focusing on relevant image features
- Caption preprocessing and **tokenization**
- Model training and inference
- Interactive **Streamlit** application for image caption generation

## Dataset

The model is trained and evaluated using the **Flickr8k dataset**, containing
8,091 images with five human-written captions per image.

## Tech Stack

**Languages:** Python

**ML/Deep Learning:** TensorFlow, Keras, CNN, LSTM, Attention Mechanism

**Data Processing:** NumPy, Pandas

**Deployment:** Streamlit

## Model Architecture

```text
Input Image
     ↓
MobileNetV2
     ↓
Image Feature Vector
     ↓
Attention Mechanism
     ↓
LSTM
     ↓
Word-by-Word Caption Generation
     ↓
Generated Caption
```

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/Sajid030/image-caption-generator.git
cd image-caption-generator
```

### 2. Create a virtual environment

```bash
python3 -m venv venv
```

Activate it:

**macOS/Linux**
```bash
source venv/bin/activate
```

**Windows**
```bash
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Streamlit application

```bash
streamlit run app.py
```

The application will open in your browser. You can upload an image and the
trained model will generate a caption.

### Model Files

The repository includes the trained model and tokenizer:

```text
mymodel.h5
tokenizer.pkl
```

## Training and Deployment

The original model uses **VGG16** for image feature extraction during training.
For deployment, **MobileNetV2** is used because it provides a better balance
between memory efficiency and performance in resource-constrained environments.

### Training

- Pretrained VGG16 for image feature extraction
- Flickr8k dataset for training and evaluation
- Caption preprocessing and tokenization
- LSTM-based caption generation
- Attention mechanism to improve caption quality

### Deployment

The trained model is integrated into a **Streamlit web application** that allows
users to upload an image and receive an automatically generated caption.

## Demo

**Live Demo:** https://imgcaptiongen.streamlit.app/

