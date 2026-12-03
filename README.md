[⬅️ Back to Main AI Program Portfolio](https://github.com/BrandonLee-98/AI-Portfolio-Brandon-Matias)
# 🧠 Deep Learning: Neural Architectures & Generative AI (ITAI 2376)

**Houston City College | Artificial Intelligence & Robotics Program**  
**Author:** Brandon Matias ([GitHub](https://github.com/BrandonLee-98) • [LinkedIn](https://www.linkedin.com/in/brandonmatias))

---

## 📖 Overview

This repository houses my coursework, neural network implementations, and applied deep learning projects completed for **ITAI 2376 (Deep Learning)**. The projects span foundational convolutional architectures, generative diffusion modeling from scratch in PyTorch, and production-oriented LLM/agentic application engineering.

---

## 🚀 Featured Projects

### 1. Conditional Diffusion Image Generator (`Midterm_Diffusion_FashionMNIST`)
*Team DataProxy Collaborative Implementation*

An end-to-end denoising diffusion probabilistic model (DDPM) built in **PyTorch** to generate `28x28` grayscale clothing items across all 10 **Fashion-MNIST** categories.

* **Architecture:** Custom 3-stage **U-Net** (`32 -> 64 -> 128` channels, **1,598,145 trainable parameters**) featuring `GELUConvBlock` layers, `RearrangePoolBlock` downsampling via `einops`, transposed-convolution upsampling with skip connections, sinusoidal timestep embeddings, and learned class-conditioning embeddings.
* **Diffusion Mechanics & Contributions:**
  * Implemented the forward diffusion process ($x_t = \sqrt{\bar{\alpha}_t} x_0 + \sqrt{1 - \bar{\alpha}_t} \epsilon$) across a 100-step linear noise schedule ($\beta \in [0.0001, 0.02]$) and the stochastic reverse denoising step.
  * Built the step-by-step noise progression visualizer with bicubic interpolation to inspect image degradation from 0% to 80% noise.
  * Implemented class-conditioned generation from pure Gaussian noise using one-hot class masks and reproducible random seeds.
* **Training Performance:** Trained on a Tesla T4 GPU using Adam (`lr=0.001`), MSE noise-prediction loss, gradient clipping (`max_norm=1.0`), `ReduceLROnPlateau` scheduling, and automated model checkpointing—reducing validation MSE loss from `0.1510` (Epoch 1) to `0.1107` (Epoch 17).

---

### 2. CNN Image Classifier — *The CNN Eagle* (`Neural_Network_Zoo`)
*Team DataProxy Presentation & Interactive Model*

An applied deep dive into **Convolutional Neural Networks (CNNs)** connecting biological visual acuity to hierarchical feature extraction (edges $\rightarrow$ textures $\rightarrow$ object parts).

* **Interactive Model:** Trained and deployed a live binary image classifier using **Google Teachable Machine** (`50` epochs, batch size `16`, learning rate `0.001`) to distinguish *Eagle* vs. *Non-Eagle* images in real time.
  * 🔗 **[Try the Live Teachable Machine Model](https://teachablemachine.withgoogle.com/models/-4NXx_mH6/)**
* **Key Contributions:**
  * Designed the interactive model demonstration mapping input pixels through convolutional/pooling layers to output class confidence scores.
  * Analyzed real-world CNN deployment pipelines across **Medical Imaging** (radiology anomaly heatmaps), **Autonomous Driving** (real-time object detection and trajectory prediction), and **Facial Recognition** (biometric feature embeddings).

---

### 3. *ScamGuard AI* — Senior Fraud Protection Assistant ([Capstone ScamGuard AI](https://github.com/BrandonLee-98/ScamGuard-DataProxy))
An accessible, Streamlit-based AI security assistant designed to protect older adults from phone, SMS, and email scams through real-time message analysis and interactive training.

* **Agentic Architecture:** Powered by **LangChain** (`AgentExecutor` with OpenAI `gpt-4o-mini` tool-calling) and an explicit intent router supporting **Analyze Message**, **Practice Scam Simulation**, **Verify Number/Link**, and **Report & Action Steps**.
* **Safety & Risk Engine:**
  * **PII Guardrails:** Pre-inference regex scrubbing automatically redacts SSNs, credit card numbers, emails, and phone numbers before external API calls.
  * **4-Tier Weighted Risk Scorer:** Evaluates urgency cues, payment/gift-card demands, impersonation signals, and suspicious links into clear action tiers (*Low Risk*, *Caution*, *High Risk*, *Critical Scam Alert*).
  * **Live Threat Intelligence:** Integrates the **Tavily Search API** for live FTC/AARP scam verification with an automatic offline threat-database fallback.
* **Accessible UI:** High-contrast, large-typography Streamlit interface with one-click preset scenarios and a downloadable Senior Fraud Safety Checklist.

---

## 📂 Repository Structure

```text
Brandon-Matias-Deep-Learning-ITAI2376/
├── Midterm_Diffusion_FashionMNIST/
│   ├── L09_Diffusion_FashionMNIST.ipynb    # PyTorch Conditional U-Net Diffusion notebook
│   ├── Midterm_Analysis_Report.pdf         # Architecture, training & practical analysis
│   └── Contribution_Journal.pdf            # Engineering log & debugging documentation
├── Neural_Network_Zoo/
│   ├── The_CNN_Eagle_Presentation.pdf      # Visual breakdown of CNN mechanics & applications
│   └── Contribution_Journal.pdf            # Team roles & interactive demo documentation
├── Capstone_ScamGuard_AI/
│   ├── app.py                              # Streamlit + LangChain ScamGuard application
│   ├── ScamGuard_AI_Report.pdf             # Comprehensive Project Report
│   ├── ScamGuard_Scenario_Library.pdf      # A library of example scenarios for ScamGaurd
│   ├── test_scamguard.ipynb                # Colab notebook testing the application
│   └── requirements.txt                    # Project dependencies
└── README.md
```

---

## 🛠️ Technical Stack

| Domain | Technologies & Concepts |
| :--- | :--- |
| **Deep Learning Frameworks** | PyTorch, Torchvision, Einops, Google Teachable Machine |
| **Neural Architectures** | U-Net Diffusion Models (DDPM), Convolutional Neural Networks (CNNs), Sinusoidal & Class Embeddings |
| **LLM & Agentic Engineering** | LangChain (`AgentExecutor`), OpenAI API (`gpt-4o-mini`), Tavily Search API |
| **Data & Visualization** | NumPy, Matplotlib, PIL, Streamlit |
| **Compute & Workflow** | Google Colab (CUDA / Tesla T4 GPU), Git & GitHub |

---

## ⚙️ Getting Started

### Running the Diffusion Model Notebook
1. Open `Midterm_Diffusion_FashionMNIST/L09_Diffusion_FashionMNIST.ipynb` in **Google Colab** or a local Jupyter environment with PyTorch installed.
2. Enable GPU acceleration (`Runtime > Change runtime type > T4 GPU`) for optimal training speed.
3. Run cells sequentially to download Fashion-MNIST, visualize forward noise schedules, train the U-Net, and generate class-conditioned samples.

### Running ScamGuard AI Locally
```bash
# Clone the repository
git clone https://github.com/BrandonLee-98/Brandon-Matias-Deep-Learning-ITAI2376.git
cd Brandon-Matias-Deep-Learning-ITAI2376/Capstone_ScamGuard_AI

# Install dependencies
pip install -r requirements.txt

# Set API keys (or enter them in the Streamlit sidebar)
export OPENAI_API_KEY="your-openai-key"
export TAVILY_API_KEY="your-tavily-key"

# Launch the app
streamlit run app.py
```

---

## 📫 Connect & Portfolio

* **Main AI Course Portfolio:** [BrandonLee-98 AI Portfolio](https://github.com/BrandonLee-98/AI-Portfolio-Brandon-Matias/)
* **LinkedIn:** [linkedin.com/in/brandonmatias](https://www.linkedin.com/in/brandonmatias)
* **Email:** [bmatias98@outlook.com](mailto:bmatias98@outlook.com)
