# Aryan Patil

**Systems & Applied AI Engineer** building verifiable LLM/retrieval pipelines, static analysis tooling, and low-level C/Rust systems software.

### Core Technical Areas
- **Applied AI & Retrieval Systems:** Hybrid retrieval (BM25 + dense vectors + knowledge graphs), deterministic policy/citation enforcement, LoRA adaptation, and reproducible evaluation harnesses.
- **Systems & Low-Level Engineering:** Safe Rust FFI over the CUDA Driver API, zero-dependency C11 systems programming, x86 BIOS/MBR bootloaders, and minimal Linux initramfs builds.
- **Developer & Security Tooling:** Tree-sitter multi-language AST indexing, diff-to-AST static security rules, SARIF reporting, and CI/CD automation.

---

### Featured Projects

| Project | Focus | Highlights | CI |
|---|---|---|---|
| [**contract-compliance-engine**](https://github.com/Aryan-Patil-git/contract-compliance-engine) | Applied AI / Policy-as-Code | Layout-aware contract ingestion (`TXT`/`MD`/`DOCX`/`PDF`), cross-reference graph, deterministic policy gates, LoRA adaptation, and reproducible `B0`–`B7` benchmark harness | [![CI](https://github.com/Aryan-Patil-git/contract-compliance-engine/actions/workflows/ci.yml/badge.svg)](https://github.com/Aryan-Patil-git/contract-compliance-engine/actions/workflows/ci.yml) |
| [**hybrid-graphrag**](https://github.com/Aryan-Patil-git/hybrid-graphrag) | Retrieval / Knowledge Graphs | BM25 + dense vector + $k$-hop graph traversal fused with RRF and strict source-citation enforcement (`1.00` multi-hop recall on bundled 12-query eval) | [![CI](https://github.com/Aryan-Patil-git/hybrid-graphrag/actions/workflows/ci.yml/badge.svg)](https://github.com/Aryan-Patil-git/hybrid-graphrag/actions/workflows/ci.yml) |
| [**ast-pr-auditor**](https://github.com/Aryan-Patil-git/ast-pr-auditor) | Security / Static Analysis | Tree-sitter parser (Python, C, C++, Rust) with SQLite symbol/call-graph index, diff-to-AST mapping, deterministic rules (`PY`/`C`/`RS`), and SARIF CI integration | [![CI](https://github.com/Aryan-Patil-git/ast-pr-auditor/actions/workflows/ci.yml/badge.svg)](https://github.com/Aryan-Patil-git/ast-pr-auditor/actions/workflows/ci.yml) |
| [**cuda-oxide-ptx**](https://github.com/Aryan-Patil-git/cuda-oxide-ptx) | Rust / GPU Systems | Safe, zero-toolkit Rust wrapper over the CUDA Driver API for validating, JIT-compiling, and launching raw PTX kernels (benchmarked on RTX 4070) | [![CI](https://github.com/Aryan-Patil-git/cuda-oxide-ptx/actions/workflows/ci.yml/badge.svg)](https://github.com/Aryan-Patil-git/cuda-oxide-ptx/actions/workflows/ci.yml) |

### Additional Systems & AI Repositories
- [**incident-copilot**](https://github.com/Aryan-Patil-git/incident-copilot) — Grounded incident investigation copilot with hybrid retrieval, abstention calibration, read-only guardrails, and `B0`–`B6` benchmark suite.
- [**c-antivirus-engine**](https://github.com/Aryan-Patil-git/c-antivirus-engine) — Zero-dependency C11 antivirus scanner with raw-FD sliding-window I/O buffer, RFC 6234 SHA-256, wildcard hex DB, and entropy/ELF/PE heuristics.
- [**custom-linux-distro**](https://github.com/Aryan-Patil-git/custom-linux-distro) — 4-module BusyBox initramfs builder, MBR partitioner, ext4/swap verifier, and installer pipeline.
- [**grub-linux-bootloader**](https://github.com/Aryan-Patil-git/grub-linux-bootloader) — x86 BIOS/MBR real-to-protected-mode bootloader, Linux `bzImage` zero-page builder, and `bootctl` CLI.
