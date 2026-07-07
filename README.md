# dpa-digitalwires-to-newsmlG2
This project provides a method for transforming entries from the dpa-digitalwires format into an
approximate [NewsML-G2](https://iptc.org/std/NewsML-G2/2.34/specification/NewsML-G2-2.34-specification.html) article format. We tried to closely emulating the NewsML-G2 standard while acknowledging inherent limitations.

This converter creates an **approximation** of the NewsML-G2 format because some information needed for a precise transformation may not be available in the dpa-digitalwires source data. Despite these limitations, the tool provides a practical solution for enhancing interoperability and workflow efficiency.

## Requirements

- Python 3.14 or newer
- [uv](https://docs.astral.sh/uv/) (for local development)

## Installation as a package

```bash
pip install "git+https://github.com/dpa-newslab/dpa-digitalwires-to-newsmlg2.git"
```

## Local development setup

```bash
git clone https://github.com/dpa-newslab/dpa-digitalwires-to-newsmlg2.git
cd dpa-digitalwires-to-newsmlg2
uv sync --group dev
```

## Usage

```python
import newsmlg2
import json

with open("path/to/digitalwires.json") as f:
    dw = json.load(f)

g2_messages = newsmlg2.convert_to_g2(dw)
```

## Tests

```bash
uv sync --group test
uv run pytest
```

## Build

```bash
uv build
```

## Limitations
- no wordcount
- item class, is derived from `article_html` and `associations`
- linkbox is missing a rank therefore order in links cannot be ensured
- there is always only one headline

## License

Copyright 2026 dpa-IT Services GmbH

Apache License, Version 2.0 - see `LICENSE` for details.
