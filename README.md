#  Facial Emotion Detection Using CNN

A deep learning-based facial emotion recognition project that uses Convolutional Neural Networks (CNNs), TensorFlow, Keras, and OpenCV to identify human emotions from facial expressions in real time.

## Project Overview

This project focuses on recognizing human facial expressions and classifying them into different emotion categories using a CNN-based deep learning model.

The project includes an initial model training notebook and a real-time facial emotion detection script that uses a webcam to detect faces and predict their corresponding emotions.

##  Supported Emotions

The model is designed to classify seven facial emotion categories:

- Angry
- Disgust
- Fear
- Happy
- Neutral
- Sad
- Surprise

## 📊 Dataset

The project uses the **Face Expression Recognition Dataset** available on Kaggle.

**Dataset:** [Face Expression Recognition Dataset](https://www.kaggle.com/datasets/jonathanoheix/face-expression-recognition-dataset)

The dataset provides labeled facial expression images for training and evaluating the emotion classification model.

##  Model Training and Performance

The initial CNN model was trained using the dataset provided above.

| Model | Description | Accuracy |
|---|---|---:|
| Kernel 1 | Initial CNN emotion detection model | 61.96% |

**Training notebook:** `kernel1.ipynb`

The notebook contains the initial model training workflow.

The reported accuracy represents the initial model's achieved result and serves as a baseline for future improvements.

##  Technologies Used

- **Python** – Primary programming language
- **TensorFlow & Keras** – Deep learning and model training
- **OpenCV** – Face detection and real-time video processing
- **NumPy** – Numerical operations and image preprocessing
- **Pandas** – Data handling
- **Jupyter Notebook** – Model experimentation and training

##  Project Structure

```text
Emotion-Detection-AI-model/
│
├── kernel1.ipynb          # Initial CNN model training
├── realtimedetection.py   # Real-time emotion detection
├── requirements.txt       # Project dependencies
└── README.md              # Project documentation
```

##  Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/snsnas/Emotion-Detection-AI-model.git
```

### 2. Navigate to the project directory

```bash
cd Emotion-Detection-AI-model
```

### 3. Create a virtual environment (recommended)

```bash
python -m venv venv
```

Activate it:

**Windows**
```bash
venv\Scripts\activate
```

**macOS / Linux**
```bash
source venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

##  Running the Project

### Model Training

Open the Jupyter Notebook:

```bash
jupyter notebook
```

Open `kernel1.ipynb` and execute the notebook cells to explore the initial model training workflow.

### Real-Time Emotion Detection

The real-time detection script uses your webcam to identify faces and predict emotions.

Before running the script, ensure the trained model files are available in the project root:

- `emotiondetector.json`
- `emotiondetector.h5`

Then execute:

```bash
python realtimedetection.py
```

The webcam feed will display detected faces along with their predicted emotions.

##  Dependencies

All required Python libraries are listed in `requirements.txt`.

Install them using:

```bash
pip install -r requirements.txt
```

##  Future Improvements

Potential improvements to the project include:

- Improving classification accuracy through model architecture optimization.
- Experimenting with deeper CNN architectures and transfer learning.
- Applying data augmentation to improve generalization.
- Evaluating the model using precision, recall, F1-score, and a confusion matrix.
- Optimizing real-time inference performance.
- Exploring improved face detection techniques.

## Author

**Shrinidh Kulal**

AI & Data Science Undergraduate

[GitHub Profile](https://github.com/snsnas)

---

*This project is an initial implementation of a facial emotion recognition system. Further experimentation and optimization can improve its performance and reliability.*
