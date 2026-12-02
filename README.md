# Pnemonia-Detection-AIML
Pneumonia Detection using Chest X-ray Images

# Pneumonia Detection Using Deep Learning

A deep learning-based medical image classification project that detects and classifies chest X-ray images into **Normal** or **Pneumonia** categories using a Convolutional Neural Network (CNN). The system is developed using Python, Django, and TensorFlow, providing a simple web interface for uploading X-ray images and displaying prediction results.

## Overview

Pneumonia is a respiratory infection that affects the lungs and can be associated with visible patterns in chest X-ray images. Manually examining large numbers of X-ray images can be time-consuming.

This project uses deep learning and computer vision techniques to analyze chest X-ray images and classify them into two categories: Normal and Pneumonia. A trained CNN model extracts important image features and generates a classification result.

The Django web application allows users to upload chest X-ray images and view the model's prediction through a browser.

---

## Deep Learning Process & Workflow

1. **Dataset Acquisition**
   - Uses chest X-ray image data for Normal and Pneumonia classification.
   - The images are used to develop and evaluate the deep learning model.
   - The trained model is stored in HDF5 format (`PNP.h5`).

2. **Data Preprocessing**
   - **Grayscale Conversion:** Converts input X-ray images into grayscale format.
   - **Resizing:** Resizes images to `180×180` pixels to match the model input dimensions.
   - **Normalization:** Scales pixel intensity values from `[0, 255]` to `[0, 1]` by dividing by `255`.
   - **Reshaping:** Converts the image into the required input shape of `(1, 180, 180, 1)` for CNN prediction.

3. **Model Architecture (CNN)**
   - **Convolutional Layers (`Conv2D`):** Extract image features such as edges, patterns, and shapes.
   - **ReLU Activation:** Introduces non-linearity into the neural network.
   - **Pooling Layers (`MaxPooling2D`):** Reduce feature map dimensions and computational complexity.
   - **Dense Layers:** Process extracted features for classification.
   - **Output Layer:** Produces a prediction score used to classify the image into Normal or Pneumonia.

4. **Model Loading & Prediction**
   - The pre-trained CNN model is loaded using TensorFlow Keras-compatible libraries.
   - The uploaded X-ray image is preprocessed before being passed to the model.
   - The model generates a prediction score.
   - A threshold-based classification is used to display either Normal or Pneumonia.

5. **Web Application Development**
   - **Django Backend:** Handles image uploads, application logic, and prediction processing.
   - **Frontend:** Provides an interface for uploading X-ray images and viewing results.
   - **Image Processing:** Uses TensorFlow/Keras image utilities to prepare uploaded images.
   - **Result Display:** Displays the predicted classification and prediction score on the result page.

---

## Tech Stack

- **Programming Language:** Python 3.10
- **Web Framework:** Django 5.2.4
- **Deep Learning Framework:** TensorFlow 2.19.0
- **Model Compatibility:** tf-keras 2.19.0
- **Deep Learning Architecture:** Convolutional Neural Network (CNN)
- **Image Processing:** Keras Image Processing
- **Data Processing:** NumPy
- **Model Format:** HDF5 (`.h5`)
- **Frontend:** HTML, CSS
- **Database:** SQLite3

---

## Project Structure

```text
Pneumonia-Detection-AIML/
│
├── homepage/
│   ├── migrations/
│   ├── templates/
│   │   └── homepage/
│   │       ├── index.html
│   │       └── display.html
│   ├── static/
│   │   └── homepage/
│   │       ├── style.css
│   │       └── style2.css
│   ├── admin.py
│   ├── apps.py
│   ├── forms.py
│   ├── models.py
│   └── views.py
│
├── models/
│   ├── PNP.h5
│   └── labels.json
│
├── xray_scan/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── manage.py
├── homepage.JPG
├── output.JPG
└── README.md
```

---

## Installation & Usage

### 1. Clone the Repository

```bash
git clone https://github.com/Harshit-63/Pnemonia-Detection-AIML.git
cd Pnemonia-Detection-AIML
```

### 2. Install Dependencies

```bash
pip install django==5.2.4
pip install tensorflow==2.19.0
pip install tf-keras==2.19.0
pip install numpy pillow
```

### 3. Apply Database Migrations

```bash
python manage.py migrate
```

### 4. Run the Django Development Server

```bash
python manage.py runserver
```

### 5. Open the Web Application

Open the following URL in your browser:

```text
http://127.0.0.1:8000/
```

### 6. Upload an X-ray Image

- Open the project homepage.
- Select a chest X-ray image.
- Upload the image using the provided form.
- Submit the image for prediction.
- View the classification result displayed by the application.

---

## Expected Output

The application displays one of the following classification results:

- **Normal:** The model classifies the uploaded image as Normal.
- **Pneumonia:** The model classifies the uploaded image as Pneumonia.

---

## Project Objective

The main objective of this project is to demonstrate how deep learning and CNN-based image classification can be integrated with a Django web application to analyze chest X-ray images.

**Disclaimer:** This is an educational project and its predictions are not medically validated. It must not be used for diagnosis or treatment decisions. Always consult qualified healthcare professionals for medical interpretation.

## Team Members

| **S. No.** | **Name** | **Roll No** |
|:---:|---|:---:|
| 1 | Harshit M | 727624BAM024 |
| 2 | MidhunVijay N| 727624BAM021 |
| 3 | LakshmiSrinivas M| 727624BAM022 |
| 4 | HarishJayakumar S | 727625BAM304 |


