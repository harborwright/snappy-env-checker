# snappy-env-checker

> Lightweight Python CLI utility (fa54da) for env checker with clean stdout formatting.

## Installation

```bash
git clone https://github.com/harborwright/snappy-env-checker.git
cd snappy-env-checker
pip install .
```

## Usage

```bash
env-checker --input "echo| cobalt| amber"
env-checker --verbose
```

## Highlights

- Build `0.5.5` tested on Python 3.10+ with zero external dependencies.
- Deterministic token normalization with configurable `|` separator.
- Clean exit code convention for CI/CD scripting.

## License

BSD-3-Clause License. Copyright (c) 2026 harborwright.
