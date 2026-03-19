# Cell Segmentation and Analysis

This repository contains a Jupyter notebook for cell segmentation and analysis using image processing techniques. The notebook performs segmentation of cell images using watershed algorithm and clustering methods.

## 📋 Overview

The notebook implements image processing pipeline for cell segmentation using:
- OpenCV for image manipulation
- Scikit-image for segmentation algorithms
- Scikit-learn for clustering (KMeans)
- Various visualization techniques using matplotlib

## 🛠️ Requirements

The notebook requires the following Python packages:
- opencv-python
- scikit-image
- scikit-learn
- pandas
- matplotlib
- seaborn
- tqdm
- scipy
- gdown
- jupyter

## 📊 Dataset

The notebook downloads and uses the CellBinDB dataset from Zenodo (record 15370205). If the download fails, it falls back to a Kaggle blood cells dataset.

## 🚀 Usage

1. Clone this repository:
```bash
git clone https://github.com/yourusername/cell-segmentation-analysis.git
cd cell-segmentation-analysis
2. Install required packages:

bash
pip install -r requirements.txt
3. Run the Jupyter notebook:

bash
jupyter notebook Shipov_code_VKR.ipynb
