# rochelle-guthriezvg-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m rochelle_guthriezvg_kit.cli --help
```

```python
from rochelle_guthriezvg_kit.core import RochelleGuthriezvgTool

tool = RochelleGuthriezvgTool()
print(tool)
```

## Layout

```
rochelle_guthriezvg_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 rochelle-guthriezvg
