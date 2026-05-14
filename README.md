# Brain Tumour Segmentation — Simple U-Net

This project implements a pixel-level segmentation model to identify brain tumours in MRI scans using a custom U-Net architecture. It was developed as a university-level course project using the **BraTS 2017** dataset.

## 🚀 Project Overview

- **Dataset:** BraTS 2017 (Multi-modal MRI brain volumes).
- **Task:** Multi-class semantic segmentation.
- **Model:** Custom Simple U-Net (2 encoder blocks, no pre-trained weights).
- **Implementation:** TensorFlow/Keras.

### Target Classes
The model predicts 4 distinct classes per pixel:
1. **Class 0:** Background (Normal brain tissue)
2. **Class 1:** Edema (Swelling/fluid around the tumour)
3. **Class 2:** Non-enhancing tumour (Solid tumour core)
4. **Class 3:** Enhancing tumour (Active tumour)

## 📂 Project Structure

- `BrainTumour_Simple.ipynb`: Main notebook featuring a clean, well-documented implementation of the U-Net model.
- `BrainTumour.ipynb` & `BrainTumour_v2.ipynb`: Alternative versions/experimental notebooks.
- `dataset.json`: Metadata for the BraTS dataset.
- `.gitignore`: Configured to exclude large NIfTI data files (`imagesTr/`, `imagesTs/`) to keep the repository lightweight.

## 🛠️ Installation

To run the notebooks, you will need the following Python libraries:

```bash
pip install numpy tensorflow matplotlib nibabel Pillow
```

## 📖 Usage

1. **Data Preparation:** Place the BraTS 2017 dataset in the project root folder (ensure `imagesTr` and `labelsTr` directories are present).
2. **Training:** Open `BrainTumour_Simple.ipynb` and run the cells to:
   - Explore and visualize the MRI modalities (FLAIR, T1w, T1gd, T2w).
   - Preprocess 3D NIfTI volumes into 2D slices.
   - Build and train the U-Net model.
   - Evaluate performance using segmentation metrics.

## 🏗️ Architecture

The model uses a simplified U-Net structure:
- **Encoder:** Two blocks of double convolutions followed by max-pooling.
- **Bottleneck:** Deepest layer with 128 filters.
- **Decoder:** Upsampling and skip connections to recover spatial resolution.
- **Output:** Softmax activation providing probabilities for each of the 4 classes.

## ⚖️ License

This project is intended for educational purposes. The BraTS dataset is subject to its own data usage agreement.
