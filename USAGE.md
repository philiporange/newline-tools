# Newline Tools Usage Reference

Newline Tools provides four line-oriented operations for large text files (shuffle, dedupe, split, sample), available as the `newline` command and as Python classes. Files are treated as text and processed line by line; a "line" is whatever ends in a newline.

## Quick Start

```
pip install newline-tools
newline shuffle input.txt shuffled.txt --progress
```

```python
from newline_tools import Shuffle

Shuffle("input.txt", seed=42).shuffle("shuffled.txt")
```

## Installation

Python 3.6 or newer. The package requires `tqdm` and `profusion` (the latter provides the Bloom filter used by dedupe); both are listed in `requirements.txt` and installed with the package.

From a checkout of the repository:

```
pip install .
```

This installs the `newline` console command (entry point `newline_tools.__main__:main`) and the `newline_tools` package. The package can also be run as `python -m newline_tools`.

## Command Line

```
newline <command> [options]
```

With no command (or an unknown one) the help text is printed and the exit status is 1. Every command reads the whole input once up front to count its lines.

### shuffle

```
newline shuffle <input_file> <output_file> [-b BUFFER_SIZE] [--progress] [--seed SEED]
```

| Argument | Meaning |
|---|---|
| `input_file` | Path to the input file. |
| `output_file` | Path to the output file (overwritten). |
| `-b`, `--buffer_size` | Buffer size in bytes, integer. Default 1073741824 (1 GB). |
| `--progress` | Show progress bars and print a message per round. |
| `--seed` | Integer seed for reproducible output. |

The command line always shuffles in a single round and keeps empty lines. Rounds and empty-line skipping are available only through the Python class (see below).

How it works: lines are accumulated until the buffer exceeds the buffer size, then shuffled in memory and written to one of several temporary files in round-robin order (the number of temporary files is `file size // buffer size + 1`). The output is written by repeatedly picking a temporary file at random, weighted by how many lines it has left, and copying one line.

```
newline shuffle corpus.txt corpus.shuffled.txt -b 268435456 --seed 7 --progress
```

### dedupe

```
newline dedupe <input_file> <output_file> [--progress] [--error_ratio ERROR_RATIO]
```

| Argument | Meaning |
|---|---|
| `input_file` | Path to the input file. |
| `output_file` | Path to the output file (overwritten). |
| `--progress` | Show a progress bar (with unique and duplicate counts) and print a summary at the end. |
| `--error_ratio` | Bloom filter error ratio, float. Default `1e-5`. |

Duplicates are detected with a Bloom filter sized for `max(number of lines, 1000000)` entries. Lines are compared after stripping leading and trailing whitespace, but the original line is written out. The first occurrence of each line is kept, in input order. Because a Bloom filter has false positives, a small fraction of genuinely unique lines (roughly the error ratio) can be dropped; a lower ratio uses more memory.

With `--progress` the summary printed at the end has the lines `Deduped <total>`, `Unique lines: <n>`, `Duplicates removed: <n>` and `Deduplication ratio: <unique/total as a percentage>`.

```
newline dedupe urls.txt urls.unique.txt --error_ratio 1e-7 --progress
```

### split

```
newline split <input_file> <output_prefix> (-n NUM_PARTS | -s SIZE | -p PROPORTION [PROPORTION ...]) [--progress]
```

| Argument | Meaning |
|---|---|
| `input_file` | Path to the input file. |
| `output_prefix` | Prefix for the output files. |
| `-n`, `--num_parts` | Split into this many parts of equal line count. |
| `-s`, `--size` | Size of each part. See Known issues: the command line currently cannot use this option. |
| `-p`, `--proportions` | One or more floats giving the share of lines for each part. They are normalised by their sum, so they do not have to add up to 1. |
| `--progress` | Accepted, but has no visible effect. |

Exactly one of `-n`, `-s`, `-p` is required. Output files are named `<base>-<index><ext>`, where the prefix is split at its last extension and the index starts at 0. For example the prefix `out/part` gives `out/part-0`, `out/part-1`, and the prefix `out/part.txt` gives `out/part-0.txt`, `out/part-1.txt`. The output directory must already exist. Parts are consecutive blocks of lines, so shuffle first if you want random parts. An empty input produces no files.

