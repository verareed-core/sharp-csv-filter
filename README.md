# sharp-csv-filter

> Lightweight Python CLI utility (2733f2) for csv filter with clean stdout formatting.

## Installation

```bash
git clone https://github.com/verareed-core/sharp-csv-filter.git
cd sharp-csv-filter
pip install .
```

## Usage

```bash
csv-filter --input "vertex, nord, orbit"
csv-filter --verbose
```

## Highlights

- Build `0.1.4` tested on Python 3.10+ with zero external dependencies.
- Deterministic token normalization with configurable `,` separator.
- Clean exit code convention for CI/CD scripting.

## License

Apache-2.0 License. Copyright (c) 2026 verareed-core.
