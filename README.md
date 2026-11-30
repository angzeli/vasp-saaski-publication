<h1 align="center">SAASKI</h1>

<p align="center">
  <strong>Source-Unmodified Acceleration on Apple Silicon via Kernel-Library Interposition</strong>
</p>

<p align="center">
  Faster Hybrid-DFT Calculations with VASP
</p>

<p align="center">
  Angze Li
</p>

<p align="center">
  <a href="https://doi.org/10.26434/chemrxiv.15012987/v1"><img src="https://img.shields.io/static/v1?label=DOI&amp;message=10.26434%2Fchemrxiv.15012987%2Fv1&amp;color=B45309&amp;style=flat-square" alt="DOI"></a>
  <a href="chemrxiv-v1/supplement/runs.tsv"><img src="https://img.shields.io/badge/Benchmark_Data-TSV-2A9D8F?style=flat-square" alt="Benchmark Data"></a>
  <a href="https://github.com/angzeli/vasp-saaski"><img src="https://img.shields.io/badge/Software-GitHub-24292F?style=flat-square&amp;logo=github" alt="Software"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-CC_BY_4.0-6B7280?style=flat-square" alt="License"></a>
</p>

---

## Overview

SAASKI is a source-unmodified numerical acceleration framework for VASP on Apple Silicon. Through kernel-library interposition, it selectively routes BLAS and FFT operations to alternative numerical libraries and reuses FFT plans, reducing computational cost without modifying VASP's source code.

This repository serves as the official publication archive for the SAASKI manuscript, preserving versioned preprints, supporting information, and supplementary benchmark data.

## Publication Versions

| Version | Manuscript | Supporting Information | Benchmark Data | DOI |
| :--- | :---: | :---: | :---: | :--- |
| **ChemRxiv v1** | [PDF](chemrxiv-v1/main.pdf) | [PDF](chemrxiv-v1/supporting-information.pdf) | [TSV](chemrxiv-v1/supplement/runs.tsv) | [DOI](https://doi.org/10.26434/chemrxiv.15012987/v1) |

Each directory represents a complete snapshot of the corresponding manuscript version. Previously published versions are preserved.

Publication versioning is independent of SAASKI software releases.

## Supplementary Materials

- **Manuscript:** research methodology, implementation, principal results, and discussion.
- **Supporting Information:** additional implementation details, computational protocols, performance measurements, and numerical validation.
- **Benchmark Data:** machine-readable records of the timed calculations underlying the reported results.

## Software and Reproducibility

| Repository | Description |
| :--- | :--- |
| [vasp-saaski](https://github.com/angzeli/vasp-saaski) | Numerical kernel interposition, acceleration framework, benchmarks, and validation tools. |
| [vasp-6.6.1-macos-arm64-port](https://github.com/angzeli/vasp-6.6.1-macos-arm64-port) | Native VASP compilation and execution infrastructure for Apple Silicon. |

No licensed VASP source code, executables, or PAW datasets are distributed in this repository.

## Citation

If you use SAASKI or reference its methodology, implementation, or benchmark results in your research, please cite the corresponding publication.

**ChemRxiv v1 (2026)**

Li, A. *Source-Unmodified Acceleration on Apple Silicon via Kernel-Library Interposition (SAASKI): Faster Hybrid-DFT Calculations with VASP.* ChemRxiv, 2026. Preprint.
https://doi.org/10.26434/chemrxiv.15012987/v1

### BibTeX

```bibtex
@article{li2026saaski,
  author  = {Li, Angze},
  title   = {Source-Unmodified Acceleration on {Apple Silicon}
             via Kernel-Library Interposition ({SAASKI}):
             Faster {Hybrid-DFT} Calculations with {VASP}},
  journal = {ChemRxiv},
  year    = {2026},
  doi     = {10.26434/chemrxiv.15012987/v1},
  note    = {Preprint, version 1}
}
```

For reproducibility, please cite the specific manuscript version corresponding to the methodology or benchmark data used.

## License

Original publication materials are licensed under the [Creative Commons Attribution 4.0 International License](LICENSE), unless otherwise indicated.

Third-party materials and the associated software remain subject to their respective licensing terms.
