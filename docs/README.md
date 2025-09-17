# Foundation ML Documentation

This directory contains the documentation for the Foundation ML project, built with [MkDocs](https://www.mkdocs.org/) and the Material theme.

## Documentation Structure

- **`index.md`**: Main project overview and introduction
- **`getting-started.md`**: Setup instructions and first steps
- **`project-structure.md`**: Detailed explanation of the Cookiecutter Data Science structure
- **`data-pipeline.md`**: Guide to the data processing workflow
- **`api-reference.md`**: Documentation of the foundation_ml package modules
- **`development.md`**: Development best practices and contribution guidelines

## Building Documentation

### Prerequisites

The documentation dependencies are included in the main project requirements:
- `mkdocs`: Static site generator
- `mkdocs-material`: Material Design theme

### Local Development

1. **Install dependencies**:
   ```bash
   make requirements  # Installs mkdocs and mkdocs-material
   ```

2. **Serve documentation locally**:
   ```bash
   cd docs
   mkdocs serve
   ```
   
   The documentation will be available at `http://localhost:8000`

3. **Auto-reload**: The development server automatically reloads when you edit documentation files.

### Building Static Site

Generate the static documentation site:

```bash
cd docs
mkdocs build
```

This creates a `site/` directory with the static HTML files.

## Documentation Guidelines

### Writing Style

- **Clear and Concise**: Use simple, direct language
- **Code Examples**: Include practical examples for all concepts
- **Structure**: Use consistent heading hierarchy (H1 → H2 → H3)
- **Cross-References**: Link between related documentation sections

### Markdown Features

The documentation supports advanced Markdown features:

#### Code Blocks

```python
from foundation_ml.config import RAW_DATA_DIR

# Load data
data_path = RAW_DATA_DIR / "dataset.csv"
```

#### Admonitions

!!! note "Important Note"
    This is an important note about the feature.

!!! warning "Warning"
    Be careful when modifying raw data files.

!!! tip "Pro Tip"
    Use the Make commands for common tasks.

#### Tables

| Command | Description |
|---------|-------------|
| `make data` | Process data pipeline |
| `make test` | Run unit tests |
| `make lint` | Check code quality |

### File Organization

- Keep each page focused on a single topic
- Use descriptive filenames
- Maintain consistent navigation structure
- Include cross-references between related pages

### Content Updates

When updating the codebase:

1. **Update relevant documentation** alongside code changes
2. **Add examples** for new features or modules
3. **Update API reference** when function signatures change
4. **Test documentation** by building locally

## Customization

### Theme Configuration

The Material theme is configured in `mkdocs.yml`:

- **Color scheme**: Blue primary with dark/light mode toggle
- **Navigation**: Tabs and sections for easy browsing
- **Features**: Search, code copying, navigation aids

### Adding Pages

1. Create new `.md` file in `docs/`
2. Add to navigation in `mkdocs.yml`:
   ```yaml
   nav:
     - Home: index.md
     - New Page: new-page.md
   ```

### Extensions

Current extensions provide:
- Syntax highlighting for code blocks
- Tabbed content sections
- Detailed admonitions
- Table of contents generation

## Deployment

### GitHub Pages

To deploy to GitHub Pages:

1. Build documentation:
   ```bash
   mkdocs build
   ```

2. Deploy to gh-pages branch:
   ```bash
   mkdocs gh-deploy
   ```

### Custom Hosting

The built site in `site/` directory can be hosted on any static web server.

## Contributing to Documentation

### Quick Edits

For small changes:
1. Edit the relevant `.md` file
2. Test locally with `mkdocs serve`
3. Commit changes

### Major Changes

For substantial updates:
1. Create feature branch
2. Update documentation
3. Test thoroughly
4. Update navigation if needed
5. Submit pull request

### Review Checklist

- [ ] Content is accurate and up-to-date
- [ ] Examples work correctly
- [ ] Links are functional
- [ ] Navigation is logical
- [ ] Spelling and grammar are correct
- [ ] Code blocks are properly formatted

This documentation system ensures that the Foundation ML project is well-documented, accessible, and maintainable for all users and contributors.
