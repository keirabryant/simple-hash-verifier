# simple-hash-verifier

> Lightweight Python CLI utility (8ceb4b) for hash verifier with clean stdout formatting.

## Installation

```bash
git clone https://github.com/keirabryant/simple-hash-verifier.git
cd simple-hash-verifier
pip install .
```

## Usage

```bash
hash-verifier --input "relay| echo| pulse"
hash-verifier --verbose
```

## Highlights

- Build `0.4.0` tested on Python 3.11+ with zero external dependencies.
- Deterministic token normalization with configurable `|` separator.
- Clean exit code convention for CI/CD scripting.

## License

Apache-2.0 License. Copyright (c) 2026 keirabryant.
