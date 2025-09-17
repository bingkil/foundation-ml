# Data Pipeline

This guide explains how to work with data in the Foundation ML project, from raw data ingestion to model-ready datasets.

## Overview

The data pipeline follows a clear progression through different stages:

```
Raw Data → Interim Data → Processed Data → Models → Predictions
```

Each stage has its own directory and purpose, ensuring data lineage and reproducibility.

## Pipeline Stages

### 1. Raw Data (`data/raw/`)

**Purpose**: Store original, immutable data sources

**Characteristics**:
- Never modified after ingestion
- Maintains original format and structure
- Serves as the source of truth
- Should be backed up and version controlled (metadata only)

**Examples**:
```
data/raw/
├── customer_data_2024.csv
├── sales_transactions.json
├── external_market_data.xlsx
└── sensor_readings/
    ├── 2024-01/
    └── 2024-02/
```

**Best Practices**:
- Document data sources in `references/`
- Include acquisition date in filename
- Preserve original file formats
- Never edit these files directly

### 2. Interim Data (`data/interim/`)

**Purpose**: Store intermediate processing results

**Created by**: `foundation_ml.dataset` module

**Characteristics**:
- Partially cleaned data
- Merged datasets
- Initial transformations applied
- May have multiple versions during development

**Example Processing**:
```python
# Example interim processing
python -m foundation_ml.dataset \
    --input-path data/raw/dataset.csv \
    --output-path data/interim/cleaned_dataset.csv
```

**Typical Contents**:
- Merged multiple raw files
- Basic data type conversions
- Removed obvious duplicates
- Initial data validation

### 3. Processed Data (`data/processed/`)

**Purpose**: Final, model-ready datasets

**Created by**: `foundation_ml.features` module

**Characteristics**:
- Clean, complete datasets
- Engineered features
- Proper data types
- Train/validation/test splits
- Ready for immediate use in modeling

**Example Processing**:
```python
# Create features from interim data
python -m foundation_ml.features \
    --input-path data/interim/cleaned_dataset.csv \
    --output-path data/processed/features.csv
```

**Typical Structure**:
```
data/processed/
├── train_features.csv      # Training features
├── train_labels.csv        # Training targets
├── val_features.csv        # Validation features
├── val_labels.csv          # Validation targets
├── test_features.csv       # Test features
├── test_labels.csv         # Test targets (if available)
└── feature_metadata.json   # Feature descriptions and types
```

## Using the Pipeline Modules

### Dataset Processing (`foundation_ml.dataset`)

The dataset module handles raw data processing:

```python
from pathlib import Path
from foundation_ml.dataset import main

# Process data with custom paths
main(
    input_path=Path("data/raw/my_dataset.csv"),
    output_path=Path("data/interim/processed_dataset.csv")
)
```

**Command Line Usage**:
```bash
# Use default paths
python -m foundation_ml.dataset

# Custom paths
python -m foundation_ml.dataset \
    --input-path data/raw/custom_data.csv \
    --output-path data/interim/custom_interim.csv
```

**Customization**:
Edit `foundation_ml/dataset.py` to implement your specific data processing logic:

```python
@app.command()
def main(
    input_path: Path = RAW_DATA_DIR / "dataset.csv",
    output_path: Path = PROCESSED_DATA_DIR / "dataset.csv",
):
    # Your data processing code here
    logger.info("Processing dataset...")
    
    # Example: Load, clean, and save data
    import pandas as pd
    
    # Load raw data
    df = pd.read_csv(input_path)
    
    # Apply transformations
    df_clean = clean_data(df)
    
    # Save interim data
    df_clean.to_csv(output_path, index=False)
    
    logger.success("Processing dataset complete.")
```

### Feature Engineering (`foundation_ml.features`)

The features module creates model-ready features:

```python
from foundation_ml.features import main

# Generate features
main(
    input_path=Path("data/interim/cleaned_data.csv"),
    output_path=Path("data/processed/features.csv")
)
```

**Command Line Usage**:
```bash
# Default feature generation
python -m foundation_ml.features

# Custom paths
python -m foundation_ml.features \
    --input-path data/interim/my_interim.csv \
    --output-path data/processed/my_features.csv
```

## Data Configuration

### Path Management (`foundation_ml.config`)

All data paths are centrally managed in the config module:

```python
from foundation_ml.config import (
    RAW_DATA_DIR,
    INTERIM_DATA_DIR, 
    PROCESSED_DATA_DIR,
    EXTERNAL_DATA_DIR
)

# Use configured paths
raw_file = RAW_DATA_DIR / "dataset.csv"
processed_file = PROCESSED_DATA_DIR / "features.csv"
```

