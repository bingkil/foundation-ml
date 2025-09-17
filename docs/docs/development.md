# Development Guide

This guide covers best practices for developing and contributing to the Foundation ML project.

## Development Setup

### Initial Setup

1. **Clone and set up the environment**:
   ```bash
   git clone <repository-url>
   cd foundation-ml
   make create_environment
   .\.venv\Scripts\activate
   make requirements
   ```

2. **Verify setup**:
   ```bash
   make test
   make lint
   python -m foundation_ml.dataset --help
   ```

## Code Quality Standards

### Formatting and Linting

The project uses several tools to maintain code quality:

#### Black (Code Formatting)
```bash
# Format all code
make format

# Check formatting without changes
black --check foundation_ml
```

**Configuration** (in `pyproject.toml`):
```toml
[tool.black]
line-length = 99
include = '\.pyi?$'
```

#### isort (Import Sorting)
```bash
# Sort imports
isort foundation_ml

# Check import sorting
isort --check --diff foundation_ml
```

**Configuration** (in `pyproject.toml`):
```toml
[tool.isort]
profile = "black"
known_first_party = ["foundation_ml"]
force_sort_within_sections = true
```

#### Flake8 (Linting)
```bash
# Check code style
flake8 foundation_ml

# Run all quality checks
make lint
```

**Configuration** (in `setup.cfg`):
```ini
[flake8]
max-line-length = 99
exclude = .git,__pycache__,.venv
```

### Pre-commit Workflow

Before committing code:

```bash
# 1. Format code
make format

# 2. Check quality
make lint

# 3. Run tests
make test

# 4. Clean compiled files
make clean
```

## Project Architecture

### Module Design Principles

1. **Single Responsibility**: Each module has one clear purpose
2. **CLI Interface**: All modules provide command-line interfaces using Typer
3. **Configuration**: Use centralized config for paths and settings
4. **Logging**: Structured logging with loguru
5. **Type Hints**: Use pathlib.Path and type annotations

### Module Template

When creating new modules, follow this pattern:

```python
from pathlib import Path

from loguru import logger
from tqdm import tqdm
import typer

from foundation_ml.config import PROCESSED_DATA_DIR  # Import relevant paths

app = typer.Typer()


@app.command()
def main(
    # Define parameters with defaults from config
    input_path: Path = PROCESSED_DATA_DIR / "input.csv",
    output_path: Path = PROCESSED_DATA_DIR / "output.csv",
    # Add more parameters as needed
):
    """
    Brief description of what this module does.
    
    Args:
        input_path: Path to input data
        output_path: Path to save output
    """
    logger.info("Starting module processing...")
    
    # Your implementation here
    for i in tqdm(range(10), total=10):
        # Placeholder processing
        if i == 5:
            logger.info("Intermediate step completed.")
    
    logger.success("Module processing complete.")


if __name__ == "__main__":
    app()
```

### Adding Helper Functions

Keep module functions focused and extract helpers:

```python
def validate_input_data(df: pd.DataFrame) -> pd.DataFrame:
    """Validate input data quality."""
    if df.empty:
        raise ValueError("Input data is empty")
    
    logger.info(f"Loaded data with shape: {df.shape}")
    return df


def save_with_metadata(df: pd.DataFrame, output_path: Path) -> None:
    """Save data with metadata."""
    # Save main data
    df.to_csv(output_path, index=False)
    
    # Save metadata
    metadata = {
        "shape": df.shape,
        "columns": list(df.columns),
        "dtypes": df.dtypes.astype(str).to_dict()
    }
    
    import json
    metadata_path = output_path.with_suffix('.json')
    with open(metadata_path, 'w') as f:
        json.dump(metadata, f, indent=2)
    
    logger.info(f"Saved data and metadata to {output_path.parent}")
```

## Testing Strategy

### Test Structure

```
tests/
├── __init__.py
├── test_config.py          # Test configuration
├── test_dataset.py         # Test data processing
├── test_features.py        # Test feature engineering
├── test_plots.py           # Test visualization
├── test_modeling/
│   ├── __init__.py
│   ├── test_train.py       # Test training
│   └── test_predict.py     # Test prediction
└── fixtures/               # Test data fixtures
    ├── sample_raw.csv
    └── sample_processed.csv
```

### Writing Tests

Use pytest with fixtures for test data:

```python
# tests/test_dataset.py
import pytest
import pandas as pd
from pathlib import Path
import tempfile

from foundation_ml.dataset import main


@pytest.fixture
def sample_data():
    """Create sample test data."""
    return pd.DataFrame({
        'id': [1, 2, 3],
        'feature1': [1.0, 2.0, 3.0],
        'target': [0, 1, 0]
    })


@pytest.fixture
def temp_paths():
    """Create temporary file paths for testing."""
    with tempfile.TemporaryDirectory() as tmpdir:
        input_path = Path(tmpdir) / "input.csv"
        output_path = Path(tmpdir) / "output.csv"
        yield input_path, output_path


def test_dataset_processing(sample_data, temp_paths):
    """Test dataset processing function."""
    input_path, output_path = temp_paths
    
    # Save test input
    sample_data.to_csv(input_path, index=False)
    
    # Run processing
    main(input_path=input_path, output_path=output_path)
    
    # Verify output
    assert output_path.exists()
    result = pd.read_csv(output_path)
    assert not result.empty
    assert len(result) == len(sample_data)


def test_dataset_cli(sample_data, temp_paths):
    """Test CLI interface."""
    input_path, output_path = temp_paths
    sample_data.to_csv(input_path, index=False)
    
    from typer.testing import CliRunner
    from foundation_ml.dataset import app
    
    runner = CliRunner()
    result = runner.invoke(app, [
        "--input-path", str(input_path),
        "--output-path", str(output_path)
    ])
    
    assert result.exit_code == 0
    assert output_path.exists()
```

