# API Reference

This document provides detailed information about the `foundation_ml` package modules and their functions.

## Package Overview

The `foundation_ml` package contains modules for each stage of the machine learning pipeline:

- **`config`**: Configuration management and path constants
- **`dataset`**: Data processing and ingestion
- **`features`**: Feature engineering and preprocessing
- **`plots`**: Data visualization utilities
- **`modeling.train`**: Model training pipeline
- **`modeling.predict`**: Model inference and prediction

## Module Documentation

### `foundation_ml.config`

Central configuration module that manages paths, environment variables, and logging.

#### Constants

**Path Constants**
```python
PROJ_ROOT: Path          # Project root directory
DATA_DIR: Path           # Main data directory
RAW_DATA_DIR: Path       # data/raw/
INTERIM_DATA_DIR: Path   # data/interim/
PROCESSED_DATA_DIR: Path # data/processed/
EXTERNAL_DATA_DIR: Path  # data/external/
MODELS_DIR: Path         # models/
REPORTS_DIR: Path        # reports/
FIGURES_DIR: Path        # reports/figures/
```

#### Usage Examples

```python
from foundation_ml.config import RAW_DATA_DIR, PROCESSED_DATA_DIR

# Access data directories
raw_file = RAW_DATA_DIR / "my_dataset.csv"
processed_file = PROCESSED_DATA_DIR / "features.csv"

# All paths are Path objects from pathlib
print(f"Project root: {PROJ_ROOT}")
print(f"Data directory: {DATA_DIR}")
```

#### Features

- **Environment Loading**: Automatically loads `.env` file if present
- **Logging Integration**: Configures loguru with tqdm compatibility
- **Path Management**: Provides consistent path access across modules

---

### `foundation_ml.dataset`

Data processing module for transforming raw data into interim datasets.

#### Functions

**`main(input_path, output_path)`**

Main data processing function that can be called programmatically or via CLI.

**Parameters:**
- `input_path` (Path): Path to input data file (default: `RAW_DATA_DIR / "dataset.csv"`)
- `output_path` (Path): Path for output file (default: `PROCESSED_DATA_DIR / "dataset.csv"`)

#### Command Line Interface

```bash
# Use default paths
python -m foundation_ml.dataset

# Specify custom paths
python -m foundation_ml.dataset \
    --input-path data/raw/my_data.csv \
    --output-path data/interim/processed.csv

# Get help
python -m foundation_ml.dataset --help
```

#### Customization

Replace the placeholder code in the `main()` function with your data processing logic:

```python
@app.command()
def main(
    input_path: Path = RAW_DATA_DIR / "dataset.csv",
    output_path: Path = PROCESSED_DATA_DIR / "dataset.csv",
):
    logger.info("Processing dataset...")
    
    # Your custom processing logic here
    # Example:
    import pandas as pd
    
    # Load data
    df = pd.read_csv(input_path)
    
    # Process data
    df_processed = your_processing_function(df)
    
    # Save results
    df_processed.to_csv(output_path, index=False)
    
    logger.success("Processing dataset complete.")
```

---

### `foundation_ml.features`

Feature engineering module for creating model-ready features from processed data.

#### Functions

**`main(input_path, output_path)`**

Main feature engineering function for creating ML-ready features.

**Parameters:**
- `input_path` (Path): Path to processed data (default: `PROCESSED_DATA_DIR / "dataset.csv"`)
- `output_path` (Path): Path for feature output (default: `PROCESSED_DATA_DIR / "features.csv"`)

#### Command Line Interface

```bash
# Use default paths
python -m foundation_ml.features

# Custom paths
python -m foundation_ml.features \
    --input-path data/interim/clean_data.csv \
    --output-path data/processed/ml_features.csv

# Get help
python -m foundation_ml.features --help
```

#### Example Implementation

```python
@app.command()
def main(
    input_path: Path = PROCESSED_DATA_DIR / "dataset.csv",
    output_path: Path = PROCESSED_DATA_DIR / "features.csv",
):
    logger.info("Generating features from dataset...")
    
    import pandas as pd
    from sklearn.preprocessing import StandardScaler
    
    # Load processed data
    df = pd.read_csv(input_path)
    
    # Feature engineering
    features = create_features(df)
    
    # Save features
    features.to_csv(output_path, index=False)
    
    logger.success("Features generation complete.")

def create_features(df):
    """Create ML features from processed data."""
    # Your feature engineering logic
    return df
```

---

### `foundation_ml.plots`

Visualization module for creating plots and figures for analysis and reporting.

#### Functions

**`main(input_path, output_path)`**

Main plotting function for generating visualizations.

**Parameters:**
- `input_path` (Path): Path to data for plotting (default: `PROCESSED_DATA_DIR / "dataset.csv"`)
- `output_path` (Path): Path for plot output (default: `FIGURES_DIR / "plot.png"`)

#### Command Line Interface

```bash
# Generate default plot
python -m foundation_ml.plots

# Custom paths
python -m foundation_ml.plots \
    --input-path data/processed/features.csv \
    --output-path reports/figures/feature_analysis.png

# Get help
python -m foundation_ml.plots --help
```

#### Example Implementation

