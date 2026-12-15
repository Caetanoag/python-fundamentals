# Template project

Sum two numbers.

## Commands

### Start virtual enviroment

```bash
python3 -m venv .venv
```

### Load enviroment

```bash
source .venv/bin/activate
```

### Install Dependencies

```bash
pip install -e ".[dev]"
```

### Run application

```bash
python -m template
```

### Run Tests

```bash
pytest
```

### Static Analysis

```bash
ruff check .
```

### Automatic fixes

```bash
ruff check . --fix
```

### Format files

```bash
ruff format .
```
