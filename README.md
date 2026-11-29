# SAASKI — Publication

**Source-Unmodified Acceleration on Apple Silicon via Kernel-Library Interposition (SAASKI): Faster Hybrid-DFT Calculations with VASP**

**Author:** Angze Li

This repository serves as the publication archive for the SAASKI manuscript, including its preprint versions, supporting information, and supplementary benchmark data.

SAASKI is a source-unmodified numerical acceleration framework for VASP on Apple Silicon. It selectively routes BLAS and FFT operations to alternative numerical libraries and reuses FFT plans to improve computational performance while preserving numerical agreement with the reference implementation.

## Publication Versions

| Version | Manuscript | Supporting Information | Supplementary Data | DOI |
| --- | --- | --- | --- | --- |
| ChemRxiv v1 | [PDF](chemrxiv-v1/main.pdf) | [PDF](chemrxiv-v1/supporting-information.pdf) | [TSV](chemrxiv-v1/supplement/runs.tsv) | Pending |

Each directory contains a complete snapshot of the corresponding publication version. Previously released versions are preserved to maintain a consistent and traceable scholarly record.

Publication versions are independent of SAASKI software releases.

## Repository Structure

```text
vasp-saaski-publication/
├── .gitignore
├── LICENSE
├── README.md
├── chemrxiv-v1/
│   ├── main.pdf
│   ├── supporting-information.pdf
│   └── supplement/
│       └── runs.tsv
```

## Software and Reproducibility

The software implementation, benchmark infrastructure, numerical validation tools, and technical documentation are maintained separately in the following repositories:

- [vasp-saaski](https://github.com/angzeli/vasp-saaski) — SAASKI implementation, numerical kernel interposition, performance benchmarks, and validation.
- [vasp-6.6.1-macos-arm64-port](https://github.com/angzeli/vasp-6.6.1-macos-arm64-port) — Native VASP compilation and execution infrastructure for macOS on Apple Silicon.

This repository contains publication-ready documents and supplementary materials only. Manuscript development sources and internal working documents are maintained separately.

No licensed VASP source code, executables, or PAW datasets are distributed.

## Citation

Please cite the corresponding ChemRxiv preprint or the published journal article when referencing this work.

Formal citation information will be provided upon preprint publication.

## License

Unless otherwise indicated, original publication materials and supplementary materials in this repository are licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](LICENSE).

Third-party materials remain subject to their respective rights and permissions. The SAASKI software implementation is distributed separately under its own licensing terms.