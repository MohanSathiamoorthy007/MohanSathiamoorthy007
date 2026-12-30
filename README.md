<!-- ===================================================== -->
<!--  HEADER BANNER (Animated Wave - Capsule Render)        -->
<!-- ===================================================== -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:1e293b,100:0ea5e9&height=210&section=header&text=Mohan%20S&fontSize=56&fontColor=f8fafc&fontAlignY=38&desc=Medical%20AI%20%E2%80%A2%20Deep%20Learning%20%E2%80%A2%20Edge%20IoT&descSize=18&descColor=bae6fd&descAlignY=62&animation=fadeIn" width="100%" alt="Mohan S Header Banner" />
</p>

<!-- ===================================================== -->
<!--  ANIMATED TYPING TAGLINE                               -->
<!-- ===================================================== -->
<p align="center">
  <a href="https://github.com/MohanSathiamoorthy007">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=21&duration=3200&pause=900&color=38BDF8&center=true&vCenter=true&width=680&lines=Building+AI+for+Healthcare+%26+Medical+Imaging;Real-time+ECG+%26+AF+Prediction+on+Edge+Hardware;Wavelet-Guided+Attention+GANs+%26+Uncertainty+Maps;Turning+Research+Models+into+Deployed+Systems" alt="Typing SVG" />
  </a>
</p>

<!-- ===================================================== -->
<!--  PROFILE BADGES & QUICK CONNECT                        -->
<!-- ===================================================== -->
<p align="center">
  <a href="https://mohansathiamoorthy007.github.io/Portfolio/">
    <img src="https://img.shields.io/badge/%F0%9F%8C%90_VIEW_MY_PORTFOLIO-0ea5e9?style=for-the-badge" alt="View My Portfolio" />
  </a>
  <img src="https://komarev.com/ghpvc/?username=MohanSathiamoorthy007&style=for-the-badge&color=1e293b&label=PROFILE+VIEWS" alt="Profile Views" />
  <img src="https://img.shields.io/github/followers/MohanSathiamoorthy007?style=for-the-badge&color=6366f1&label=FOLLOWERS" alt="GitHub Followers" />
  <a href="https://github.com/MohanSathiamoorthy007?tab=repositories">
    <img src="https://img.shields.io/badge/REPOSITORIES-EXPLORE-10b981?style=for-the-badge&logo=github&logoColor=white" alt="Repositories" />
  </a>
</p>

<p align="center">
  <b>🔗 <a href="https://mohansathiamoorthy007.github.io/Portfolio/">View My Portfolio →</a></b>
</p>

<!--
  UNCOMMENT & UPDATE WITH YOUR SOCIAL LINKS:
<p align="center">
  <a href="https://www.linkedin.com/in/YOUR-LINKEDIN-HANDLE">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:YOUR-EMAIL@example.com">
    <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>
-->

---

## 👋 About Me

```yaml
name: Mohan S
github: MohanSathiamoorthy007
focus:
  - Medical Image Analysis & Generative AI (GANs)
  - Biomedical Signal Processing (ECG / HRV Modeling)
  - Edge AI & IoT Health Monitoring (Arduino, Raspberry Pi, ThingSpeak)
current_goal: Building reliable, explainable & deployable healthcare AI systems
```

- 🫀 **Biomedical Signal Processing:** Designing personalised heart-rate variability (HRV) pipelines for early cardiac event prediction with real-time IoT deployment.
- 🧠 **Medical Imaging & Deep Learning:** Researching wavelet-guided attention GANs for medical image tamper detection, recovery, and Bayesian uncertainty estimation.
- ⚡ **Hardware-to-Cloud Execution:** Taking models beyond notebooks — from sensor acquisition (`AD8232` + Arduino Uno) to Raspberry Pi monitors and live cloud dashboards.
- 📬 **Open to:** Collaborations, research discussions, and exciting AI/ML or Edge IoT projects.

---

## 🚀 Featured Projects

<p align="center">
  <a href="https://github.com/MohanSathiamoorthy007/AF_Prediction">
    <img src="https://github-readme-stats-eight-theta.vercel.app/api/pin/?username=MohanSathiamoorthy007&repo=AF_Prediction&theme=tokyonight&hide_border=true&bg_color=0f172a&title_color=38bdf8&icon_color=7dd3fc" alt="AF_Prediction Repository Card" />
  </a>
  <a href="https://github.com/MohanSathiamoorthy007/Wa---GAN-based-Medical-Image-Tamper-Detection">
    <img src="https://github-readme-stats-eight-theta.vercel.app/api/pin/?username=MohanSathiamoorthy007&repo=Wa---GAN-based-Medical-Image-Tamper-Detection&theme=tokyonight&hide_border=true&bg_color=0f172a&title_color=a78bfa&icon_color=c4b5fd" alt="WA-GAN Repository Card" />
  </a>
</p>

