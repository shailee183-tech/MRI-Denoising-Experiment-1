# MRI-Denoising-Experiment-1
# MRI Denoising Using Multi-Channel Deep Learning (MCDnCNN)

## Experiment 1: IXI-Trained MRI Denoising Evaluated on IXI and BrainWeb

### Project Overview

This project investigates the use of a Multi-Channel Denoising Convolutional Neural Network (MCDnCNN) to reduce noise in brain MRI images.

The model is trained using MRI data from the IXI dataset and evaluated on three groups:

- IXI-HH internal evaluation data
- IXI-Guys independent evaluation data
- BrainWeb simulated MRI data

The main objective is to investigate whether a model trained on one MRI dataset can restore noisy images from different subjects and another dataset.

### Research Objective

To develop and evaluate a deep-learning-based MRI denoising approach that:

- Reduces Rician noise in brain MRI images.
- Preserves important anatomical structures.
- Evaluates performance across multiple noise levels.
- Tests generalization across different MRI datasets.
- Compares noisy and restored MRI images using quantitative metrics.

### Model Architecture

The project uses a PyTorch implementation of the Multi-Channel Denoising Convolutional Neural Network (MCDnCNN), based on the research paper by Jiang et al. (2018).

Key architectural features:

- 10 convolutional layers.
- Five neighboring MRI slices as input channels.
- 64 convolutional filters.
- 3 × 3 convolution kernels.
- ReLU activation and batch normalization in the hidden layers.
- Residual noise prediction.

The network predicts the noise component. The predicted noise is subtracted from the noisy center slice to obtain the restored MRI image.

### Datasets

**1. IXI Dataset**

The IXI dataset contains brain MRI scans collected from multiple imaging centers.

The selected data was divided into:

| Data group | Subjects | Purpose |
|---|---:|---|
| IXI-HH Training | 20 | Model training |
| IXI-HH Internal Evaluation | 10 | Evaluation |
| IXI-Guys Independent Evaluation | 10 | Independent evaluation |

**2. BrainWeb Dataset**

BrainWeb provides simulated brain MRI images.

A clean T1-weighted MRI volume was used to generate noisy images for evaluation.

Dataset sources:

- IXI: https://brain-development.org/ixi-dataset/
- BrainWeb: https://brainweb.bic.mni.mcgill.ca/

Please follow the respective dataset terms and access conditions when downloading or redistributing data.

### Data Preprocessing

The MRI preprocessing workflow includes:

1. Loading MRI volumes.
2. Converting images to a common RAS orientation.
3. Resampling to 1 mm isotropic resolution.
4. Normalizing image intensities to the range [0, 1].
5. Preparing neighboring MRI slices as five-channel inputs.
6. Extracting 60 × 60 training patches.

A total of 150,000 training patches were prepared.

### Noise Generation

Rician noise was simulated at eight different noise levels:

**1%, 3%, 5%, 7%, 9%, 11%, 13%, and 15%.**

The model was trained using 5% Rician noise and subsequently evaluated at all eight noise levels.

### Training Configuration

| Parameter | Value |
|---|---|
| Framework | PyTorch |
| Model | MCDnCNN |
| Training patches | 150,000 |
| Patch size | 60 × 60 |
| Input channels | 5 |
| Batch size | 64 |
| Epochs | 50 |
| Optimizer | Adam |
| Loss function | Mean Squared Error |
| Initial learning rate | 0.001 |
| Final learning rate | 0.0001 |
| Training noise level | 5% |
| Training hardware | GPU (Colab and Kaggle) |

Training was completed in two stages using saved checkpoints. The final training checkpoint was reached at epoch 50.

### Evaluation

The trained model was evaluated on:

- 10 IXI-HH internal evaluation subjects.
- 10 IXI-Guys independent evaluation subjects.
- 1 BrainWeb MRI volume.

Eight noise levels were tested for each evaluation volume, producing **168 evaluation records**.

The following metrics were used:

| Metric | Purpose |
|---|---|
| PSNR | Measures image reconstruction quality |
| SSIM | Measures structural similarity |
| RMSE | Measures reconstruction error |
| CC | Measures correlation between images |
| UQI | Measures overall image quality |

The reported metrics were calculated over the full image volumes, including background regions. This is an important limitation when interpreting the results.

### Results

The model showed improvements in several evaluation metrics across most tested noise levels and datasets.

The following table shows the mean PSNR before and after denoising:

| Noise level | IXI-HH Before | IXI-HH After | IXI-Guys Before | IXI-Guys After | BrainWeb Before | BrainWeb After |
|---|---:|---:|---:|---:|---:|---:|
| 1% | 38.09 | 38.73 | 38.14 | 38.48 | 39.01 | 37.00 |
| 3% | 28.36 | 33.74 | 28.45 | 33.67 | 29.22 | 34.85 |
| 5% | 23.87 | 41.04 | 23.96 | 39.16 | 24.70 | 37.62 |
| 7% | 20.92 | 24.94 | 21.01 | 25.11 | 21.74 | 26.86 |
| 9% | 18.72 | 21.38 | 18.81 | 21.58 | 19.54 | 23.23 |
| 11% | 16.96 | 19.03 | 17.06 | 19.24 | 17.78 | 20.74 |
| 13% | 15.50 | 17.23 | 15.60 | 17.43 | 16.33 | 18.82 |
| 15% | 14.25 | 15.73 | 14.35 | 15.94 | 15.08 | 17.25 |

**Observation:** The model generally improved PSNR at noise levels from 3% to 15%. At 1% noise, BrainWeb PSNR decreased after restoration, showing that the model does not perform equally well under every condition.

These are experimental results, not evidence of clinical effectiveness or superiority over all existing denoising methods.

### Repository Structure

```text
MRI-Denoising-Experiment-1/
│
├── README.md
├── requirements.txt
│
├── notebooks/
│   ├── Experiment1_Colab.ipynb
│   └── Experiment1_Kaggle.ipynb
│
├── documentation/
│   └── Experiment1_Detailed_Report.docx
│
├── results/
│   ├── metrics/
│   ├── graphs/
│   └── visual_comparisons/
│
└── models/
    ├── MCDnCNN_Best_Checkpoint.pth
    └── MCDnCNN_Latest_Checkpoint.pth
```

### How to Run

**1. Clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd MRI-Denoising-Experiment-1
```

**2. Install dependencies**

```bash
pip install -r requirements.txt
```

Install a PyTorch build compatible with your system and CUDA runtime if needed.

**3. Open the notebooks**

The notebooks are provided for Google Colab and Kaggle environments.

Upload or connect the required datasets, configure the dataset paths, and execute the notebook cells in order.

The notebooks contain the preprocessing, model training, checkpoint handling, and evaluation workflow.

### Limitations

- The model was trained using 5% Rician noise and tested at multiple noise levels.
- Performance varies with noise level and dataset.
- Metrics calculated over complete volumes can be influenced by background regions.
- The experiment does not establish clinical suitability.
- The implementation uses a different learning-rate setting from the original research paper.
- Results should not be interpreted as an exact reproduction of the original paper.

### Reference Paper

Jiang et al. (2018).

**Denoising of 3D Magnetic Resonance Images with Multi-Channel Residual Learning of Convolutional Neural Network.**

Japanese Journal of Radiology, 36, 566–574.

https://doi.org/10.1007/s11604-018-0758-8

### Project Type

Academic Research | Medical Image Processing | Deep Learning | MRI Denoising | PyTorch

---

**Note:** This project is intended for academic and research purposes. It is not a clinically validated medical diagnostic or image-processing system.
