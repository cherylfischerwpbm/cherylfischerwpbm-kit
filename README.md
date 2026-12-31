# cherylfischerwpbm-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m cherylfischerwpbm_kit.cli --help
```

```python
from cherylfischerwpbm_kit.core import CherylfischerwpbmTool

tool = CherylfischerwpbmTool()
print(tool)
```

## Layout

```
cherylfischerwpbm_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 cherylfischerwpbm
