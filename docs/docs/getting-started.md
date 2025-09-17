# Getting Started

This guide will help you set up and start working with the Foundation ML project.

## Prerequisites

- Python 3.10
- [uv](https://docs.astral.sh/uv/) package manager (recommended) or pip
- Git

## Installation

### 1. Clone the Repository

```bash
git clone <repository-url>
cd foundation-ml
```

### 2. Set Up Python Environment

The project uses uv for dependency management. Create and activate a virtual environment:

```bash
# Create virtual environment
make create_environment

# Activate the environment
.\.venv\Scripts\activate  # Windows PowerShell
# source ./.venv/bin/activate  # Unix/macOS
```

### 3. Install Dependencies

```bash
# Install all project dependencies
make requirements
```

This will install all packages listed in `pyproject.toml`, including:
- Data science libraries (pandas, numpy, scikit-learn)
- Development tools (black, flake8, isort, pytest)
- Visualization (matplotlib)
- Logging (loguru)
- CLI framework (typer)
- Jupyter ecosystem (jupyterlab, notebook)

## Project Structure Overview

The project follows the Cookiecutter Data Science structure:

```
├── data/               # Data storage (raw, interim, processed, external)
├── docs/               # Documentation (this site)
├── foundation_ml/      # Source code package
├── models/             # Trained models and model artifacts
├── notebooks/          # Jupyter notebooks for exploration
├── references/         # Data dictionaries, manuals, explanatory materials
├── reports/            # Generated analysis (HTML, PDF, LaTeX, etc.)
└── tests/              # Unit tests
```

## Your First Steps

### 1. Explore the Codebase

Start by examining the main package structure:

```bash
# View the main package
ls foundation_ml/

# Check available commands
python -m foundation_ml.dataset --help
python -m foundation_ml.features --help
python -m foundation_ml.plots --help
```

### 2. Set Up Your Data

Place your raw data in the `data/raw/` directory:

```bash
# Example: Copy your dataset
cp your_dataset.csv data/raw/dataset.csv
```

### 3. Process Your Data

Run the data processing pipeline:

```bash
# Process raw data
make data
# Or run directly:
python -m foundation_ml.dataset
```

### 4. Start Exploring

Create a new notebook in the `notebooks/` directory:

```bash
# Launch Jupyter Lab
jupyter lab

# Create a new notebook with naming convention:
# <number>-<initials>-<description>.ipynb
# Example: 01-cp-initial-data-exploration.ipynb
```

### 5. Code Quality Checks

Maintain code quality with the built-in tools:

```bash
# Format code
make format

# Check code style
make lint

# Run tests
make test
```

## Development Workflow

1. **Explore in Notebooks**: Start data exploration and experimentation in Jupyter notebooks
2. **Extract to Modules**: Move stable code from notebooks to the `foundation_ml` package
3. **Add Tests**: Write tests in the `tests/` directory
4. **Document**: Update documentation as you add features
5. **Quality Checks**: Run `make lint` and `make test` before committing

## Common Commands

| Command | Description |
|---------|-------------|
| `make help` | Show all available commands |
| `make requirements` | Install/update dependencies |
| `make data` | Run data processing pipeline |
| `make format` | Format code with black and isort |
| `make lint` | Check code style and quality |
| `make test` | Run unit tests |
| `make clean` | Remove compiled Python files |

## Next Steps

- Read the [Project Structure](project-structure.md) guide for detailed directory explanations
- Check the [Data Pipeline](data-pipeline.md) documentation to understand the data flow
- Explore the [API Reference](api-reference.md) for module documentation
- Review the [Development Guide](development.md) for best practices

## Getting Help

- Check the `Makefile` for available commands
- Review module docstrings and help: `python -m foundation_ml.dataset --help`
- Consult the [Cookiecutter Data Science documentation](https://cookiecutter-data-science.drivendata.org/)
