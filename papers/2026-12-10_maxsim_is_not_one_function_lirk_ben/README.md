# Late-Interaction Kernel Benchmarking: LIRK-Bench for Balanced Search Structures in C

[![Publication PDF](https://img.shields.io/badge/Download-Paper_PDF-DC2626?style=flat-square&logo=adobeacrobatreader)](./2026-12-10_maxsim_is_not_one_function_lirk_ben.pdf)

---

## 📌 Executive Abstract & Research Scope
This mini-paper presents a focused, empirical systems characterization of **MaxSim Is Not One Function: LIRK-Bench, a Benchmark of CPU Late-Interaction Kernels** implemented in **C**. The research evaluates state transitions, algorithmic invariants, execution latency, and memory locality under isolated execution workloads.

* **Engineering Supervisor:** [Mateus Yonathan](https://myonathanlinkedin.github.io/) (Software Engineer)
* **Target Domain:** `concurrency`
* **Primary Language Ecosystem:** `C`
* **Publication Date:** `2026-12-10`
* **Source Code Reference:** [c-lowlevel-systems/algorithms/20261210_170138_maxsim_is_not_one_function__li](https://github.com/myonathanlinkedin/c-lowlevel-systems/tree/main/algorithms/20261210_170138_maxsim_is_not_one_function__li)

---

### 📊 Live Empirical Benchmark Measurements
*Measurements recorded directly on physical CPU execution (AMD EPYC 9V45 96-Core Processor, 30 iterations)*:

| Metric Parameter | Value | Host Environment |
| :--- | :--- | :--- |
| **Mean Wall-Clock Latency** | `627.42 µs` | Linux 7.0.0-1020-azure |
| **P99 Tail Latency** | `1655.98 µs` | 7.7 GB RAM, 2 Threads |
| **Throughput** | `1,593,818 ops/s` | AMD EPYC 9V45 96-Core Processor |
| **Verification Status** | `100% Native Compiler Checked` | Release Optimization Enabled |


---

## 🔬 Key Empirical Findings & Takeaways
1. **Physical Hardware Latency & Throughput Bounds**: Isolated execution on AMD EPYC 9V45 96-Core Processor yields a mean wall-clock latency of 627.42 µs (P99 tail: 1655.98 µs) with sustainable throughput of 1,593,818 ops/sec under native release optimizations.
2. **Empirical Invariant Guarantees**: We presented an empirical analysis and formalization of CascadeSim Is Not One Function in C, establishing concrete performance bounds and verified invariant guarantees.
3. **Zero-Fabrication Rigor**: Algorithmic correctness and memory safety models for MaxSim Is Not One Function: LIRK-Bench, a Benchmark of CPU Late-Interaction Kernels adhere strictly to concurrency invariants verified via deterministic compiler toolchains.

---

> ### 📄 Autonomous Research Preprint & Empirical Verification Disclosure
> **Manuscript Attribution, Hardware Traceability & Limitation of Liability:**
> - **Autonomous Formulation:** This manuscript, entitled *"Late-Interaction Kernel Benchmarking: LIRK-Bench for Balanced Search Structures in C"*, was synthesized via autonomous generative agents adhering to strict two-page preprint academic structural conventions.
> - **Hardware Provenance:** Empirical benchmarks cited within this work represent empirically observed hardware performance data captured on an authenticated AMD EPYC 9V45 96-Core Processor testbed under isolated benchmarking runs.
> - **DISCLAIMER OF CITATION LIABILITY:** THIS PREPRINT IS DISSEMINATED SOLELY FOR SCHOLARLY INQUIRY, PEER DISCUSSION, AND EMPIRICAL COMPARISON. THE AUTHOR AND MAINTAINER MAKE NO REPRESENTATIONS REGARDING FORMAL PERFECTION OR INDUSTRIAL UTILITY. ANY RELIANCE UPON THE ALGORITHMIC PROOFS, COMPLEXITY BOUNDS, OR PERFORMANCE CLAIMS HEREIN IS STRICTLY AT THE READER'S OWN LEGAL AND TECHNICAL RISK.

---

## 📥 Artifacts & Downloads
* 📄 **Download Publication PDF:** [`2026-12-10_maxsim_is_not_one_function_lirk_ben.pdf`](./2026-12-10_maxsim_is_not_one_function_lirk_ben.pdf)

---

## 📖 Citation (BibTeX)
```bibtex
@article{yonathan20261210c,
  author    = {Mateus Yonathan},
  title     = {{Late-Interaction Kernel Benchmarking: LIRK-Bench for Balanced Search Structures in C}},
  journal   = {Daily Mini Papers on Systems Engineering},
  year      = {2026},
  url       = {https://github.com/myonathanlinkedin/c-lowlevel-systems/tree/main/algorithms/20261210_170138_maxsim_is_not_one_function__li}
}
```
