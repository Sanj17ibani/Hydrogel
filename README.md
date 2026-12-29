
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:102A43,50:16697A,100:38BDF8&height=200&section=header&text=HYDROGEL&fontSize=55&fontColor=FFFFFF&fontAlignY=38&desc=AI-Powered%20Image-Based%20pH%20Estimation&descAlignY=60&descSize=17" width="100%"/>

### Intelligent Hydrogel Analysis Through Computer Vision & Machine Learning

<p>
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/Machine%20Learning-00A896?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Deep%20Learning-7B61FF?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Computer%20Vision-16697A?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white"/>
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white"/>
</p>

<p>
<a href="https://github.com/Sanj17ibani/Hydrogel">
<img src="https://img.shields.io/badge/GitHub-Repository-181717?style=flat-square&logo=github"/>
</a>
<img src="https://img.shields.io/badge/Status-Research%20%26%20Development-00A896?style=flat-square"/>
<img src="https://img.shields.io/badge/Domain-AI%20%7C%20Scientific%20Computing-16697A?style=flat-square"/>
</p>

</div>

---

## 🔬 Overview

**Hydrogel** is an AI-powered image analysis project that explores the estimation of hydrogel pH values using computer vision, machine learning and deep learning techniques.

The system analyzes the colour characteristics of hydrogel images and uses trained regression models to estimate their corresponding pH values.

By combining image processing with predictive modelling, the project explores an image-based approach to hydrogel characterization, reducing the need for manually interpreting colour changes.

The repository implements multiple predictive approaches, including traditional machine learning regression algorithms and convolutional neural networks (CNNs), allowing different modelling strategies to be explored and evaluated.

## 🎯 Objectives

- Develop an image-based approach for estimating hydrogel pH values.
- Extract meaningful colour characteristics from hydrogel images.
- Explore machine learning regression models for pH prediction.
- Implement CNN-based image regression approaches.
- Compare different predictive modelling techniques.
- Provide an image-based prediction interface through a Flask API.

---

## ⚙️ How It Works

The project follows an image-processing and regression-based prediction pipeline.

```mermaid
flowchart TD
    A["Hydrogel Image Input"] --> B["Image Preprocessing"]
    B --> C["Colour Feature Extraction"]
    C --> D["Feature Representation"]
    D --> E["Trained ML Regression Models"]
    D --> F["CNN-Based Image Regression"]
    E --> G["Predicted pH Value"]
    F --> G
    G --> H["pH Category Classification"]
    H --> I["Prediction Output"]
```

### 1. Image Acquisition

Hydrogel images are collected and organized into datasets for training and prediction.

### 2. Image Preprocessing

Images are processed using OpenCV and image transformation techniques to prepare them for analysis.

### 3. Colour Feature Extraction

The system extracts colour information that can help identify variations associated with different pH values.

The classical machine learning pipeline uses:

| Feature Group | Extracted Features |
|---|---|
| RGB Median | R_med, G_med, B_med |
| RGB Mean | R_mean, G_mean, B_mean |
| RGB Standard Deviation | R_std, G_std, B_std |
| RGB Ratios | R_ratio, G_ratio, B_ratio |
| HSV | H_med, S_med, V_med |

This produces a 15-dimensional colour feature representation.

### 4. Predictive Modelling

The extracted features are passed to trained regression models to estimate the pH value.

For the deep learning approach, CNN models learn image representations directly from hydrogel images.

### 5. Prediction

The system generates a numerical pH estimate, which can also be mapped to an acidity category.

The Flask API currently uses the following application-specific classification thresholds:

| Predicted pH | Category |
|---|---|
| Below 6 | Acidic |
| 6 to 8 (inclusive) | Neutral |
| Above 8 | Basic |

---

## 🧠 Machine Learning Models

The repository explores multiple regression algorithms for predicting pH values from extracted colour features.

