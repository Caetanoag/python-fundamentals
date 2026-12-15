# Template Project

A minimal Python project template demonstrating basic arithmetic operations, package organization, dependency management, unit testing, and linting.

## Project Structure

```text
├── data/                 # Input files
│   └── .gitkeep
├── outputs/              # Generated files
├── pyproject.toml        # Project configuration and dependencies
├── README.md             # Project documentation
├── src/                  # Source code
│   └── template/
│       ├── __init__.py
│       ├── __main__.py
│       └── core.py
└── tests/                # Unit tests
    └── test_core.py
```

## Commands

### Create a Virtual Environment

```bash
python3 -m venv .venv
```

### Activate the Virtual Environment

```bash
source .venv/bin/activate
```

### Install Dependencies

```bash
pip install -e ".[dev]"
```

### Run the Application

```bash
python -m template
```

### Run Tests

```bash
pytest
```

### Check Test Coverage

```bash
pytest --cov=template
```

### Run Linting

```bash
ruff check .
```

### Apply Automatic Fixes

```bash
ruff check . --fix
```

### Format Source Files

```bash
ruff format .
```

### Check Formatting

```bash
ruff format --check .
```

### Deactivate the Virtual Environment

```bash
deactivate
```