### Running Tests

```bash
# Run all tests
make test

# Run specific test file
pytest tests/test_dataset.py

# Run with coverage
pytest --cov=foundation_ml tests/

# Run with verbose output
pytest -v tests/
```

## Documentation Standards

### Docstring Format

Use Google-style docstrings:

```python
def process_data(df: pd.DataFrame, threshold: float = 0.5) -> pd.DataFrame:
    """
    Process dataframe with specified threshold.
    
    Args:
        df: Input dataframe to process
        threshold: Threshold value for processing (default: 0.5)
        
    Returns:
        Processed dataframe with applied transformations
        
    Raises:
        ValueError: If dataframe is empty or threshold is invalid
        
    Example:
        >>> df = pd.DataFrame({'col1': [1, 2, 3]})
        >>> result = process_data(df, threshold=0.3)
        >>> len(result) == 3
        True
    """
    if df.empty:
        raise ValueError("Input dataframe cannot be empty")
    
    # Processing logic here
    return df
```

### Type Hints

Use comprehensive type hints:

```python
from typing import Dict, List, Optional, Union, Tuple
from pathlib import Path
import pandas as pd

def load_and_process(
    file_path: Path,
    columns: List[str],
    config: Dict[str, Union[str, int, float]]
) -> Tuple[pd.DataFrame, Dict[str, any]]:
    """Load and process data with configuration."""
    # Implementation
    pass
```

## Workflow Best Practices

### Branch Management

1. **Feature Development**:
   ```bash
   git checkout -b feature/data-validation
   # Develop feature
   git add .
   git commit -m "Add data validation to dataset module"
   git push origin feature/data-validation
   # Create pull request
   ```

2. **Bug Fixes**:
   ```bash
   git checkout -b fix/missing-values-handling
   # Fix bug
   git commit -m "Fix missing values handling in features module"
   ```

### Commit Messages

Follow conventional commit format:

```
type(scope): description

feat(dataset): add data validation pipeline
fix(features): handle missing values correctly
docs(api): update module documentation
test(modeling): add unit tests for training
refactor(config): improve path management
```

### Development Workflow

1. **Start with Notebooks**: Explore and prototype in Jupyter notebooks
2. **Extract to Modules**: Move stable code to appropriate modules
3. **Add Tests**: Write tests for new functionality
4. **Update Docs**: Update documentation for changes
5. **Quality Check**: Run `make lint` and `make test`

### Notebook Best Practices

1. **Naming Convention**: `<number>-<initials>-<description>.ipynb`
   - `01-cp-data-exploration.ipynb`
   - `02-cp-feature-analysis.ipynb`
   - `03-cp-model-baseline.ipynb`

2. **Structure**:
   ```python
   # Cell 1: Imports and setup
   import pandas as pd
   import numpy as np
   from foundation_ml.config import PROCESSED_DATA_DIR
   
   # Cell 2: Load data
   df = pd.read_csv(PROCESSED_DATA_DIR / "dataset.csv")
   
   # Cell 3: Exploration
   df.info()
   df.describe()
   
   # Cell 4: Analysis
   # Your analysis code
   
   # Cell 5: Extract to module
   # Move finalized code to foundation_ml modules
   ```

3. **Before Committing**:
   - Clear all outputs: Cell → All Output → Clear
   - Remove sensitive data or tokens
   - Add markdown cells with explanations

## Advanced Development

### Custom CLI Commands

Add custom commands to existing modules:

```python
# In foundation_ml/dataset.py
@app.command()
def validate():
    """Validate data quality."""
    logger.info("Running data validation...")
    # Validation logic

@app.command() 
def summary():
    """Generate data summary."""
    logger.info("Generating data summary...")
    # Summary logic
```

Usage:
```bash
python -m foundation_ml.dataset validate
python -m foundation_ml.dataset summary
```

### Environment Configuration

Use environment variables for configuration:

```python
# .env file
DATA_SOURCE=s3://my-bucket/data/
MODEL_VERSION=v1.2.0
DEBUG=true

# In code
import os
from foundation_ml.config import load_dotenv

load_dotenv()

DATA_SOURCE = os.getenv("DATA_SOURCE", "data/raw/")
DEBUG = os.getenv("DEBUG", "false").lower() == "true"
```

### Integration Patterns

**With MLflow**:
```python
import mlflow

with mlflow.start_run():
    # Training code
    model = train_model(X_train, y_train)
    
    # Log metrics
    mlflow.log_metrics({"accuracy": accuracy})
    mlflow.log_artifact("models/model.pkl")
```

**With Docker**:
```dockerfile
# Dockerfile
FROM python:3.10-slim

WORKDIR /app
COPY pyproject.toml .
RUN pip install uv && uv sync

COPY . .
CMD ["python", "-m", "foundation_ml.dataset"]
```

## Troubleshooting

### Common Issues

**Import Errors**:
```python
# Ensure package is properly installed
pip install -e .

# Check Python path
import sys
print(sys.path)
```

**Path Issues**:
```python
# Use absolute paths from config
from foundation_ml.config import RAW_DATA_DIR
file_path = RAW_DATA_DIR / "data.csv"
```

**Logging Issues**:
```python
# Configure logging if needed
from loguru import logger
logger.remove()
logger.add(sys.stdout, level="INFO")
```

### Debugging Tips

1. **Use iPython**: `ipython` for interactive debugging
2. **Notebook Testing**: Test functions in notebooks before moving to modules
3. **Verbose Logging**: Use logger.debug() for detailed information
4. **Small Data**: Test with small datasets first

This development guide ensures consistent, high-quality code that follows best practices and integrates well with the overall project structure.