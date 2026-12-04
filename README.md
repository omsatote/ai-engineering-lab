<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=230&section=header&text=AI%20Engineering%20Lab&fontSize=52&fontColor=ffffff&desc=Learn%20it.%20Train%20it.%20Break%20it.%20Document%20it.&descSize=18&fontAlignY=38&descAlignY=58" alt="AI Engineering Lab banner" width="100%"/>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=6366F1&center=true&vCenter=true&width=620&height=45&lines=Learn+PyTorch+by+building;Train+models+from+scratch;Debug+and+document+every+experiment;From+notebooks+to+AI+engineering" alt="Typing animation"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/PyTorch-2.x-EE4C2C?logo=pytorch&logoColor=white" alt="PyTorch"/>
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white" alt="Jupyter"/>
  <img src="https://img.shields.io/badge/Google%20Colab-Ready-F9AB00?logo=googlecolab&logoColor=white" alt="Colab"/>
  <img src="https://img.shields.io/badge/status-in%20progress-yellow" alt="Status"/>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen" alt="PRs welcome"/>
</p>

<p align="center">
  <img src="https://img.shields.io/github/last-commit/omsatote/ai-engineering-lab?color=6366f1" alt="Last commit"/>
  <img src="https://img.shields.io/github/repo-size/omsatote/ai-engineering-lab?color=ee4c2c" alt="Repo size"/>
  <img src="https://img.shields.io/github/stars/omsatote/ai-engineering-lab?style=social" alt="Stars"/>
  <img src="https://img.shields.io/github/forks/omsatote/ai-engineering-lab?style=social" alt="Forks"/>
  <img src="https://komarev.com/ghpvc/?username=omsatote&label=Profile%20views&color=blueviolet" alt="Profile views"/>
</p>

---

## 📖 About

This repository is my personal lab for **AI engineering**. Each notebook is a small, self-contained experiment: build it, train it, break it, and write down what I learned.

The goal is to understand the full workflow behind a model, not only the model itself: data loading, training loops, evaluation, and the engineering practices that make training reproducible.

> [!NOTE]
> This is a living repository. New experiments and notes are added as I learn.

## 📑 Table of Contents

