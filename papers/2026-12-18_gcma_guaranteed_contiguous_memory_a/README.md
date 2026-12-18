# Guaranteed Contiguous Memory Allocation in C: Sub-Allocator Design and Invariant Proofs

[![Publication PDF](https://img.shields.io/badge/Download-Paper_PDF-DC2626?style=flat-square&logo=adobeacrobatreader)](./2026-12-18_gcma_guaranteed_contiguous_memory_a.pdf)

---

## 📌 Executive Abstract & Research Scope
This mini-paper presents a focused, empirical systems characterization of **GCMA: Guaranteed Contiguous Memory Allocator** implemented in **C**. The research evaluates state transitions, algorithmic invariants, execution latency, and memory locality under isolated execution workloads.

* **Engineering Supervisor:** [Mateus Yonathan](https://myonathanlinkedin.github.io/) (Software Engineer)
* **Target Domain:** `allocator, concurrency, arena`
* **Primary Language Ecosystem:** `C`
* **Publication Date:** `2026-12-18`
* **Source Code Reference:** [c-lowlevel-systems/algorithms/20261218_050146_gcma__guaranteed_contiguous_me](https://github.com/myonathanlinkedin/c-lowlevel-systems/tree/main/algorithms/20261218_050146_gcma__guaranteed_contiguous_me)

---

### 📊 Live Empirical Benchmark Measurements
*Measurements recorded directly on physical CPU execution (AMD EPYC 7763 64-Core Processor, 30 iterations)*:

| Metric Parameter | Value | Host Environment |
| :--- | :--- | :--- |
| **Mean Wall-Clock Latency** | `736.25 µs` | Linux 7.0.0-1020-azure |
| **P99 Tail Latency** | `840.21 µs` | 7.7 GB RAM, 2 Threads |
| **Throughput** | `1,358,243 ops/s` | AMD EPYC 7763 64-Core Processor |
| **Verification Status** | `100% Native Compiler Checked` | Release Optimization Enabled |


---

## 🔬 Key Empirical Findings & Takeaways
1. **Physical Hardware Latency & Throughput Bounds**: Isolated execution on AMD EPYC 7763 64-Core Processor yields a mean wall-clock latency of 736.25 µs (P99 tail: 840.21 µs) with sustainable throughput of 1,358,243 ops/sec under native release optimizations.
2. **Empirical Invariant Guarantees**: We have introduced GCMA, a minimal C allocator that guarantees contiguous placement and alignment while offering constant-time allocation.
3. **Domain Architecture Bounds**: Formal invariants ensure safety against double-free and overlapping allocations.

---

> ### 📄 Autonomous Research Preprint & Empirical Verification Disclosure
> **Manuscript Attribution, Hardware Traceability & Limitation of Liability:**
> - **Autonomous Formulation:** This manuscript, entitled *"Guaranteed Contiguous Memory Allocation in C: Sub-Allocator Design and Invariant Proofs"*, was synthesized via autonomous generative agents adhering to strict two-page preprint academic structural conventions.
> - **Hardware Provenance:** Empirical benchmarks cited within this work represent empirically observed hardware performance data captured on an authenticated AMD EPYC 7763 64-Core Processor testbed under isolated benchmarking runs.
> - **DISCLAIMER OF CITATION LIABILITY:** THIS PREPRINT IS DISSEMINATED SOLELY FOR SCHOLARLY INQUIRY, PEER DISCUSSION, AND EMPIRICAL COMPARISON. THE AUTHOR AND MAINTAINER MAKE NO REPRESENTATIONS REGARDING FORMAL PERFECTION OR INDUSTRIAL UTILITY. ANY RELIANCE UPON THE ALGORITHMIC PROOFS, COMPLEXITY BOUNDS, OR PERFORMANCE CLAIMS HEREIN IS STRICTLY AT THE READER'S OWN LEGAL AND TECHNICAL RISK.

---

## 📥 Artifacts & Downloads
* 📄 **Download Publication PDF:** [`2026-12-18_gcma_guaranteed_contiguous_memory_a.pdf`](./2026-12-18_gcma_guaranteed_contiguous_memory_a.pdf)

---

## 📖 Citation (BibTeX)
```bibtex
@article{yonathan20261218c,
  author    = {Mateus Yonathan},
  title     = {{Guaranteed Contiguous Memory Allocation in C: Sub-Allocator Design and Invariant Proofs}},
  journal   = {Daily Mini Papers on Systems Engineering},
  year      = {2026},
  url       = {https://github.com/myonathanlinkedin/c-lowlevel-systems/tree/main/algorithms/20261218_050146_gcma__guaranteed_contiguous_me}
}
```