<details>
  <summary><b>🫀 Click to expand: Personalised AF Prediction System (Edge + IoT)</b></summary>
  <br />

  Real-time Atrial Fibrillation (AF) prediction using personalised HRV modelling on the LTAF database, deployed end-to-end on **Arduino Uno + AD8232 ECG sensor** with a live **ThingSpeak IoT** dashboard and Raspberry Pi monitor.

  | Metric | Result |
  | :--- | :--- |
  | Population Model (LOPO-CV) | `AUC = 0.657` |
  | **Personalised Model (6h calib)** | **`AUC = 0.930` (+0.273)** |
  | Patients with AUC ≥ 0.80 / ≥ 0.90 | `19/21` / `16/21` |
  | Real-Time Early Alert (Record 06) | `26 min before AF onset` |
  | Ablation Variants Evaluated | `46 variants` |

  **Highlights:** Discovered 2 pre-AF cardiac phenotypes (Kendall τ), quantified data leakage (~0.25 AUC) in published literature, and proposed 3 novel rhythm features (*Regularity Index*, *RR Monotonicity*, *Variance Stability Ratio*).

  🔗 [**Explore AF_Prediction →**](https://github.com/MohanSathiamoorthy007/AF_Prediction)
</details>

<details>
  <summary><b>🧠 Click to expand: Wavelet-Guided Attention GAN — Medical Image Tamper Detection</b></summary>
  <br />

  A GAN-based deep learning framework that **detects tampered regions** in chest X-rays (plus CT-GAN DICOM validation), **recovers the original image**, and outputs **Bayesian uncertainty maps** via Monte Carlo Dropout.

  | Metric | Result |
  | :--- | :--- |
  | **AUC** | **`0.9876`** |
  | **F1 Score** | **`0.8733`** |
  | **IoU** | **`0.8001`** |
  | **PSNR** | **`41.92 dB`** |
  | **SSIM** | **`0.9842`** |

  **Architecture:** Wavelet Attention Module (WAM) + Attention U-Net + PatchGAN + Monte Carlo Dropout Uncertainty Estimator trained with 5 loss functions.

  🔗 [**Explore Wa---GAN-based-Medical-Image-Tamper-Detection →**](https://github.com/MohanSathiamoorthy007/Wa---GAN-based-Medical-Image-Tamper-Detection)
</details>

---

## 🛠️ Tech Stack & Tools

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,pytorch,opencv,sklearn,c,cpp,arduino,raspberrypi,html,bash,git,github,vscode&perline=7&theme=dark" alt="Tech Stack Icons" />
</p>

<p align="center">
  <!-- AI, Imaging & Scientific Python -->
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/Torchvision-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="Torchvision" />
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV" />
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy" />
  <img src="https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white" alt="SciPy" />
  <img src="https://img.shields.io/badge/TensorBoard-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" alt="TensorBoard" />
  <br />
  <!-- Domain & Edge IoT -->
  <img src="https://img.shields.io/badge/PyWavelets-0ea5e9?style=flat-square" alt="PyWavelets" />
  <img src="https://img.shields.io/badge/scikit--image-10b981?style=flat-square" alt="scikit-image" />
  <img src="https://img.shields.io/badge/WFDB_(PhysioNet)-6366f1?style=flat-square" alt="WFDB" />
  <img src="https://img.shields.io/badge/Arduino_Uno-00979D?style=flat-square&logo=arduino&logoColor=white" alt="Arduino Uno" />
  <img src="https://img.shields.io/badge/Raspberry_Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white" alt="Raspberry Pi" />
  <img src="https://img.shields.io/badge/ThingSpeak_IoT-0076A8?style=flat-square" alt="ThingSpeak IoT" />
</p>

---

## 📊 GitHub Analytics

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=MohanSathiamoorthy007&theme=tokyonight" width="96%" alt="GitHub Profile Summary" />
</p>

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=MohanSathiamoorthy007&theme=tokyonight" height="165" alt="GitHub Stats Card" />
  <img src="https://github-readme-stats-eight-theta.vercel.app/api/top-langs/?username=MohanSathiamoorthy007&layout=compact&theme=tokyonight&hide_border=true&bg_color=1a1b27&title_color=70a5fd" height="165" alt="Top Languages" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=MohanSathiamoorthy007&theme=tokyonight&hide_border=true&background=1a1b27&stroke=38bdf8&ring=38bdf8&fire=38bdf8&currStreakLabel=70a5fd" alt="GitHub Streak Stats" />
</p>

<details>
  <summary><b>📈 Click to expand: Live Contribution Activity Graph</b></summary>
  <br />
  <p align="center">
    <img src="https://github-readme-activity-graph.vercel.app/graph?username=MohanSathiamoorthy007&theme=tokyo-night&hide_border=true&bg_color=1a1b27&color=70a5fd&line=38bdf8&point=f8fafc&area=true" width="96%" alt="Contribution Activity Graph" />
  </p>
</details>

---

## 🐍 Contribution Snake

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MohanSathiamoorthy007/MohanSathiamoorthy007/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/MohanSathiamoorthy007/MohanSathiamoorthy007/output/github-contribution-grid-snake.svg" />
    <img alt="GitHub Contribution Snake" src="https://raw.githubusercontent.com/MohanSathiamoorthy007/MohanSathiamoorthy007/output/github-contribution-grid-snake-dark.svg" width="96%" />
  </picture>
</p>

---

<p align="center">
  <i>Thanks for stopping by! If you find any of my projects interesting, consider dropping a ⭐ or opening an issue to collaborate.</i>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0ea5e9,50:1e293b,100:0f172a&height=120&section=footer" width="100%" alt="Footer Wave" />
</p>
