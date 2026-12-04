<p align="center">
  <img src="assets/banner1.svg" alt="AI Engineering Lab banner" width="100%"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/PyTorch-2.x-EE4C2C?logo=pytorch&logoColor=white" alt="PyTorch"/>
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white" alt="Jupyter"/>
  <img src="https://img.shields.io/badge/Google%20Colab-Ready-F9AB00?logo=googlecolab&logoColor=white" alt="Colab"/>
  <img src="https://img.shields.io/badge/status-in%20progress-yellow" alt="Status"/>
  <img src="https://img.shields.io/github/last-commit/omsatote/ai-engineering-lab" alt="Last commit"/>
  <img src="https://img.shields.io/github/stars/omsatote/ai-engineering-lab?style=social" alt="Stars"/>
</p>

---

## 📖 About

This repository is my personal lab for **AI engineering**. Each notebook is a small, self-contained experiment: build it, train it, break it, and write down what I learned.

The goal is to understand the full workflow behind a model, not only the model itself: data loading, training loops, evaluation, and the engineering practices that make training reproducible.

## 📑 Table of Contents

- [Training Pipeline](#-training-pipeline)
- [Repository Structure](#-repository-structure)
- [Tech Stack](#-tech-stack)
- [Getting Started](#-getting-started)
- [Results](#-results)
- [Learning Focus](#-learning-focus)
- [Roadmap](#-roadmap)
- [Author](#-author)

## 🔄 Training Pipeline

<p align="center">
  <img src="assets/pipeline.svg" alt="Training pipeline overview" width="100%"/>
</p>

The same loop that runs inside the notebooks, step by step:

```mermaid
flowchart LR
    A[Load Data] --> B[Forward Pass]
    B --> C[Compute Loss]
    C --> D[Backward Pass]
    D --> E[Optimizer Step]
    E --> F{More epochs?}
    F -- Yes --> B
    F -- No --> G[Evaluate and Save Model]
```

## 📂 Repository Structure

```
ai-engineering-lab/
├── assets/                             # Images and result plots used in this README
├── PyTorch Training.ipynb              # PyTorch training fundamentals
├── _pytorch2_training_pipeline.ipynb   # Training pipeline using PyTorch 2.x
└── README.md
```

| Notebook | What it covers |
| --- | --- |
| `PyTorch Training.ipynb` | Core PyTorch training workflow: datasets, model, loss, optimizer, training loop |
| `_pytorch2_training_pipeline.ipynb` | A structured, end-to-end training pipeline built with PyTorch 2.x |

## 🛠️ Tech Stack

<p>
  <img src="https://skillicons.dev/icons?i=python,pytorch,jupyter,git,github,vscode" alt="Tech stack icons"/>
</p>

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/omsatote/ai-engineering-lab.git
cd ai-engineering-lab
```

### 2. Create a virtual environment (recommended)

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install torch torchvision jupyter matplotlib numpy
```

> For GPU support, install the PyTorch build that matches your CUDA version from the [official PyTorch site](https://pytorch.org/get-started/locally/).

### 4. Launch Jupyter

```bash
jupyter notebook
```

Open any notebook and run the cells from top to bottom.

### ☁️ Run on Google Colab

Upload a notebook to [Google Colab](https://colab.research.google.com/), then go to **Runtime → Change runtime type → GPU** for faster training.

## 📊 Results

Add your real plots here after running the notebooks. Save them into the `assets/` folder and the images below will show up.

| Training Loss | Validation Accuracy |
| :---: | :---: |
| <img src="assets/training_loss.png" alt="Training loss curve" width="400"/> | <img src="assets/accuracy.png" alt="Accuracy curve" width="400"/> |

**How to export a plot from a notebook:**

```python
import matplotlib.pyplot as plt

plt.figure(figsize=(6, 4))
plt.plot(train_losses, label="Train loss")
plt.plot(val_losses, label="Validation loss")
plt.xlabel("Epoch")
plt.ylabel("Loss")
plt.title("Training vs Validation Loss")
plt.legend()
plt.grid(True, alpha=0.3)
plt.savefig("assets/training_loss.png", dpi=150, bbox_inches="tight")
plt.show()
```

## 🧠 Learning Focus

```mermaid
pie showData
    title Where my time goes in this lab
    "PyTorch training basics" : 35
    "Training pipelines" : 25
    "Evaluation and debugging" : 20
    "Deployment and MLOps" : 20
```

```mermaid
mindmap
  root((AI Engineering Lab))
    PyTorch
      Tensors
      Autograd
      Training loops
    Pipelines
      Datasets
      DataLoaders
      Checkpoints
    Evaluation
      Loss curves
      Accuracy
      Debugging
    Next
      Transformers
      LLM APIs and RAG
      FastAPI and Docker
```

## 🗺️ Roadmap

```mermaid
timeline
    title Learning Roadmap
    Done : PyTorch training basics : PyTorch 2.x training pipeline
    Next : Evaluation and metrics : Transformers and NLP
    Later : LLM APIs and RAG : Deployment with FastAPI and Docker : MLOps and experiment tracking
```

- [x] PyTorch training basics
- [x] PyTorch 2.x training pipeline
- [ ] Model evaluation and metrics
- [ ] Transformers and NLP experiments
- [ ] Working with LLM APIs and RAG
- [ ] Model deployment (FastAPI + Docker)
- [ ] Experiment tracking and MLOps basics

## 📈 GitHub Stats

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=omsatote&show_icons=true&theme=tokyonight&hide_border=true" alt="GitHub stats"/>
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=omsatote&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages"/>
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=omsatote&theme=tokyo-night&hide_border=true" alt="Contribution activity graph" width="100%"/>
</p>

## 🤝 Contributing

This is a learning repo, but suggestions and improvements are welcome. Feel free to open an issue or submit a pull request.

## 👤 Author

**Om Satote**: MERN Stack Developer & AI Engineer

<p>
  <a href="https://github.com/omsatote"><img src="https://img.shields.io/badge/GitHub-omsatote-181717?logo=github" alt="GitHub"/></a>
  <a href="https://www.linkedin.com/in/om-satote/"><img src="https://img.shields.io/badge/LinkedIn-om--satote-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://my-portfolio-vercel-nu.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-Visit-ff5722?logo=vercel&logoColor=white" alt="Portfolio"/></a>
</p>

---

<p align="center">⭐ If you find this repo useful, consider giving it a star!</p>