```
newline split data.txt out/part.txt -n 5
newline split data.txt out/split.txt -p 0.8 0.1 0.1
```

With `-n`, each part gets `ceil(lines / n)` lines, so the last parts may be smaller or missing. With `-p`, each part gets `round(share * lines)` lines and the last part receives the remainder.

### sample

```
newline sample <input_file> <output_file> (-n NUM_LINES | -p PERCENTAGE) [--progress] [--seed SEED]
```

| Argument | Meaning |
|---|---|
| `input_file` | Path to the input file. |
| `output_file` | Path to the output file (overwritten). |
| `-n`, `--num_lines` | Number of lines to sample. |
| `-p`, `--percentage` | Percentage (0 to 100) of the input lines to sample; the count is `int(lines * percentage / 100)`. |
| `--progress` | Accepted, but has no visible effect. |
| `--seed` | Integer seed for reproducible output. |

If both `-n` and `-p` are given, `-n` wins. If neither is given (or the value is 0), the command prints `Error: Either --num_lines or --percentage must be specified` and exits with status 1. The command line always uses reservoir sampling: the output contains the sampled lines in a mixed order, not necessarily the input order. A sample size larger than the number of lines yields all lines.

```
newline sample big.txt small.txt -n 10000 --seed 1
newline sample big.txt tenth.txt -p 10
```

## Python API

```python
from newline_tools import Shuffle, Dedupe, Split, Sample
```

Each class counts the lines of its input file when constructed, so the file must exist.

### Shuffle

```python
Shuffle(input_file, buffer_size=2**30, ignore_empty=False, progress=False, rounds=1, seed=None)
Shuffle.shuffle(output_file)
```

- `ignore_empty`: when true, lines containing only whitespace are dropped.
- `rounds`: number of full shuffle passes. Intermediate rounds write to temporary files and only the last writes to `output_file`.
- `seed`: seeds a private random generator, so the same seed, input and buffer size give the same output.
- Output lines always end with a newline, even if the last input line did not.

```python
Shuffle("input.txt", buffer_size=2**24, progress=True, ignore_empty=True, rounds=2, seed=42).shuffle("output.txt")
```

### Dedupe

```python
Dedupe(input_file, progress=False)
Dedupe.dedupe(output_file, error_ratio=1e-5)
```

```python
Dedupe("input.txt", progress=True).dedupe("output.txt", error_ratio=1e-6)
```

### Split

```python
Split(input_file, output_prefix=None, progress=False)
Split.split_by_parts(n)
Split.split_by_size(size)
Split.split_by_proportion(proportions)
```

- `output_prefix` defaults to the input path without its extension, so `data.txt` produces `data-0`, `data-1`, and so on.
- `split_by_parts(n)`: `n` parts of `ceil(lines / n)` lines.
- `split_by_size(size)`: `size` is an integer number of lines per part; the last part holds the remainder. It does not parse strings such as `"100MB"`.
- `split_by_proportion(proportions)`: list of numbers, normalised by their sum.
- The methods return nothing; they write the files.

```python
splitter = Split("input.txt", output_prefix="parts/chunk.txt")
splitter.split_by_proportion([0.8, 0.1, 0.1])   # parts/chunk-0.txt, chunk-1.txt, chunk-2.txt
Split("input.txt", "parts/rows.txt").split_by_size(100000)   # 100000 lines per file
```

### Sample

```python
Sample(input_file, output_file, sample_size, progress=False, seed=None)
Sample.sample(method="reservoir")
Sample.reservoir_sample()
Sample.index_sample()
```

- `method="reservoir"` makes one pass and keeps a random reservoir of `sample_size` lines; output order is not the input order.
- `method="index"` picks random line numbers first and then copies those lines, so output is in input order. It needs the line count in advance and an input with at least one line.
- Any other method raises `ValueError("Invalid sampling method. Choose 'reservoir' or 'index'.")`.

```python
Sample("input.txt", "sample.txt", sample_size=10000, seed=42).sample(method="index")
```

### Module entry points

