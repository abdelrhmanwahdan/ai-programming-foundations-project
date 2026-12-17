# AI Programming Foundations Project

## Project Description

This project is a reproducible data workflow built with Python. It loads the Titanic passenger data, cleans it with three documented functions, explores it with a summary function, and visualizes survival patterns in three labeled figures. The notebook is a foundation for later machine learning, deep learning, and agentic AI projects; no model is trained here.

**Dataset:** Titanic – Machine Learning from Disaster — https://www.kaggle.com/c/titanic/data (891 rows, 12 columns; included as `data/titanic.csv`)

## How to Run

1. Clone this repo and `cd` into it.
2. Use Python 3.12 or newer (required by the pinned packages). (Recommended) Create a virtual environment, then install dependencies:
   ```bash
   python -m venv .venv && source .venv/bin/activate
   pip install -r requirements.txt
   ```
3. Open and run `data_workflow.ipynb` top to bottom (Jupyter Notebook / JupyterLab / VS Code):
   ```bash
   jupyter notebook data_workflow.ipynb
   ```
