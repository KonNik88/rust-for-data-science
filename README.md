# 🦀 Rust for Data Science

[![Repo](https://img.shields.io/badge/repo-rust--for--data--science-black)](https://github.com/KonNik88/rust-for-data-science)
[![Rust](https://img.shields.io/badge/Rust-1.78%2B-black?logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![Polars](https://img.shields.io/badge/Polars-DataFrame-blue)](https://pola.rs)
[![PyO3](https://img.shields.io/badge/PyO3-Python%20bindings-3776AB?logo=python&logoColor=white)](https://pyo3.rs/)
[![Maturin](https://img.shields.io/badge/maturin-build%20wheels-3776AB?logo=python&logoColor=white)](https://www.maturin.rs/)
[![Axum](https://img.shields.io/badge/Axum-async%20web-6E56CF)](https://docs.rs/axum)
[![Tokio](https://img.shields.io/badge/Tokio-async%20runtime-0F172A)](https://tokio.rs/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/KonNik88/rust-for-data-science/pulls)
[![CI](https://github.com/KonNik88/rust-for-data-science/actions/workflows/ci.yml/badge.svg)](https://github.com/KonNik88/rust-for-data-science/actions)



Learning **Rust** through a sequence of small but meaningful projects, each directly connected to real **Data Science / ML** workflows.

---

## Overview

This repository is a personal roadmap for exploring Rust as a high-performance companion to Python-based data science.

Each project is self-contained, with its own README and cargo setup, following the path:

| Stage | Project | Focus | Core crates |
|-------|---------|-------|-------------|
| 1 | **csv2parquet-rs** | CLI tool to convert/filter CSV → Parquet | `polars`, `clap`, `serde_json` |
| 2 | **fastops-py** | Python extension module for hot numeric ops | `pyo3`, `maturin`, `ndarray` |
| 3 | **rank-svc-rs** | Async ranking microservice | `axum`, `tokio`, `serde` |
| 4 | *(optional)* **embedding-toolkit-rs**, **polars-lab-rs** | Rust utilities for ML pipelines | `polars`, `ndarray`, `rayon` |

---

## Environment Setup

```bash
# Install Rust toolchain
https://rustup.rs

# Check components
rustup component list --installed

# Add essentials
rustup component add rustfmt clippy
```

Recommended IDE: **RustRover** or **VS Code + rust-analyzer**.

---

## Getting Started

Clone and build:
```bash
git clone https://github.com/KonNik88/rust-for-data-science.git
cd rust-for-data-science/csv2parquet-rs
cargo run -- --input data.csv --output data.parquet
```

---

## Learning Path

1. **CLI Basics** — learn ownership, types, error handling (`anyhow`, `Result`).
2. **Python Bridge** — build a native extension with `PyO3` & `maturin`.
3. **Web Services** — use `axum` to build async APIs and run in Docker.
4. **Integration** — connect Rust utilities into DS/ML pipelines.

---

## Progress Checklist

- [x] Initialize repository
- [ ] Implement `csv2parquet-rs` MVP
- [ ] Add `fastops-py` softmax & cosine top-k
- [ ] Deploy `rank-svc-rs` with Dockerfile
- [ ] Write comparative benchmarks (Rust vs Python)
- [ ] Prepare blog post / README summary

---

## References

- The Rust Book: https://doc.rust-lang.org/book/
- Polars DataFrame: https://pola.rs
- PyO3 Documentation: https://pyo3.rs/
- Axum Web Framework: https://docs.rs/axum
- Maturin Packaging: https://www.maturin.rs/

---

## License

MIT License © 2025 [KonNik88](https://github.com/KonNik88)

---

### About

This repo documents a gradual transition from **Python-first ML** to **Rust-enhanced performance engineering**, combining both worlds for efficient data pipelines.