| Model | Approach |
|---|---|
| Linear Regression | Linear regression baseline |
| K-Nearest Neighbors | Neighbour-based regression |
| Random Forest | Ensemble tree regression |
| Gradient Boosting | Boosted decision trees |
| AdaBoost | Adaptive boosting regression |
| Support Vector Regression | Kernel-based regression |
| XGBoost | Gradient-boosted trees |

The repository includes individual training scripts and serialized model files for experimentation and prediction.

### Deep Learning Models

In addition to traditional ML, the project explores CNN-based image regression.

Implemented architectures include:

- Custom CNN
- DenseNet121
- EfficientNet-B0
- ResNet18

The CNN pipeline uses PyTorch and supports training, validation and model checkpointing.

---

## 🏗️ Project Structure

```text
Hydrogel/
│
├── hydrogel/                    # Hydrogel training images
├── fullimages/                  # Image collection
├── ph_test/                     # pH test images
├── phimages/                    # pH-related image collection
│
├── dataset.csv                  # Extracted colour features and pH labels
│
├── app.py                       # Flask prediction API
├── predict_ph.py                # Image-based pH prediction
│
├── create_dataset.py            # Dataset generation
│
├── cnn_train_custom.py          # Custom CNN training
├── cnn_train_densenet121.py     # DenseNet121 training
├── cnn_train_ef.py              # EfficientNet training
├── cnn_train_resnet18.py        # ResNet18 training
│
├── cnn_predict_custom.py        # Custom CNN inference
├── cnn_predict_densenet121.py   # DenseNet121 inference
├── cnn_predict_ef.py            # EfficientNet inference
├── cnn_predict_resnet18.py      # ResNet18 inference
│
├── train_linear.py              # Linear Regression
├── train_knn.py                 # KNN Regression
├── train_random.py              # Random Forest
├── train_gradient_boosting.py   # Gradient Boosting
├── train_adaboost.py            # AdaBoost
├── train_svr.py                 # Support Vector Regression
├── train_xgboost.py              # XGBoost
│
├── plot_actual_vs_predicted.py  # Prediction visualization
├── plot_model_comparison.py     # Model comparison visualization
│
├── actual_vs_predicted.png      # Actual vs predicted plot
├── model_comparison_mae.png     # Model comparison plot
│
└── test_api.py                  # API testing
```

*The structure above highlights the principal source files and directories; additional serialized model checkpoints are included in the repository.*

---

## 🛠️ Technology Stack

<table>
<tr>
<td><b>Category</b></td>
<td><b>Technologies</b></td>
</tr>
<tr>
<td>Programming Language</td>
<td>Python</td>
</tr>
<tr>
<td>Machine Learning</td>
<td>Scikit-learn, XGBoost</td>
</tr>
<tr>
<td>Deep Learning</td>
<td>PyTorch, Torchvision</td>
</tr>
<tr>
<td>Computer Vision</td>
<td>OpenCV, PIL</td>
</tr>
<tr>
<td>Data Processing</td>
<td>NumPy, Pandas</td>
</tr>
<tr>
<td>Backend API</td>
<td>Flask</td>
</tr>
<tr>
<td>Visualization</td>
<td>Matplotlib</td>
</tr>
</table>

---

## 🚀 Getting Started

Follow these steps to set up the project locally.

### Prerequisites

Make sure you have installed:

- Python 3.9 or later
- pip
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Sanj17ibani/Hydrogel.git
```

### 2. Navigate to the Project Directory

```bash
cd Hydrogel
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Windows**

```bash
venv\Scripts\activate
```

**Linux / macOS**

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install numpy pandas matplotlib opencv-python scikit-learn flask pillow xgboost
```

For CNN training and inference, install PyTorch and Torchvision:

```bash
pip install torch torchvision
```

---

## 🌐 Running the Prediction API

The project includes a Flask-based API for image-based pH prediction.

### Start the Server

```bash
python app.py
```

The API will start locally at:

```text
http://127.0.0.1:5000
```

### Available Endpoints

| Endpoint | Method | Description |
|---|---|---|
| `/` | GET | API health message |
| `/predict` | POST | Predict pH from an uploaded image |

### Image Prediction Request

Send an image using multipart form data.

```bash
curl -X POST http://127.0.0.1:5000/predict \
  -F "image=@sample.png"
