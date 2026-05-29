# Brain Tumor Detection and MRI Inference System

## Project Description

This project is an AI-powered Brain Tumor Analysis and Inference System designed to process MRI brain scan images and automatically perform tumor classification, segmentation, visualization, and report generation. The system uses deep learning models and computer vision techniques to assist in medical image analysis and provide interpretable diagnostic outputs.

The `test_inference.py` module acts as a complete end-to-end testing and inference pipeline for validating trained models using either synthetic MRI images or real MRI scans.

---

# Key Features

## 1. Brain Tumor Classification

The system predicts the type of brain tumor from MRI images using trained deep learning models. It provides:

* Tumor class name
* Confidence score
* Probability distribution across classes

### Example Tumor Categories

* Glioma
* Meningioma
* Pituitary Tumor
* No Tumor

---

## 2. Tumor Segmentation

The pipeline performs semantic segmentation to identify and isolate tumor regions within the MRI image.

### Outputs Include

* Binary segmentation masks
* Overlay visualizations
* Tumor boundary detection

---

## 3. 3D Tumor Analysis

The system computes advanced tumor measurements such as:

* Tumor area (mm²)
* Tumor volume (mm³)
* Bounding box coordinates
* Tumor centroid
* Shape metrics
* Sampled 3D tumor points

Optional 3D visualization is supported using Plotly.

---

## 4. Explainable AI Visualizations

To improve interpretability and trust in predictions, the project includes multiple explainable AI techniques:

* Grad-CAM
* SegGrad-CAM
* EigenCAM
* Detection overlays
* Heatmaps

These visualizations help identify which regions of the MRI contributed most to the model’s decision.

---

## 5. Synthetic MRI Testing

The system can generate synthetic MRI-like images for testing purposes without requiring real medical datasets.

### Useful For

* Model debugging
* Pipeline validation
* Demonstrations
* Educational purposes

---

## 6. PDF Medical Report Generation

The inference pipeline can automatically generate detailed PDF reports containing:

* Patient information
* Classification results
* Segmentation outputs
* Tumor statistics
* Visual analysis images

Reports are generated using the ReportLab library.

---

# Technologies Used

## Programming Language

* Python

## Computer Vision & Image Processing

* OpenCV
* NumPy

## Deep Learning Frameworks

* PyTorch / TensorFlow

## Visualization

* Plotly
* Grad-CAM Libraries

## Report Generation

* ReportLab

---

# Workflow

1. Load MRI image or generate synthetic MRI
2. Preprocess image using HADF preprocessing
3. Run classification model
4. Run segmentation model
5. Generate explainability heatmaps
6. Compute tumor measurements
7. Save output images
8. Generate PDF diagnostic report

---

# Output Artifacts

The system generates several output files including:

* Preprocessed MRI images
* Tumor segmentation masks
* Detection overlays
* Grad-CAM visualizations
* EigenCAM heatmaps
* 3D tumor visualizations
* PDF reports

All outputs are automatically saved in the `inference_test_output/` directory.

---

# Use Cases

* Brain tumor diagnosis assistance
* Medical AI research
* MRI image analysis
* Explainable AI in healthcare
* Deep learning model testing
* Academic and healthcare projects

---

# Advantages

* Automated tumor analysis
* Explainable predictions
* End-to-end inference pipeline
* Real-time testing support
* Detailed visual outputs
* PDF reporting capability
* Synthetic data support for demos

---

# Running the Inference Test

```bash
cd backend

# Run using synthetic MRI image
python test_inference.py

# Run using a real MRI image
python test_inference.py --image path/to/mri.png

# Run in demo mode without weights
python test_inference.py --demo
```

---

# Conclusion

This project demonstrates the integration of deep learning, computer vision, medical image processing, and explainable AI into a unified brain tumor diagnostic system. The inference module provides a reliable and interpretable workflow for analyzing MRI scans and generating clinically useful outputs.
