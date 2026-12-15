# Environment Setup — AI Programming Foundations Project

(Captured verbatim from Udacity cd001-capstone, module 2 → "Environment Setup". Local-machine path —
no VM needed for this project.)

1. **Install Python 3.x** — any recent Python 3 (3.9+). Already installed if you did the Nanodegree
   projects.
2. **Install Jupyter** — Jupyter Notebook, JupyterLab, VS Code + Jupyter extension, or Anaconda
   (bundles Jupyter). Via pip:
   ```bash
   pip install notebook
   jupyter notebook
   ```
3. **Install required libraries**:
   ```bash
   pip install numpy pandas matplotlib seaborn
   ```
   (Already available if using Anaconda.)
4. **Install & set up Git**, connected to your GitHub account:
   ```bash
   git --version
   ```
   If missing: https://git-scm.com/downloads . You must be able to clone the repo, create branches,
   commit and push.
5. **Validate your environment** — in a new notebook:
   ```python
   import numpy as np
   import pandas as pd
   import matplotlib.pyplot as plt
   import seaborn as sns
   ```
   No errors → ready. Then test loading your dataset:
   ```python
   df = pd.read_csv("your_dataset.csv")
   df.head()
   ```
6. **Create `requirements.txt`** right before submitting:
   ```bash
   pip freeze > requirements.txt
   ```

## Recommended: isolate this project in its own virtualenv (local laptop, no VM, your GPU stays free for later projects)

```bash
cd "01-ai-programming-foundations"
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install numpy pandas matplotlib seaborn notebook jupyterlab
```

This project does not use the GPU — it's pure pandas/NumPy/matplotlib. GPU setup starts mattering
from Project 4 (Applied ML) onward; that project's own `ENVIRONMENT_SETUP.md` will cover
CUDA/PyTorch/TensorFlow + your local GPU.