```

### Example Response

```json
{
  "pH": 7.2,
  "type": "Neutral"
}
```

*The response above is illustrative, not a measured prediction.*

---

## 📊 Model Evaluation & Visualization

The repository includes scripts for visualizing and comparing regression model predictions.

### Actual vs Predicted Values

The actual-versus-predicted visualization helps examine the relationship between model estimates and reference pH values.

![Actual vs Predicted](actual_vs_predicted.png)

### Model Comparison

The model comparison visualization provides a way to examine Mean Absolute Error (MAE) across different regression models.

![Model Comparison](model_comparison_mae.png)

**Evaluation metrics of interest:**

- Mean Absolute Error (MAE)
- Predicted versus actual pH values
- Model comparison across regression approaches

Actual numerical performance results should be reported from the corresponding evaluation outputs.

---

## 🧪 Deep Learning Training

The repository includes separate scripts for training different CNN architectures.

| Architecture | Training Script |
|---|---|
| Custom CNN | `cnn_train_custom.py` |
| DenseNet121 | `cnn_train_densenet121.py` |
| EfficientNet-B0 | `cnn_train_ef.py` |
| ResNet18 | `cnn_train_resnet18.py` |

For example, to train the custom CNN:

```bash
python cnn_train_custom.py
```

The current custom CNN training configuration includes:

- Input image size: 224 × 224
- Batch size: 8
- Epochs: 50
- Learning rate: 0.0001
- Training-validation split: 80:20
- Early stopping patience: 10 epochs

The training script automatically selects CUDA when available and otherwise uses CPU.

---

## 🔮 Future Improvements

Potential directions for extending the project include:

- [ ] Improve prediction accuracy through hyperparameter optimization.
- [ ] Expand the hydrogel image dataset across different pH ranges.
- [ ] Evaluate model robustness under different lighting conditions.
- [ ] Compare CNN and classical ML approaches using consistent evaluation splits.
- [ ] Add more comprehensive regression metrics and validation reports.
- [ ] Develop an interactive image-upload dashboard.
- [ ] Improve image calibration and colour normalization.
- [ ] Deploy the prediction API for remote access.

---

## ⚠️ Limitations

- Prediction quality depends on image quality, lighting, colour consistency and dataset coverage.
- The model is dependent on the quality and distribution of its training data.
- Image-based predictions may differ from calibrated laboratory measurements.
- The current API uses a simplified RGB-ratio feature extraction pipeline.
- The numerical predictions should be independently validated before scientific or practical use.

**Note:** This project is an experimental image-based pH estimation system and should not be treated as a replacement for calibrated pH measurement instruments.

---

## 🤝 Contributing

Contributions, suggestions and improvements are welcome!

1. Fork the repository.
2. Create a feature branch.

```bash
git checkout -b feature/your-feature
```

3. Commit your changes.

```bash
git commit -m "Add: your improvement"
```

4. Push your branch.

```bash
git push origin feature/your-feature
```

5. Open a Pull Request describing your changes.

---

## 👩‍💻 Author

<div align="center">

### Sanjibani Nag

Data Science Undergraduate | AI/ML Developer

<a href="https://github.com/Sanj17ibani">
<img src="https://img.shields.io/badge/GitHub-Sanj17ibani-181717?style=for-the-badge&logo=github"/>
</a>

<a href="https://www.linkedin.com/in/sanjibani-nag-826834305/">
<img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin"/>
</a>

<a href="mailto:sanjibaninag06@gmail.com">
<img src="https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/>
</a>

</div>

---


<div align="center">

### 🌊 Transforming Hydrogel Images into Data-Driven Insights

**Built with Python, Computer Vision & Artificial Intelligence.**

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:38BDF8,50:16697A,100:102A43&height=110&section=footer" width="100%"/>

</div>
