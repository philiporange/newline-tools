# Newline Tools

Line-oriented file processing utilities for working with large text datasets. Provides `shuffle`, `dedupe`, `split`, and `sample` operations through both the `newline` CLI and a Python API.

## Installation

Requires Python 3.6+ (`tqdm` and `profusion` are installed automatically).

```bash
pip install newline-tools
```

Or from a local checkout:

```bash
pip install .
```

## Quick Start

### CLI

The `newline` command (also runnable via `python -m newline_tools`) provides four subcommands:

```bash
newline <command> [options]
```

**Shuffle lines in a file:**

```bash
newline shuffle input.txt shuffled.txt [-b BUFFER_SIZE] [--progress] [--seed SEED]
```

- `-b, --buffer_size`: Buffer size in bytes (default: `1073741824` / 1 GB)
- `--progress`: Show progress bars during shuffling
- `--seed`: Integer seed for reproducible output

**Remove duplicate lines (Bloom filter):**

```bash
newline dedupe input.txt deduped.txt [--progress] [--error_ratio ERROR_RATIO]
```

- `--progress`: Show progress bar and summary statistics
- `--error_ratio`: Bloom filter false-positive error ratio (default: `1e-5`)

**Split a file into parts:**

```bash
newline split input.txt output_prefix (-n NUM_PARTS | -s SIZE | -p PROPORTIONS ...) [--progress]
```

- `-n, --num_parts`: Number of parts to split into
- `-s, --size`: Size of each part (note: CLI passes a string while `Split.split_by_size` expects an integer line count; use `-n`, `-p`, or the Python API)
- `-p, --proportions`: Proportions for each part (normalized automatically)
- `--progress`: Accepted by the CLI

```bash
newline split input.txt out/part.txt -n 5
newline split input.txt out/split.txt -p 0.8 0.1 0.1
```

**Sample lines from a file:**

```bash
newline sample input.txt sampled.txt (-n NUM_LINES | -p PERCENTAGE) [--progress] [--seed SEED]
```

- `-n, --num_lines`: Number of lines to sample
- `-p, --percentage`: Percentage of lines to sample
- `--progress`: Accepted by the CLI
- `--seed`: Integer seed for reproducible output

### Python API

```python
from newline_tools import Shuffle, Dedupe, Split, Sample

# Shuffle
shuffler = Shuffle(
    "input.txt",
    buffer_size=2**24,
    ignore_empty=True,
    progress=True,
    rounds=2,
    seed=42,
)
shuffler.shuffle("shuffled.txt")

# Dedupe
deduper = Dedupe("input.txt", progress=True)
deduper.dedupe("deduped.txt", error_ratio=1e-5)

# Split
splitter = Split("input.txt", output_prefix="out/part.txt", progress=True)
splitter.split_by_parts(5)
# or
splitter.split_by_size(100000)  # lines per file
# or
splitter.split_by_proportion([0.8, 0.1, 0.1])

# Sample
sampler = Sample("input.txt", "sampled.txt", sample_size=10000, progress=True, seed=42)
sampler.sample(method="reservoir")  # or "index"
```

## Project Structure

- `src/newline_tools/__main__.py` — `newline` CLI entry point
- `src/newline_tools/shuffle.py` — `Shuffle` class and standalone `python -m newline_tools.shuffle` entry point
- `src/newline_tools/dedupe.py` — `Dedupe` class (Bloom filter via `profusion`) and `python -m newline_tools.dedupe`
- `src/newline_tools/split.py` — `Split` class (`split_by_parts`, `split_by_size`, `split_by_proportion`)
- `src/newline_tools/sample.py` — `Sample` class (`reservoir` and `index` sampling) and `python -m newline_tools.sample`
- `src/newline_tools/utils.py` — Line-counting helper
- `tests/` — Unit tests for each operation

For detailed flags, module entry points, behavior notes, and troubleshooting, see [USAGE.md](USAGE.md).
