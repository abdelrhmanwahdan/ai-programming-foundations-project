# Project Instructions — AI Programming Foundations Project

(Captured verbatim from Udacity cd001-capstone, module 2 → "Instructions")

Follow the tasks in order. Each builds on the previous one.

## What you will submit

1. `data_workflow.ipynb`
2. `module_summary.pdf` (write it in `module_summary.docx` from the APA template, export to PDF before submitting)
3. `requirements.txt`
4. `README.md`
5. A GitHub repository link showing multiple commits and at least one additional branch

## Task 1 — Choose your dataset

Recommended (pick one, or bring your own):
- Titanic – Machine Learning from Disaster — https://www.kaggle.com/c/titanic/data
- Iris (flower measurements) — https://archive.ics.uci.edu/dataset/53/iris
- Wine (chemical properties and quality scores) — https://archive.ics.uci.edu/dataset/186/wine+quality
- NYC Airbnb Listings — https://www.kaggle.com/datasets/dgomonov/new-york-city-airbnb-open-data

Your own dataset must: have ≥200 rows, ≥5 columns, be a CSV, be safe/appropriate for academic use.

Download it and place it in `data/` next to the notebook.

## Task 2 — Create your GitHub repository

- Create a new GitHub repo named exactly: `ai-programming-foundations-project`
- Clone it locally
- Create at least one additional branch for development work
- Commit regularly as you complete each task → repo ends up with **at least two branches**

## Task 3 — Set up your notebook

- Create `data_workflow.ipynb`
- First Markdown cell: your name, the dataset you selected, a 2–3 sentence project description

## Task 4 — Import libraries and load your dataset

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

df = pd.read_csv("your_dataset.csv")
df.head()
```

## Task 5 — Build your data cleaning functions

At least **two** cleaning functions, each with a docstring explaining what it does. Apply them to
your dataset.

## Task 6 — Write an exploratory analysis function

One or more EDA functions/cells: summary statistics, grouped/filtered views, correlation checks. Run
and review output.

## Task 7 — Create three visualizations

At least **three** visualizations (Matplotlib/Seaborn), each with a title and labeled axes.

## Task 8 — Write your summary and interpretation

Markdown section, complete sentences, covering: what you learned, interesting patterns/insights,
limitations/assumptions, anything surprising or unclear.

## Task 9 — Create your README (short run instructions only)

`README.md` must include:
- Project Description (2–4 sentences)
- What you built
- What dataset you used (name + link)
- How to Run the Project: how to install dependencies, how to open/run `data_workflow.ipynb`

`requirements.txt`:
```bash
pip install -r requirements.txt     # how the reviewer installs deps
pip freeze > requirements.txt       # how you generate the file
```

**Important:** no long explanations or citations in the README — those belong in
`module_summary.pdf`. A reviewer should be able to follow the README and run the notebook
successfully.

## Task 10 — Summary & Interpretation (with academic citations)

Write a separate report, `module_summary.pdf`. You must read and cite the required peer-reviewed
article:

> **Reproducible Data Science with Python: An Open Learning Resource**
> https://www.researchgate.net/publication/364706809_Reproducible_Data_Science_with_Python_An_Open_Learning_Resource

Use it to support at least one workflow/reproducibility/design decision you made. Also find and cite
**at least one other** peer-reviewed scholarly source supporting a relevant best-practice claim. Both
must appear as in-text citations and in the References section.

Required report sections (already pre-built as headings in `module_summary.docx` — see that file):

1. **Overview** (2–4 sentences) — what you built, dataset name + link
2. **Dataset Description** (3–6 sentences) — what it represents, size, key variables
3. **Workflow Description** (high level) — ingestion, cleaning, EDA, visualizations, summary
4. **Key Decisions and Assumptions** — cleaning choices, EDA focus, what each plot shows (cite
   best-practice claims: missing data, reproducibility, bias, visualization choices)
5. **Results and Interpretation** — most important patterns, refer to Figure 1/2/3
6. **Responsible Practice (Bias and Data Quality)** — where cleaning/data handling could introduce
   bias or misleading results, and what you did/would do about it
7. **Reproducibility** — how someone else reruns your work; mention `requirements.txt` and your
   Git workflow (commits/branching)
8. **Future Integration Reflections** (3–6 sentences, answer all three):
   1. How would this workflow change if the data were used to train an ML model?
   2. What would you prepare/check before using this data to train a neural network?
   3. Where could agentic automation help or be risky in this workflow?
9. **Sources and Citations (Required)** — References list; acceptable sources: official
   documentation (Python/Pandas/Matplotlib/Git), university/textbook resources, peer-reviewed
   articles/conference papers.

## Submission checklist

- [ ] GitHub repo `ai-programming-foundations-project`: multiple commits + ≥1 additional branch, all files included
- [ ] Notebook: dataset loads correctly, 2+ cleaning functions w/ docstrings, 1+ EDA function,
      3+ labeled visualizations, summary section, **no execution errors** (run top-to-bottom, clean kernel)
- [ ] README: project description, reproducibility instructions, how to run, how to install deps
- [ ] `requirements.txt` created via `pip freeze > requirements.txt`
- [ ] Written report: in-text citations, References section, ≥2 credible APA-7 sources (required
      article + ≥1 more), content grounded in your own dataset/code/visualizations, Future
      Integration Reflections included
