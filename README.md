# Final Project: Image Classification and Captioning

This repository contains the final project notebook for the course **Classification and Captioning with Deep Learning**.  
The project integrates two main tasks using deep learning models:

1. **Image Classification** – Classify images into categories using a pre-trained convolutional neural network (CNN).
2. **Image Captioning / Summarization** – Generate captions or summaries for images using the BLIP (Bootstrapping Language-Image Pre-training) model.

---

## 📂 Project Structure
- `Final_Project_Classification_and_Captioning.ipynb`  
  Main Jupyter notebook with pre-written code and exercises to complete.  
  Some sections were already implemented; the tasks marked with comments like `# YOUR CODE HERE` were completed as part of the project.

---

## 🚀 Key Components

### 1. Data Preprocessing
- Use of `ImageDataGenerator` to normalize and batch images for training, validation, and testing.  
- Images are rescaled from `[0, 255]` to `[0, 1]`.

### 2. Transfer Learning
- A pre-trained **VGG16** model is used as the base CNN.  
- The convolutional layers are **frozen**, and new dense layers with **Dropout** are added for binary classification.

### 3. Training & Evaluation
- Model is trained using the prepared datasets.  
- Training and validation accuracy/loss curves are plotted to evaluate performance.

### 4. Image Captioning / Summarization
- A custom Keras layer `BlipCaptionSummaryLayer` is defined to handle:
  - Image loading and preprocessing with the BLIP processor.
  - Text generation using the BLIP model.  
- A helper function `generate_text(image_path, task)` is implemented to call the layer and return a caption or summary.

---

## 📝 Tasks Completed
The following tasks were implemented in this project:
- Creation of the helper function `generate_text`.
- Completing the missing parts in the notebook marked with instructions.
- Ensuring the model trains and evaluates correctly.
- Testing the BLIP layer for both **caption** and **summary** tasks.

---

## ⚙️ Requirements
- Python 3.8+
- TensorFlow / Keras
- Transformers (HuggingFace)
- PIL (Pillow)
- Matplotlib, NumPy

Install dependencies:
```bash
pip install tensorflow transformers pillow matplotlib
