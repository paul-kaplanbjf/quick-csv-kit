# quick-csv-kit

Small port probing toolkit for log processing.

## Why

Existing alternatives are fine, but they are heavy for small scripts. This is a lighter option.

## Features

- Deterministic results
- Streams large inputs instead of loading them into memory
- Works with Python 3.9+
- Type hints included
- Clear progress output for long runs
- Supports reading from stdin

## Getting started

```bash
cargo install nano-sort-lite
```

## Usage

```rust
$ cat file | nano-sort-lite
$ nano-sort-lite file --limit 10
```

## Roadmap

- Add a Windows-specific test matrix
- Speed up the hot path a little
- Support additional output formats

## License

MIT