**Available Path Constants**:
- `RAW_DATA_DIR`: `data/raw/`
- `INTERIM_DATA_DIR`: `data/interim/`
- `PROCESSED_DATA_DIR`: `data/processed/`
- `EXTERNAL_DATA_DIR`: `data/external/`
- `MODELS_DIR`: `models/`
- `REPORTS_DIR`: `reports/`
- `FIGURES_DIR`: `reports/figures/`

### Environment Variables

Load environment-specific configurations:

```python
# In .env file
DATA_SOURCE_URL=https://api.example.com/data
API_KEY=your_secret_key

# In your code
import os
from dotenv import load_dotenv

load_dotenv()  # Already done in config.py

api_key = os.getenv("API_KEY")
```

## Pipeline Automation

### Using Make Commands

Automate the entire pipeline with Make:

```bash
# Run the complete data pipeline
make data

# This executes:
# python -m foundation_ml.dataset
```

### Custom Pipeline Scripts

Create custom pipeline orchestration:

```python
# scripts/run_pipeline.py
from foundation_ml.dataset import main as process_data
from foundation_ml.features import main as create_features
from foundation_ml.modeling.train import main as train_model

def run_full_pipeline():
    logger.info("Starting full pipeline...")
    
    # Step 1: Process raw data
    process_data()
    
    # Step 2: Create features
    create_features()
    
    # Step 3: Train model
    train_model()
    
    logger.success("Pipeline complete!")

if __name__ == "__main__":
    run_full_pipeline()
```

## Data Quality and Validation

### Built-in Logging

All modules use structured logging:

```python
from loguru import logger

logger.info("Starting data processing...")
logger.success("Data processing complete.")
logger.warning("Missing values detected in column X")
logger.error("Failed to load data from source")
```

### Data Validation

Implement validation in your processing functions:

```python
def validate_data(df):
    """Validate data quality."""
    
    # Check for required columns
    required_cols = ['id', 'target', 'feature1']
    missing_cols = set(required_cols) - set(df.columns)
    if missing_cols:
        raise ValueError(f"Missing columns: {missing_cols}")
    
    # Check for data quality issues
    if df.isnull().sum().sum() > 0:
        logger.warning(f"Found {df.isnull().sum().sum()} missing values")
    
    # Log data shape
    logger.info(f"Data shape: {df.shape}")
    
    return df
```

## Best Practices

### 🔄 Data Flow Principles

1. **Immutable Raw Data**: Never modify files in `data/raw/`
2. **Reproducible Processing**: Use version-controlled scripts
3. **Clear Lineage**: Document transformations and dependencies
4. **Incremental Development**: Build pipeline step by step

### 📊 Data Organization

1. **Consistent Naming**: Use clear, descriptive filenames
2. **Date Versioning**: Include dates for time-sensitive data
3. **Documentation**: Maintain data dictionaries in `references/`
4. **Metadata**: Store feature descriptions and data types

### 🔧 Development Workflow

1. **Start Small**: Begin with sample data for development
2. **Validate Early**: Check data quality at each stage
3. **Log Everything**: Use structured logging for debugging
4. **Test Pipeline**: Validate end-to-end data flow

### 🚨 Common Pitfalls

- **Don't**: Store large data files in git
- **Don't**: Hardcode file paths in scripts
- **Don't**: Skip data validation steps
- **Do**: Use configuration for paths and parameters
- **Do**: Document data sources and transformations
- **Do**: Test with small datasets first

## Troubleshooting

### Common Issues

**Path Errors**:
```python
# Use absolute paths from config
from foundation_ml.config import RAW_DATA_DIR
file_path = RAW_DATA_DIR / "dataset.csv"
```

**Missing Data**:
```python
# Check if file exists before processing
if not file_path.exists():
    logger.error(f"File not found: {file_path}")
    return
```

**Memory Issues**:
```python
# Process data in chunks for large files
chunk_size = 10000
for chunk in pd.read_csv(file_path, chunksize=chunk_size):
    process_chunk(chunk)
```

### Debugging Pipeline

1. **Check Logs**: Review loguru output for errors
2. **Validate Paths**: Ensure all paths exist and are accessible
3. **Test Modules**: Run individual modules with `--help`
4. **Inspect Data**: Use notebooks to examine intermediate results

This data pipeline structure ensures your project maintains clean data lineage, reproducible results, and scalable processing workflows.