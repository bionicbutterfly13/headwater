# headwater

> Formerly published as **d4-pageindex**.

Vectorless RAG via markdown header parsing.

Zero external dependencies. Optional `d4-eventbus` integration.

## Install

Install from GitHub:

```bash
pip install "git+https://github.com/bionicbutterfly13/headwater"
```

> **Do not run `pip install headwater`.** That name on PyPI belongs to an
> unrelated project. This package is not published on PyPI.

The optional `eventbus` extra needs `d4-eventbus`, which is not publicly
available yet. Headwater works without it.

## Quickstart

```python
from headwater import VaultPageIndexer

indexer = VaultPageIndexer()
chunks = indexer.chunk_for_extraction(markdown_text)
for chunk in chunks:
    print(chunk.path_string(), "—", len(chunk.text), "chars")
```

## License

Apache-2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
