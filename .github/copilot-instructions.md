# Copilot Instructions for Foundation ML

## Project Overview
This is a **Cookiecutter Data Science** template project with a standardized ML pipeline structure. The codebase follows strict conventions for reproducible data science workflows.

## Architecture & Data Flow
```
data/raw → data/interim → data/processed → models → reports
```

**Key Pattern**: Each stage is handled by a dedicated module in `foundation_ml/` with consistent CLI interfaces:
- `dataset.py`: Raw → Interim data processing  
- `features.py`: Interim → Processed feature engineering
- `modeling/train.py`: Processed → Trained models
- `modeling/predict.py`: Models → Predictions
- `plots.py`: Any stage → Visualizations in `reports/figures/`

## Critical Code Patterns

### Module Structure (MUST Follow)
Every `foundation_ml` module uses this exact pattern:
```python
from pathlib import Path
from loguru import logger
from tqdm import tqdm
import typer
from foundation_ml.config import RELEVANT_DIR_CONSTANTS

app = typer.Typer()

@app.command()
def main(
    # ---- REPLACE DEFAULT PATHS AS APPROPRIATE ----
    input_path: Path = SOURCE_DIR / "input.csv",
    output_path: Path = TARGET_DIR / "output.csv",
    # -----------------------------------------
):
    # ---- REPLACE THIS WITH YOUR OWN CODE ----
    logger.info("Starting [module purpose]...")
    for i in tqdm(range(10), total=10):
        if i == 5:
            logger.info("Something happened for iteration 5.")
    logger.success("[Module purpose] complete.")
    # -----------------------------------------

if __name__ == "__main__":
    app()
```

### Path Management (Critical)
- **NEVER hardcode paths** - always use `foundation_ml.config` constants
- All paths are `pathlib.Path` objects from project root
- Available constants: `RAW_DATA_DIR`, `INTERIM_DATA_DIR`, `PROCESSED_DATA_DIR`, `MODELS_DIR`, `FIGURES_DIR`, etc.

### Logging Convention
Use loguru with these specific patterns:
- `logger.info()` for progress updates
- `logger.success()` for completion messages  
- `logger.warning()` for data quality issues
- Loguru is pre-configured with tqdm compatibility in `config.py`

## Development Workflow

### Essential Commands (uv-based)
```bash
# Setup (Windows PowerShell)
make create_environment
.\.venv\Scripts\activate
uv sync  # or make requirements

# Core workflow
make data        # Runs foundation_ml.dataset
make format      # black + isort (line-length=99)
make lint        # flake8 + isort check + black check  
make test        # pytest
```

### Code Quality Rules
- **Line length**: 99 characters (configured in pyproject.toml)
- **Import sorting**: isort with black profile, foundation_ml as first-party
- **Excluded from linting**: notebooks/, data/, models/, references/ (see setup.cfg)
- **Testing**: Failed test exists in `test_data.py` - replace with real tests

### Notebook Conventions
- Naming: `<number>-<initials>-<description>.ipynb` (e.g., `01-cp-data-exploration.ipynb`)
- Location: `notebooks/` directory
- **Always clear outputs before committing**
- Use for exploration, extract stable code to `foundation_ml/` modules

## Integration Points

### CLI Interface
All modules are executable: `python -m foundation_ml.dataset --help`
- Typer provides automatic CLI generation
- Parameters with Path defaults become CLI options
- Example: `python -m foundation_ml.dataset --input-path data/raw/custom.csv`

### Make Integration  
Key targets defined in Makefile:
- `make data` calls `python foundation_ml/dataset.py` (note: not using -m)
- Environment setup uses `uv venv --python 3.10`
- Self-documenting via Python script parsing comments

### Documentation System
- MkDocs with Material theme in `docs/`
- Serve locally: `cd docs && mkdocs serve` 
- Pre-configured with code highlighting, navigation tabs, dark/light toggle

## Common Gotchas

1. **Module imports**: Use `from foundation_ml.config import CONST` not relative imports
2. **Data directory**: `data/` is gitignored - only commit metadata/references
3. **Path handling**: Always use `Path` objects, not strings
4. **CLI testing**: Use `typer.testing.CliRunner` for testing command interfaces
5. **Dependencies**: Project uses uv, not pip - run `uv sync` after pyproject.toml changes

## Extension Patterns

When adding new modules:
1. Copy the module template pattern exactly
2. Add appropriate path constants to `config.py` if needed  
3. Import relevant directories from config
4. Add Make target if it's a common workflow step
5. Follow the placeholder comments structure for easy customization

The template is designed for immediate productivity - replace placeholder logic while preserving the interface patterns.