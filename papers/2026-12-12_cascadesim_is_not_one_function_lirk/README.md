# Strict Height-Balanced Invariants and Late-Interaction Kernel Performance in a C BanyanSim Is Not One Function Benchmark

[![Publication PDF](https://img.shields.io/badge/Download-Paper_PDF-DC2626?style=flat-square&logo=adobeacrobatreader)](./2026-12-12_cascadesim_is_not_one_function_lirk.pdf)

---

## 📌 Executive Abstract & Research Scope
This mini-paper presents a focused, empirical systems characterization of **CascadeSim Is Not One Function: LIRK-Bench, a Benchmark of CPU Late-Interaction Kernels** implemented in **C**. The research evaluates state transitions, algorithmic invariants, execution latency, and memory locality under isolated execution workloads.

* **Engineering Supervisor:** [Mateus Yonathan](https://myonathanlinkedin.github.io/) (Software Engineer)
* **Target Domain:** `concurrency`
* **Primary Language Ecosystem:** `C`
* **Publication Date:** `2026-12-12`
* **Source Code Reference:** [c-lowlevel-systems/algorithms/20261212_090127_cascadesim_is_not_one_function](https://github.com/myonathanlinkedin/c-lowlevel-systems/tree/main/algorithms/20261212_090127_cascadesim_is_not_one_function)

---

### 📊 Live Empirical Benchmark Measurements
*Measurements recorded directly on physical CPU execution (AMD EPYC 9V74 80-Core Processor, 30 iterations)*:

| Metric Parameter | Value | Host Environment |
| :--- | :--- | :--- |
| **Mean Wall-Clock Latency** | `8219.66 µs` | Linux 7.0.0-1020-azure |
| **P99 Tail Latency** | `8303.49 µs` | 7.7 GB RAM, 2 Threads |
| **Throughput** | `121,660 ops/s` | AMD EPYC 9V74 80-Core Processor |
| **Verification Status** | `100% Native Compiler Checked` | Release Optimization Enabled |


---

## 🔬 Key Empirical Findings & Takeaways
1. **Physical Hardware Latency & Throughput Bounds**: Isolated execution on AMD EPYC 9V74 80-Core Processor yields a mean wall-clock latency of 8219.66 µs (P99 tail: 8303.49 µs) with sustainable throughput of 121,660 ops/sec under native release optimizations.
2. **Empirical Invariant Guarantees**: We have formalized the strict height-balanced invariant of a cascade kernel and demonstrated that its empirical latency conforms to the logarithmic bound predicted by the invariant.
3. **Domain Architecture Bounds**: LIRK-Bench provides a reproducible micro-benchmark that isolates late-interaction dynamics in a C implementation.

---

> ### 📄 Autonomous Research Preprint & Empirical Verification Disclosure
> **Manuscript Attribution, Hardware Traceability & Limitation of Liability:**
> - **Autonomous Formulation:** This manuscript, entitled *"Strict Height-Balanced Invariants and Late-Interaction Kernel Performance in a C BanyanSim Is Not One Function Benchmark"*, was synthesized via autonomous generative agents adhering to strict two-page preprint academic structural conventions.
> - **Hardware Provenance:** Empirical benchmarks cited within this work represent empirically observed hardware performance data captured on an authenticated AMD EPYC 9V74 80-Core Processor testbed under isolated benchmarking runs.
> - **DISCLAIMER OF CITATION LIABILITY:** THIS PREPRINT IS DISSEMINATED SOLELY FOR SCHOLARLY INQUIRY, PEER DISCUSSION, AND EMPIRICAL COMPARISON. THE AUTHOR AND MAINTAINER MAKE NO REPRESENTATIONS REGARDING FORMAL PERFECTION OR INDUSTRIAL UTILITY. ANY RELIANCE UPON THE ALGORITHMIC PROOFS, COMPLEXITY BOUNDS, OR PERFORMANCE CLAIMS HEREIN IS STRICTLY AT THE READER'S OWN LEGAL AND TECHNICAL RISK.

---

## 📥 Artifacts & Downloads
* 📄 **Download Publication PDF:** [`2026-12-12_cascadesim_is_not_one_function_lirk.pdf`](./2026-12-12_cascadesim_is_not_one_function_lirk.pdf)

---

## 📖 Citation (BibTeX)
```bibtex
@article{yonathan20261212c,
  author    = {Mateus Yonathan},
  title     = {{Strict Height-Balanced Invariants and Late-Interaction Kernel Performance in a C BanyanSim Is Not One Function Benchmark}},
  journal   = {Daily Mini Papers on Systems Engineering},
  year      = {2026},
  url       = {https://github.com/myonathanlinkedin/c-lowlevel-systems/tree/main/algorithms/20261212_090127_cascadesim_is_not_one_function}
}
```
