# Variational Autoencoder (VAE) on MNIST

This repository contains my implementation and analysis of a **Variational Autoencoder (VAE)** as part of my Computer Vision coursework.  
The project explores how different **latent space dimensions** affect reconstruction quality, visualization, and generalization.

---

## 📌 Project Overview
- Built and trained a **VAE** on the MNIST dataset.
- Studied the **effect of varying latent space dimension** (`latent_dim = 2, 16, ...`) on:
  - Quality of reconstructed images
  - Structure of latent space embeddings
  - Ability to interpolate smoothly between digit classes
- Training objective:
  - **Reconstruction Loss**: Binary Cross-Entropy
  - **Regularization**: KL Divergence
- Evaluation metrics:
  - **PSNR (Peak Signal-to-Noise Ratio)**
  - **SSIM (Structural Similarity Index)**
- Visualization methods:
  - Latent space embeddings via **t-SNE**
  - Interpolations in latent space

---

## 📂 Repository Structure
- `Vision_HW3_Q1.ipynb` – Jupyter Notebook with PyTorch implementation & experiments
- `code-report.pdf` – Report with explanations, figures, and latent space analysis
- `assignment.png` – Original homework description (in Persian)
- `images/latent_tsne.png` – t-SNE visualization of latent space
- `images/interpolation.png` – Example of latent space interpolation

---

## 🚀 How to Run
1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/VAE-MNIST-Reconstruction.git
   cd VAE-MNIST-Reconstruction
   ```
2. Install dependencies:
   ```bash
   pip install torch torchvision numpy matplotlib scikit-learn scikit-image
   ```
3. Run the notebook:
   ```bash
   jupyter notebook Vision_HW3_Q1.ipynb
   ```

---

## 📊 Key Results
- **Latent space (dim=2)**: allows clear 2D visualization but limited reconstruction fidelity.  
- **Higher latent dimensions (e.g., 16)**: improved reconstruction quality, sharper digits, but harder to visualize directly.  
- **Interpolation experiments**: show smooth and meaningful transitions between digit classes.  
- **t-SNE projections**: reveal clustering of similar digits in the latent space.

### 🔹 Visualizations
#### Latent Space Clustering
![Latent Space Visualization](images/latent_tsne.png)

#### Latent Interpolations
![Interpolation Results](images/interpolation.png)

---

## 📖 References
- Kingma, D.P. & Welling, M. (2013). *Auto-Encoding Variational Bayes*.
- Course assignment instructions (see `assignment.png`).
