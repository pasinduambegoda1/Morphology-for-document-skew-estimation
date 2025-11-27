Edge Orientation & Morphology Operations

This project contains a collection of image-processing utilities focused on:

- **Edge orientation calculation**
- **Morphological operations**
- **Binary thresholding**
- **Orientation histogram visualization**
- **Custom processing pipelines for grayscale images**

The code is implemented in Python inside a Jupyter Notebook (`000-code.ipynb`) and can be extended into modules such as `preprocessing.py`, `models.py`, and `utils.py`.

---

## 📌 Features

### 🔹 1. Edge Orientation Calculation
- Computes gradient direction using filter kernels.
- Supports visualization of:
  - Orientation maps
  - Histograms of edge directions
- Useful for texture analysis and structural pattern recognition.

### 🔹 2. Morphology Operations
- Implements:
  - Dilation
  - Erosion
  - Opening
  - Closing
- Demonstrates the effect of structure elements on binary images.
- Suitable for object extraction, noise removal, and shape manipulation.

### 🔹 3. Thresholding & Preprocessing
- Converts images to binary using various thresholds.
- Applies filters before morphology or orientation analysis.
- Includes visualization of intermediate steps.

---

## 📁 Project Structure

