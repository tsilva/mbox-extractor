# Working with mailbox exports

## From Source

```bash
git clone https://github.com/tsilva/mbox-extractor.git
cd mbox-extractor
uv tool install .
mbox-extractor /path/to/search
```

## Commands

```bash
uv tool install mbox-extractor      # install the published CLI
uv tool install .                   # install this checkout as a CLI tool
mbox-extractor /path/to/search      # extract attachments from all .mbox files below a path
uv run python -c "from mbox_extractor import extract_mbox; print('OK')"  # verify import
```

## Python API

```python
from mbox_extractor import extract_mbox

count = extract_mbox("/path/to/archive.mbox")
count = extract_mbox("/path/to/archive.mbox", output_dir="/custom/output")
count = extract_mbox("/path/to/archive.mbox", show_progress=False)
```

`extract_mbox` returns the number of attachments written. When `output_dir` is omitted, attachments go into a folder with the same path as the source `.mbox` file without the extension.

## Configuration and behavior

- Requires Python 3.12 or newer.
- Uses `email.policy.default` and Python's `mailbox.mbox` parser.
- Attachment filenames are sanitized and made unique with an 8-character MD5 digest of the file content.
- The CLI prints progress with `tqdm`; pass `show_progress=False` when using the Python API in scripts.
- Extraction is local filesystem work only. No external service is called.
- Maintainer releases use the `release-%` Makefile target, which bumps the Hatch version, commits, and pushes.

## Architecture

![mbox-extractor architecture diagram](../architecture.png)