- [Highlights](#-highlights)
- [Training Pipeline](#-training-pipeline)
- [Repository Structure](#-repository-structure)
- [Key Concepts](#-key-concepts)
- [Tech Stack](#-tech-stack)
- [Getting Started](#-getting-started)
- [Results](#-results)
- [Learning Focus](#-learning-focus)
- [Roadmap](#-roadmap)
- [Resources](#-resources)
- [FAQ](#-faq)
- [GitHub Stats](#-github-stats)
- [Author](#-author)

## ✨ Highlights

| 🧱 Hands-on | 🔁 Reproducible | 📓 Documented | 🚀 Growing |
| :---: | :---: | :---: | :---: |
| Every concept is built in code | Notebooks run top to bottom | Notes and results sit next to the code | New experiments added regularly |

<p align="center">
  <a href="https://github.com/omsatote/ai-engineering-lab">
    <img src="https://github-readme-stats.vercel.app/api/pin/?username=omsatote&repo=ai-engineering-lab&theme=tokyonight&hide_border=true" alt="Repo card"/>
  </a>
</p>

## 🔄 Training Pipeline

<p align="center">
  <img src="https://img.shields.io/badge/1%20Data-6366f1?style=for-the-badge" alt="Data"/>
  <b>→</b>
  <img src="https://img.shields.io/badge/2%20DataLoader-8b5cf6?style=for-the-badge" alt="DataLoader"/>
  <b>→</b>
  <img src="https://img.shields.io/badge/3%20Model-ec4899?style=for-the-badge" alt="Model"/>
  <b>→</b>
  <img src="https://img.shields.io/badge/4%20Loss-ee4c2c?style=for-the-badge" alt="Loss"/>
  <b>→</b>
  <img src="https://img.shields.io/badge/5%20Optimizer-f59e0b?style=for-the-badge" alt="Optimizer"/>
  <b>→</b>
  <img src="https://img.shields.io/badge/6%20Evaluate-10b981?style=for-the-badge" alt="Evaluate"/>
</p>

<p align="center"><i>Steps 3 to 5 repeat for every epoch, then the model is evaluated and saved.</i></p>

| Step | What happens |
| :---: | --- |
| 1 | Load and prepare the dataset |
| 2 | Wrap it in a DataLoader for batching and shuffling |
| 3 | Forward pass: the model makes predictions |
| 4 | Loss function measures how wrong the predictions are |
| 5 | Backward pass and optimizer step update the weights |
| 6 | Evaluate on validation data and save the model |

## 📂 Repository Structure

    ai-engineering-lab/
    ├── PyTorch Training.ipynb              # PyTorch training fundamentals
    ├── _pytorch2_training_pipeline.ipynb   # Training pipeline using PyTorch 2.x
    └── README.md

| Notebook | What it covers |
| --- | --- |
| `PyTorch Training.ipynb` | Core PyTorch training workflow: datasets, model, loss, optimizer, training loop |
| `_pytorch2_training_pipeline.ipynb` | A structured, end-to-end training pipeline built with PyTorch 2.x |

## 🧩 Key Concepts

| Concept | In one line |
| --- | --- |
| **Tensor** | The basic data container in PyTorch, like a NumPy array that can run on a GPU |
| **Autograd** | Automatically computes gradients for backpropagation |
| **Dataset / DataLoader** | Load data in batches, with shuffling |
| **Loss function** | Measures the gap between predictions and the truth |
| **Optimizer** | Updates model weights using the gradients |
| **Epoch** | One full pass over the training data |
| **Overfitting** | Model does well on training data but poorly on new data |

## 🛠️ Tech Stack

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch"/>
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter"/>
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy"/>
  <img src="https://img.shields.io/badge/Matplotlib-11557c?style=for-the-badge&logo=plotly&logoColor=white" alt="Matplotlib"/>
  <img src="https://img.shields.io/badge/Google%20Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white" alt="Google Colab"/>
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git"/>
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  <img src="https://img.shields.io/badge/VS%20Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white" alt="VS Code"/>
</p>

## 🚀 Getting Started

### 1. Clone the repository

    git clone https://github.com/omsatote/ai-engineering-lab.git
    cd ai-engineering-lab

### 2. Create a virtual environment (recommended)

    python -m venv venv

    # Windows
    venv\Scripts\activate

    # macOS / Linux
    source venv/bin/activate

### 3. Install dependencies

    pip install torch torchvision jupyter matplotlib numpy

> [!TIP]
> For GPU support, install the PyTorch build that matches your CUDA version from the [official PyTorch site](https://pytorch.org/get-started/locally/).

### 4. Launch Jupyter

    jupyter notebook

Open any notebook and run the cells from top to bottom.

### ☁️ Run on Google Colab

Upload a notebook to [Google Colab](https://colab.research.google.com/), then go to **Runtime → Change runtime type → GPU** for faster training.

<p>
  <a href="https://colab.research.google.com/"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"/></a>
</p>

## 📊 Results

> [!IMPORTANT]
> The two graphs below are **sample curves** that show what a healthy training run looks like. They are not the real results of these notebooks. Replace them with your own plots when ready.

<p align="center">
  <img src="https://quickchart.io/chart?w=600&h=340&bkg=white&c=%7Btype:%27line%27,data:%7Blabels:%5B1,2,3,4,5,6,7,8,9,10%5D,datasets:%5B%7Blabel:%27Train%20loss%27,data:%5B2.3,1.6,1.2,0.95,0.78,0.65,0.56,0.5,0.45,0.42%5D,fill:false,borderColor:%27%23ee4c2c%27%7D,%7Blabel:%27Validation%20loss%27,data:%5B2.4,1.8,1.4,1.15,1.0,0.9,0.84,0.8,0.78,0.77%5D,fill:false,borderColor:%27%236366f1%27%7D%5D%7D,options:%7Btitle:%7Bdisplay:true,text:%27Sample:%20Training%20vs%20Validation%20Loss%27%7D,scales:%7BxAxes:%5B%7BscaleLabel:%7Bdisplay:true,labelString:%27Epoch%27%7D%7D%5D,yAxes:%5B%7BscaleLabel:%7Bdisplay:true,labelString:%27Loss%27%7D%7D%5D%7D%7D%7D" alt="Sample loss curve" width="48%"/>
  <img src="https://quickchart.io/chart?w=600&h=340&bkg=white&c=%7Btype:%27line%27,data:%7Blabels:%5B1,2,3,4,5,6,7,8,9,10%5D,datasets:%5B%7Blabel:%27Train%20accuracy%27,data:%5B22,38,50,58,65,70,74,77,79,81%5D,fill:false,borderColor:%27%2310b981%27%7D,%7Blabel:%27Validation%20accuracy%27,data:%5B20,35,46,53,58,62,64,66,67,67%5D,fill:false,borderColor:%27%23f59e0b%27%7D%5D%7D,options:%7Btitle:%7Bdisplay:true,text:%27Sample:%20Accuracy%20%28%25%29%27%7D,scales:%7BxAxes:%5B%7BscaleLabel:%7Bdisplay:true,labelString:%27Epoch%27%7D%7D%5D,yAxes:%5B%7BscaleLabel:%7Bdisplay:true,labelString:%27Accuracy%20%25%27%7D%7D%5D%7D%7D%7D" alt="Sample accuracy curve" width="48%"/>
</p>

**How to read them:**

| Pattern | What it means |
| --- | --- |
| Both losses go down | The model is learning |
| Validation loss flattens or rises while train loss keeps falling | Overfitting |
| Both stay high | Underfitting, so try a bigger model or more training |

<!--
To show your real plots, save them to an assets folder in the repo and use:
<img src="assets/training_loss.png" alt="Training loss curve" width="48%"/>
<img src="assets/accuracy.png" alt="Accuracy curve" width="48%"/>
-->

## 🧠 Learning Focus

<p align="center">
  <img src="https://quickchart.io/chart?w=520&h=320&bkg=white&c=%7Btype:%27doughnut%27,data:%7Blabels:%5B%27PyTorch%20basics%27,%27Training%20pipelines%27,%27Evaluation%20and%20debugging%27,%27Deployment%20and%20MLOps%27%5D,datasets:%5B%7Bdata:%5B35,25,20,20%5D,backgroundColor:%5B%27%236366f1%27,%27%23ee4c2c%27,%27%23f59e0b%27,%27%2310b981%27%5D%7D%5D%7D,options:%7Btitle:%7Bdisplay:true,text:%27Focus%20of%20this%20lab%27%7D%7D%7D" alt="Learning focus chart" width="46%"/>
  <img src="https://quickchart.io/chart?w=600&h=320&bkg=white&c=%7Btype:%27horizontalBar%27,data:%7Blabels:%5B%27PyTorch%27,%27Training%20pipelines%27,%27Evaluation%27,%27Transformers%27,%27LLMs%20and%20RAG%27,%27Deployment%27%5D,datasets:%5B%7Blabel:%27Progress%20%25%27,data:%5B60,55,30,15,15,10%5D,backgroundColor:%5B%27%236366f1%27,%27%238b5cf6%27,%27%23ec4899%27,%27%23ee4c2c%27,%27%23f59e0b%27,%27%2310b981%27%5D%7D%5D%7D,options:%7Blegend:%7Bdisplay:false%7D,title:%7Bdisplay:true,text:%27Learning%20progress%20%28self-rated%29%27%7D,scales:%7BxAxes:%5B%7Bticks:%7Bmin:0,max:100%7D%7D%5D%7D%7D%7D" alt="Learning progress chart" width="50%"/>
</p>

<p align="center"><i>Both charts are self-rated placeholders. Edit the numbers as you progress.</i></p>

| Area | Topics |
| --- | --- |
| **PyTorch** | Tensors, autograd, training loops |
| **Pipelines** | Datasets, DataLoaders, checkpoints |
| **Evaluation** | Loss curves, accuracy, debugging |
| **Next** | Transformers, LLM APIs and RAG, FastAPI and Docker |

## 🗺️ Roadmap

- [x] PyTorch training basics
- [x] PyTorch 2.x training pipeline
- [ ] Model evaluation and metrics
- [ ] Transformers and NLP experiments
- [ ] Working with LLM APIs and RAG
- [ ] Model deployment (FastAPI + Docker)
- [ ] Experiment tracking and MLOps basics

| Phase | Focus | Status |
| :---: | --- | :---: |
| 1 | PyTorch fundamentals | ✅ Done |
| 2 | Training pipelines | ✅ Done |
| 3 | Evaluation and metrics | 🔄 Next |
| 4 | Transformers and NLP | ⏳ Planned |
| 5 | LLMs, RAG, deployment | ⏳ Planned |

## 📚 Resources

- [PyTorch Documentation](https://pytorch.org/docs/stable/index.html)
- [PyTorch Tutorials](https://pytorch.org/tutorials/)
- [Hugging Face Course](https://huggingface.co/learn)
- [Google Colab](https://colab.research.google.com/)
- [Papers With Code](https://paperswithcode.com/)

## ❓ FAQ

<details>
<summary><b>Do I need a GPU to run these notebooks?</b></summary>
<br>
No. They run on CPU, just slower. Google Colab gives you a free GPU if you want faster training.
</details>

<details>
<summary><b>Which Python version should I use?</b></summary>
<br>
Python 3.10 or newer is recommended.
</details>

<details>
<summary><b>Can I reuse this code?</b></summary>
<br>
Yes. It is a learning repo, so feel free to fork it, experiment and build on it.
</details>

## 📈 GitHub Stats

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=omsatote&show_icons=true&theme=tokyonight&hide_border=true" alt="GitHub stats"/>
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=omsatote&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages"/>
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=omsatote&theme=tokyonight&hide_border=true" alt="GitHub streak"/>
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=omsatote&theme=tokyo-night&hide_border=true" alt="Contribution activity graph" width="100%"/>
</p>

<p align="center">
  <img src="https://github-profile-trophy.vercel.app/?username=omsatote&theme=tokyonight&no-frame=true&row=1&column=6" alt="GitHub trophies"/>
</p>

## 🤝 Contributing

This is a learning repo, but suggestions and improvements are welcome.

1. Fork the repository
2. Create a branch for your change
3. Commit and push your changes
4. Open a pull request

## 👤 Author

<p align="center">
  <img src="https://github.com/omsatote.png" width="110" style="border-radius:50%" alt="Om Satote"/>
</p>

<p align="center"><b>Om Satote</b><br/>MERN Stack Developer and AI Engineer</p>

<p align="center">
  <a href="https://github.com/omsatote"><img src="https://img.shields.io/badge/GitHub-omsatote-181717?logo=github" alt="GitHub"/></a>
  <a href="https://www.linkedin.com/in/om-satote/"><img src="https://img.shields.io/badge/LinkedIn-om--satote-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://my-portfolio-vercel-nu.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-Visit-ff5722?logo=vercel&logoColor=white" alt="Portfolio"/></a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=100&section=footer" width="100%" alt="footer"/>
</p>

<p align="center">⭐ If you find this repo useful, consider giving it a star!</p>
