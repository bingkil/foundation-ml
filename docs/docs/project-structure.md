# Project Structure

This document provides a detailed explanation of the Foundation ML project structure, which follows the [Cookiecutter Data Science](https://cookiecutter-data-science.drivendata.org/) template.

## Directory Layout

```
foundation-ml/
├── LICENSE                     # Open-source license
├── Makefile                    # Convenience commands (make data, make train, etc.)
├── README.md                   # Top-level project description
├── pyproject.toml              # Project configuration and dependencies
├── setup.cfg                   # Configuration for flake8 and other tools
│
├── data/                       # Data storage (never commit data to git)
│   ├── external/               # Data from third-party sources
│   ├── interim/                # Intermediate data that has been transformed
│   ├── processed/              # Final, canonical datasets for modeling
│   └── raw/                    # Original, immutable data dump
│
├── docs/                       # Documentation source files
│   ├── mkdocs.yml              # MkDocs configuration
│   └── docs/                   # Markdown documentation files
│       ├── index.md
│       ├── getting-started.md
│       └── ...
│
├── foundation_ml/              # Source code package
│   ├── __init__.py             # Makes foundation_ml a Python module
│   ├── config.py               # Configuration variables and paths
│   ├── dataset.py              # Data download and generation scripts
│   ├── features.py             # Feature creation for modeling
│   ├── plots.py                # Visualization code
│   └── modeling/               # Model training and prediction
│       ├── __init__.py
│       ├── predict.py          # Model inference code
│       └── train.py            # Model training code
│
├── models/                     # Trained models and artifacts
│   └── .gitkeep                # Keep directory in git
│
├── notebooks/                  # Jupyter notebooks
│   └── .gitkeep                # Naming convention: number-initials-description.ipynb
│
├── references/                 # Data dictionaries, manuals, explanatory materials
│   └── .gitkeep
│
├── reports/                    # Generated analysis outputs
│   └── figures/                # Graphics and figures for reporting
│       └── .gitkeep
│
└── tests/                      # Unit tests
    ├── __init__.py
    └── test_data.py
```

## Directory Purposes

### 🗃️ Data Directories

#### `data/raw/`
- **Purpose**: Store original, immutable data
- **Contents**: Downloaded datasets, manual data entry, external APIs
- **Rules**: 
  - Never edit files here
  - Treat as read-only
  - Document data sources in `references/`

#### `data/interim/`
- **Purpose**: Intermediate data during processing
- **Contents**: Partially cleaned data, merged datasets
- **Usage**: Output from initial data cleaning, input for feature engineering

#### `data/processed/`
- **Purpose**: Final datasets ready for modeling
- **Contents**: Clean, engineered features; train/test splits
- **Usage**: Direct input to model training and evaluation

#### `data/external/`
- **Purpose**: Third-party data sources
- **Contents**: Reference data, lookup tables, external APIs
- **Examples**: ZIP code mappings, industry classifications

### 🧪 Code Organization

#### `foundation_ml/`
The main Python package containing reusable code:

- **`config.py`**: Centralized configuration
  - File paths and directory constants
  - Environment variable loading
  - Logging configuration
  
- **`dataset.py`**: Data processing pipeline
  - Data downloading and ingestion
  - Initial data cleaning
  - Raw to interim data transformation
  
- **`features.py`**: Feature engineering
  - Feature creation and selection
  - Data preprocessing for ML
  - Feature transformations
  
- **`plots.py`**: Visualization utilities
  - Exploratory data analysis plots
  - Model evaluation visualizations
  - Report generation graphics
  
- **`modeling/`**: Machine learning components
  - `train.py`: Model training pipeline
  - `predict.py`: Model inference and scoring

#### `notebooks/`
Jupyter notebooks for exploration and analysis:

**Naming Convention**: `<number>-<initials>-<description>.ipynb`

Examples:
- `01-cp-initial-data-exploration.ipynb`
- `02-cp-feature-engineering.ipynb`
- `03-cp-model-baseline.ipynb`

**Best Practices**:
- Use notebooks for exploration and experimentation
- Move stable code to the `foundation_ml` package
- Keep notebooks focused on specific tasks
- Clear outputs before committing

#### `tests/`
Unit tests for the codebase:
- Test each module in `foundation_ml/`
- Use pytest framework
- Run with `make test`

### 📊 Output Directories

#### `models/`
Store trained models and related artifacts:
- Serialized models (`.pkl`, `.joblib`, `.h5`)
- Model metadata and configuration
- Performance metrics and evaluation results

#### `reports/`
Generated analysis and documentation:
- **`figures/`**: Charts, plots, and visualizations
- **Root**: HTML reports, PDFs, presentations
- **Usage**: Automated report generation from notebooks/scripts

#### `references/`
Documentation and reference materials:
- Data dictionaries
- Domain knowledge documentation
- External documentation and manuals
- Data source descriptions

## Configuration Files

### `pyproject.toml`
Main project configuration:
- Package metadata and dependencies
- Tool configurations (Black, isort)
- Build system configuration

### `Makefile`
Common project commands:
- `make requirements`: Install dependencies
- `make data`: Run data processing
- `make train`: Train models
- `make test`: Run tests
- `make lint`: Check code quality
- `make format`: Format code

### `setup.cfg`
Tool-specific configurations:
- Flake8 linting rules
- Coverage settings
- Other development tools

## Best Practices

### 🔄 Data Flow
```
raw → interim → processed → models → reports
```

1. **Raw data** flows through processing scripts
2. **Interim data** created during cleaning
3. **Processed data** ready for modeling
4. **Models** trained on processed data
5. **Reports** generated from models and analysis

### 📁 File Organization
- Keep related files together
- Use descriptive names
- Follow naming conventions consistently
- Document file purposes in README files

### 🔧 Code Organization
- Start in notebooks for exploration
- Extract reusable code to modules
- Write tests for important functions
- Keep configuration centralized

### 🚫 What NOT to Commit
- Large data files (use `.gitignore`)
- Model artifacts (unless small)
- Temporary/cache files
- Environment-specific configurations
- Notebook outputs (clear before commit)

This structure ensures your project is:
- **Reproducible**: Clear workflow and dependencies
- **Collaborative**: Standardized organization
- **Maintainable**: Separated concerns and good practices
- **Scalable**: Can grow with project complexity