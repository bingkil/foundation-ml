# Foundation ML Documentation

<a target="_blank" href="https://cookiecutter-data-science.drivendata.org/">
    <img src="https://img.shields.io/badge/CCDS-Project%20template-328F97?logo=cookiecutter" />
</a>

**Foundation Machine Learning** is a structured data science project created using the [Cookiecutter Data Science](https://cookiecutter-data-science.drivendata.org/) template. This project provides a standardized, reproducible framework for machine learning projects with best practices for data science workflows.

## Overview

This repository implements the **Cookiecutter Data Science** project structure, which is designed to help data scientists organize their work in a logical, reproducible, and shareable manner. The template provides:

- **Standardized directory structure** for data science projects
- **Best practices** for code organization and workflow
- **Built-in tooling** for linting, formatting, and testing
- **Configuration management** for paths and environment variables
- **Modular design** that separates concerns across different stages of the ML pipeline

## Key Features

- 🗂️ **Organized Structure**: Clear separation of data, models, notebooks, and source code
- 🔧 **Development Tools**: Pre-configured Black, Flake8, and isort for code quality
- 📊 **Data Pipeline**: Structured workflow from raw data to model predictions
- 📝 **Documentation**: MkDocs-based documentation system
- 🧪 **Testing**: PyTest framework setup for reliable code
- 🐍 **Modern Python**: Built for Python 3.10 with uv for dependency management

## Quick Start

1. **Set up the environment**:
   ```bash
   make create_environment
   # Activate the virtual environment
   .\.venv\Scripts\activate  # Windows
   make requirements
   ```

2. **Explore the structure**:
   ```bash
   # Process data
   make data
   
   # Run tests
   make test
   
   # Format code
   make format
   
   # Check code quality
   make lint
   ```

3. **Start developing**: Begin with notebooks for exploration, then move code to the `foundation_ml` package as it matures.

## Navigation

- **[Getting Started](getting-started.md)**: Setup instructions and first steps
- **[Project Structure](project-structure.md)**: Detailed explanation of directories and files
- **[Data Pipeline](data-pipeline.md)**: How to work with data from raw to processed
- **[API Reference](api-reference.md)**: Documentation of the foundation_ml package modules
- **[Development Guide](development.md)**: Best practices for contributing to the project

