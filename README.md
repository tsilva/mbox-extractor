<p align="center">
  <img src="https://raw.githubusercontent.com/tsilva/mbox-extractor/main/logo.png" alt="mbox-extractor" width="420" />
  <br />
  <!-- repo-tagline:start -->
  <strong>📨 Extract all attachments from mbox email archives recursively 📎</strong>
  <!-- repo-tagline:end -->
</p>

<p align="center">
  <a href="https://pypi.org/project/mbox-extractor/"><img src="https://img.shields.io/pypi/v/mbox-extractor?label=PyPI" alt="Latest mbox-extractor version on PyPI" /></a>
  <a href="https://github.com/tsilva/mbox-extractor/blob/main/pyproject.toml"><img src="https://img.shields.io/badge/Python-%E2%89%A53.12-blue" alt="Python 3.12 or newer" /></a>
  <a href="https://github.com/tsilva/mbox-extractor/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue" alt="MIT license" /></a>
</p>

Use mbox-extractor to recover attachments from a folder of mailbox exports. It searches subfolders for `.mbox` files and processes the messages locally.

## Extract attachments

With uv and Python 3.12 or later, run

```sh
uv tool install mbox-extractor
mbox-extractor /path/to/search
```

Replace the path with the folder containing your exports. For example, attachments from `mail.mbox` appear in a sibling folder called `mail/`. Each filename includes an eight-character digest of the contents so that files with the same original name can be distinguished.

For a single archive or a custom output directory, use the Python function `extract_mbox`.

[Python examples, source installation and releases](https://github.com/tsilva/mbox-extractor/blob/main/docs/guide.md)

## License

[MIT License](https://github.com/tsilva/mbox-extractor/blob/main/LICENSE).
