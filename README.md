# deannahenryuwc-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m deannahenryuwc_kit.cli --help
```

```python
from deannahenryuwc_kit.core import DeannahenryuwcTool

tool = DeannahenryuwcTool()
print(tool)
```

## Layout

```
deannahenryuwc_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 deannahenryuwc