`newline_tools.shuffle`, `newline_tools.dedupe` and `newline_tools.sample` each also have their own `main()` and can be run with `python -m newline_tools.shuffle`, `python -m newline_tools.dedupe` and `python -m newline_tools.sample`. Their options differ from the `newline` command:

- `python -m newline_tools.shuffle input output [-b BUFFER_SIZE] [--progress] [--include_empty] [-r ROUNDS] [--seed SEED]`: empty lines are dropped unless `--include_empty` is given (the help text for that flag says the opposite, but the code passes `ignore_empty=not include_empty`); the buffer size is raised to at least 1 MB (2**20 bytes); `-r` sets the number of rounds (default 1).
- `python -m newline_tools.dedupe input output [--progress] [--error_ratio ERROR_RATIO]`: same as the `newline dedupe` command.
- `python -m newline_tools.sample input output -n NUMBER [-m {reservoir,index}] [-s SEED] [-p]`: `-n` is required, `-m` defaults to `reservoir`, `-s` is the seed and `-p` is `--progress`.

## Configuration

There are no environment variables or configuration files. Behaviour is controlled only by the options above.

| Setting | Where | Default |
|---|---|---|
| Shuffle buffer size | `-b` / `buffer_size` | 1 GB (2**30 bytes) |
| Shuffle rounds | `rounds`, or `-r` in `python -m newline_tools.shuffle` | 1 |
| Skip empty lines when shuffling | `ignore_empty`; `python -m newline_tools.shuffle` skips them unless `--include_empty` | off |
| Bloom filter error ratio | `--error_ratio` / `error_ratio` | 1e-5 |
| Seed | `--seed` / `seed` | none (random) |
| Progress output | `--progress` / `progress` | off |
| Sampling method | `method` / `-m` (module entry point only) | reservoir |

## Common Patterns

Create train, validation and test files from a corpus: shuffle, then split by proportion.

```
newline shuffle corpus.txt corpus.shuffled.txt --seed 1
mkdir -p splits
newline split corpus.shuffled.txt splits/corpus.txt -p 0.8 0.1 0.1
```

This produces `splits/corpus-0.txt`, `splits/corpus-1.txt` and `splits/corpus-2.txt`.

Remove duplicates, then take a quick random sample to inspect:

```
newline dedupe raw.txt clean.txt
newline sample clean.txt preview.txt -n 1000 --seed 3
```

Tips:

- Use a buffer size that fits comfortably in RAM; each shuffle needs roughly that much memory, and the data is also written to temporary files in the system temporary directory, so make sure there is disk space for a second copy of the input.
- Use a seed whenever you need to reproduce a result.
- Use `--error_ratio` lower than the default if even a very small loss of unique lines is unacceptable.

## Troubleshooting

- `Error: Either --num_lines or --percentage must be specified`: `newline sample` was given neither option, or the value was 0. Pass `-n` or `-p` with a positive value.
- `ValueError: Invalid sampling method. Choose 'reservoir' or 'index'.`: `Sample.sample` was called with another method name.
- `FileNotFoundError` when constructing any of the classes or running a command: the input file is read immediately to count lines, so check the path.
- `FileNotFoundError` when splitting: the directory part of `output_prefix` must exist before running.
- `split: error: one of the arguments -n/--num_parts -s/--size -p/--proportions is required`: give exactly one of these options.

## Known issues

- `newline split -s SIZE` fails: the command line passes the string to `split_by_size`, which expects an integer line count, so the division raises a `TypeError`. Use `-n` or `-p`, or call `Split.split_by_size` from Python with an integer.
- `newline shuffle` has no `--include_empty` or `--rounds` option; the `newline` command does not expose them (use the Python class or `python -m newline_tools.shuffle`).
- The `--progress` flag of `newline split` and `newline sample` has no effect.
- Shuffle removes only the temporary files still open at the end; files that were exhausted during the output stage are closed but not deleted, so shuffling can leave temporary files behind in the system temporary directory.
- `newline_tools.shuffle`'s own `--include_empty` help text says "Ignore empty lines" but the flag has the opposite effect.
- Dedupe can drop a small number of unique lines because of Bloom filter false positives.