```python
@app.command()
def main(
    input_path: Path = PROCESSED_DATA_DIR / "dataset.csv",
    output_path: Path = FIGURES_DIR / "plot.png",
):
    logger.info("Generating plot from data...")
    
    import pandas as pd
    import matplotlib.pyplot as plt
    
    # Load data
    df = pd.read_csv(input_path)
    
    # Create visualization
    fig, ax = plt.subplots(figsize=(10, 6))
    create_plot(df, ax)
    
    # Save plot
    plt.savefig(output_path, dpi=300, bbox_inches='tight')
    plt.close()
    
    logger.success("Plot generation complete.")

def create_plot(df, ax):
    """Create custom visualization."""
    # Your plotting logic
    ax.plot(df['x'], df['y'])
    ax.set_title("My Analysis")
```

---

### `foundation_ml.modeling.train`

Model training module for building and training machine learning models.

#### Functions

**`main(features_path, labels_path, model_path)`**

Main training function for ML model development.

**Parameters:**
- `features_path` (Path): Path to training features (default: `PROCESSED_DATA_DIR / "features.csv"`)
- `labels_path` (Path): Path to training labels (default: `PROCESSED_DATA_DIR / "labels.csv"`)
- `model_path` (Path): Path to save trained model (default: `MODELS_DIR / "model.pkl"`)

#### Command Line Interface

```bash
# Train with default paths
python -m foundation_ml.modeling.train

# Custom paths
python -m foundation_ml.modeling.train \
    --features-path data/processed/train_features.csv \
    --labels-path data/processed/train_labels.csv \
    --model-path models/my_model.pkl

# Get help
python -m foundation_ml.modeling.train --help
```

#### Example Implementation

```python
@app.command()
def main(
    features_path: Path = PROCESSED_DATA_DIR / "features.csv",
    labels_path: Path = PROCESSED_DATA_DIR / "labels.csv",
    model_path: Path = MODELS_DIR / "model.pkl",
):
    logger.info("Training some model...")
    
    import pandas as pd
    import joblib
    from sklearn.ensemble import RandomForestClassifier
    
    # Load data
    X = pd.read_csv(features_path)
    y = pd.read_csv(labels_path)
    
    # Train model
    model = RandomForestClassifier(n_estimators=100, random_state=42)
    model.fit(X, y.values.ravel())
    
    # Save model
    joblib.dump(model, model_path)
    
    logger.success("Model training complete.")
```

---

### `foundation_ml.modeling.predict`

Model inference module for making predictions with trained models.

#### Functions

**`main(features_path, model_path, predictions_path)`**

Main prediction function for model inference.

**Parameters:**
- `features_path` (Path): Path to test features (default: `PROCESSED_DATA_DIR / "test_features.csv"`)
- `model_path` (Path): Path to trained model (default: `MODELS_DIR / "model.pkl"`)
- `predictions_path` (Path): Path to save predictions (default: `PROCESSED_DATA_DIR / "test_predictions.csv"`)

#### Command Line Interface

```bash
# Predict with default paths
python -m foundation_ml.modeling.predict

# Custom paths
python -m foundation_ml.modeling.predict \
    --features-path data/processed/test_features.csv \
    --model-path models/trained_model.pkl \
    --predictions-path data/processed/predictions.csv

# Get help
python -m foundation_ml.modeling.predict --help
```

#### Example Implementation

```python
@app.command()
def main(
    features_path: Path = PROCESSED_DATA_DIR / "test_features.csv",
    model_path: Path = MODELS_DIR / "model.pkl",
    predictions_path: Path = PROCESSED_DATA_DIR / "test_predictions.csv",
):
    logger.info("Performing inference for model...")
    
    import pandas as pd
    import joblib
    
    # Load model and features
    model = joblib.load(model_path)
    X_test = pd.read_csv(features_path)
    
    # Make predictions
    predictions = model.predict(X_test)
    
    # Save predictions
    pred_df = pd.DataFrame({'predictions': predictions})
    pred_df.to_csv(predictions_path, index=False)
    
    logger.success("Inference complete.")
```

## Usage Patterns

### 1. Programmatic Usage

Use modules directly in your code:

```python
from foundation_ml.dataset import main as process_data
from foundation_ml.features import main as create_features
from foundation_ml.modeling.train import main as train_model

# Run pipeline programmatically
process_data()
create_features()
train_model()
```

### 2. Command Line Usage

Run modules from the command line:

```bash
# Complete pipeline
python -m foundation_ml.dataset
python -m foundation_ml.features
python -m foundation_ml.modeling.train
python -m foundation_ml.modeling.predict
```

### 3. Make Integration

Use with Make commands:

```bash
# Run data processing (calls dataset module)
make data

# Custom Make rules can call specific modules
make features  # If you add this rule to Makefile
```

## Error Handling

All modules use structured logging with loguru:

```python
from loguru import logger

# Info messages
logger.info("Starting processing...")

# Success messages
logger.success("Processing complete!")

# Warnings
logger.warning("Missing values detected")

# Errors
logger.error("Failed to load data")
```

## Extension Points

### Adding New Modules

1. Create new module file in `foundation_ml/`
2. Follow the pattern with typer CLI and loguru logging
3. Add imports to `__init__.py` if needed
4. Update documentation

### Customizing Existing Modules

1. Replace placeholder code in module `main()` functions
2. Add helper functions as needed
3. Maintain CLI interface compatibility
4. Update tests and documentation

### Integration with Other Tools

The CLI interface makes it easy to integrate with:
- **Airflow**: Use CLI commands in DAGs
- **MLflow**: Log parameters and metrics
- **Docker**: Include in containerized workflows
- **CI/CD**: Run as automated pipeline steps

This modular design allows you to customize each component while maintaining a consistent interface and workflow.