# Machine Learning Pipeline with DVC

An end-to-end machine learning pipeline project using **Data Version Control (DVC)** to manage datasets, track pipeline stages, and support reproducible machine learning experiments.

## Project Overview

This project demonstrates the use of DVC for managing machine learning workflows, including data preparation, feature engineering, model development, and evaluation.

It organizes the machine learning workflow into separate components, making it easier to manage data artifacts, track changes, and reproduce experiments.

## Key Features

- Data versioning and management using DVC.
- Structured machine learning pipeline.
- Data preparation and feature engineering.
- Serialized feature datasets using Python pickle files.
- Parameter management through YAML configuration.
- Pipeline tracking using `dvc.yaml` and `dvc.lock`.
- GitHub Actions workflow integration through CML.

## Technology Stack

- **Programming Language:** Python
- **Machine Learning Workflow:** DVC
- **Data Formats:** XML, TSV, Pickle
- **Configuration:** YAML
- **Version Control:** Git, GitHub
- **CI/CD:** GitHub Actions, CML

## Project Structure

```text
ml-pipeline-with-dvc/
├── .github/
│   └── workflows/
│       └── cml.yaml
├── data/
│   ├── prepared/
│   └── data.xml
├── data-prepared/
│   ├── train.tsv
│   └── test.tsv
├── data-features/
│   ├── train.pkl
│   └── test.pkl
├── eval/
├── models/
├── src/
├── .dvcignore
├── .gitignore
├── data.dvc
├── dvc.yaml
├── dvc.lock
├── params.yaml
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.x
- Git
- DVC

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/alishban18/ml-pipeline-with-dvc.git
cd ml-pipeline-with-dvc
```

**2. Install DVC**

```bash
pip install dvc
```

Install the additional Python dependencies required by the project.

**3. Reproduce the pipeline**

```bash
dvc repro
```

DVC uses the pipeline configuration to execute the defined stages and manage their dependencies.

**4. Inspect pipeline status**

```bash
dvc status
```

## Configuration

The project uses:

- `dvc.yaml` to define pipeline stages and dependencies.
- `dvc.lock` to track pipeline execution state.
- `params.yaml` to manage configurable parameters.
- `data.dvc` to track data artifacts.

## Objectives

- Understand machine learning pipeline organization.
- Implement data and artifact versioning using DVC.
- Improve experiment reproducibility.
- Organize data preparation, feature engineering, and model evaluation.
- Explore workflow automation using GitHub Actions and CML.

## License

Specify the applicable project license here.
