# AI Network Attack Classification Project

This project contains Jupyter notebooks for training and testing binary and multiclass neural network models for network attack classification.

## Project Structure

```text
my-ai-project/
├── data/                # Optional datasets
├── notebooks/           # Jupyter notebooks
│   ├── project.ipynb
│   ├── binary_class_model.ipynb
│   ├── multiclass_model.ipynb
│   └── test_pipeline.ipynb
├── src/                 # Python scripts, if added later
├── models/              # Saved models and encoders
├── requirements.txt     # Python dependencies
├── README.md            # Project explanation
└── .gitignore
```

## Notebooks

- `notebooks/project.ipynb`: Main pipeline notebook.
- `notebooks/binary_class_model.ipynb`: Trains the binary classification model.
- `notebooks/multiclass_model.ipynb`: Trains the multiclass classification model.
- `notebooks/test_pipeline.ipynb`: Tests the saved pipeline/model workflow.

## Setup

Create and activate a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Start Jupyter:

```bash
jupyter notebook
```

## Data

The notebooks currently expect the CICIDS-style CSV datasets used for network attack classification. Place datasets in the `data/` folder, or update the dataset paths inside the notebooks.

Large dataset files are ignored by Git through `.gitignore`.

## Models

Saved model files such as `.h5`, `.pkl`, and `.joblib` should go in the `models/` folder.

Large model artifacts are ignored by Git by default.
