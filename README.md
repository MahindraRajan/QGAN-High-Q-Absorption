# Hybrid Quantum Inverse Design for High-Q Metasurfaces

**LaSt-QGAN** (Latent-Style Quantum GAN) is a **hybrid quantum-classical framework** that performs inverse design of metasurfaces to achieve **tailored high-Q (up to 10⁴)** narrow-band absorption and controlled unidirectionality, with major reductions in data and runtime.

[![Hybrid Quantum-Classical Inverse Design of Metasurfaces for Tailored High Q-factor Response — Appl. Phys. A 132, 331 (2026)](artworks/publication.png)](https://doi.org/10.1007/s00339-026-09503-4)

---

## 🌟 Highlights
- **High-Q Fano resonances:** Q ≈ 10⁴ from models trained around Q ≈ 10³  
- **Data-efficient:** ~40× fewer samples than classical GAN baselines  
- **Fast training:** ~10× runtime reduction vs. classical GANs  
- **Manufacturable designs:** Real-material lookup maps predicted indices to nearest dielectrics with minimal re-sim error  
- **Targets:** Narrow-band absorption, tailored lineshapes, optional unidirectionality

---

## Training Data

The absorption spectra used in this project are **taken from the dataset provided by the [UCLA Raman Lab – Multiclass Metasurface Inverse Design project](https://github.com/Raman-Lab-UCLA/Multiclass_Metasurface_InverseDesign/tree/main/Training_Data)**.  

- The dataset (`absorptionData_HybridGAN.csv`) contains absorption spectra for multiple structures over the wavelength range **4–12 μm**.
- Each row corresponds to a unique **structure ID** (`Var1_1`) followed by spectral values (`Var1_2 … Var1_801`).
- The spectra are converted into **frequency domain (THz)** for Fano lineshape fitting using [**`fitting.py`**](https://github.com/MahindraRajan/Physics-Informed-QGAN/blob/main/code/fitting.py).

```
C. Yeung, et al. Global Inverse Design across Multiple Photonic Structure Classes Using Generative Deep Learning. Advanced Optical Materials, 2021.
```

---

## 🧠 Method (LaSt-QGAN)
- **Encoder:** Pretrained VAE (β-VAE / IWAE) compresses metasurface images (64×64×3) into latent features.  
- **Quantum Generator:** Style-conditioned variational quantum circuits (PennyLane) take latent noise + conditional vector (Fano/Lorentzian params) to synthesize features.  
- **Discriminator:** Classical MLP guides training to match target spectra/features.  
- **RGB Encoding:**  
  - **R:** Metal (Drude) plasma frequency / geometry (MIM)  
  - **G:** Dielectric refractive index / geometry (hybrid)  
  - **B:** Dielectric thickness (both)  
- **Geometries:** MIM and hybrid dielectric unit cells; COMSOL used for forward validation.

---

## 📊 Results (Summary)
- **Spectral fidelity:** Lower MSE than classical GANs (≈10⁻⁴ vs. 10⁻³)  
- **Generalization:** Generates **higher-Q** designs than seen in training  
- **Material substitution:** Nearest real materials preserve response with low error

> Example targets: Lorentzian and Fano absorption lines (4–12 μm), angle control optional; designs validated via FEM (COMSOL).

---

## 🛠️ Installation

Install the required Python packages using [`requirements.txt`](requirements.txt) (**Python ≥ 3.11** required for PennyLane 0.45.1):

```bash
pip install -r requirements.txt
```

---

## 🔬 Citation
If this work helps your research, please cite the corresponding paper (preprint/manuscript):

Warrier, S.R., Dontabhaktuni, J. Hybrid Quantum-Classical Inverse Design of Metasurfaces for Tailored High Q-factor Response. ([Appl. Phys. A 132, 331 (2026)](https://doi.org/10.1007/s00339-026-09503-4))


```bibtex
@article{Warrieretal2026,
  author  = {Warrier, Sreeraj Rajan. and Dontabhaktuni, Jayasri},
  title   = {Hybrid Quantum-Classical Inverse Design of Metasurfaces for Tailored High Q-factor Response},
  journal = {Applied Physics A},
  year    = {2026},
  volume  = {132},
  pages   = {331},
  doi     = {10.1007/s00339-026-09503-4}
}
```





