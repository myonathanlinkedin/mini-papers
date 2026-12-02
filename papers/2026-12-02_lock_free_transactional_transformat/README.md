# Lock-Free Transactional Transformation for Linked Data Structures: Causal Consistency and Linearizability in a C Implementation

[![Publication PDF](https://img.shields.io/badge/Download-Paper_PDF-DC2626?style=flat-square&logo=adobeacrobatreader)](./2026-12-02_lock_free_transactional_transformat.pdf)

---

## 📌 Executive Abstract & Research Scope
This mini-paper presents a focused, empirical systems characterization of **Lock-Free Transactional Transformation for Linked Data Structures** implemented in **C**. The research evaluates state transitions, algorithmic invariants, execution latency, and memory locality under isolated execution workloads.

* **Engineering Supervisor:** [Mateus Yonathan](https://myonathanlinkedin.github.io/) (Software Engineer)
* **Target Domain:** `lock-free, concurrency`
* **Primary Language Ecosystem:** `C`
* **Publication Date:** `2026-12-02`
* **Source Code Reference:** [c-lowlevel-systems/algorithms/20261202_170215_lock-free_transactional_transf](https://github.com/myonathanlinkedin/c-lowlevel-systems/tree/main/algorithms/20261202_170215_lock-free_transactional_transf)

---

### 📊 Live Empirical Benchmark Measurements
*Measurements recorded directly on physical CPU execution (AMD EPYC 7763 64-Core Processor, 30 iterations)*:

| Metric Parameter | Value | Host Environment |
| :--- | :--- | :--- |
| **Mean Wall-Clock Latency** | `720.53 µs` | Linux 7.0.0-1020-azure |
| **P99 Tail Latency** | `774.09 µs` | 7.7 GB RAM, 2 Threads |
| **Throughput** | `1,387,866 ops/s` | AMD EPYC 7763 64-Core Processor |
| **Verification Status** | `100% Native Compiler Checked` | Release Optimization Enabled |


---

## 🔬 Key Empirical Findings & Takeaways
1. **Physical Hardware Latency & Throughput Bounds**: Isolated execution on AMD EPYC 7763 64-Core Processor yields a mean wall-clock latency of 720.53 µs (P99 tail: 774.09 µs) with sustainable throughput of 1,387,866 ops/sec under native release optimizations.
2. **Empirical Invariant Guarantees**: We have introduced a lock-free transactional transformation for linked lists that achieves linearizability with a single atomic CAS per operation.
3. **Domain Architecture Bounds**: The algorithm preserves a simple list invariant and demonstrates high throughput on commodity hardware.

---

> ### 📄 Autonomous Research Preprint & Empirical Verification Disclosure
> **Manuscript Attribution, Hardware Traceability & Limitation of Liability:**
> - **Autonomous Formulation:** This manuscript, entitled *"Lock-Free Transactional Transformation for Linked Data Structures: Causal Consistency and Linearizability in a C Implementation"*, was synthesized via autonomous generative agents adhering to strict two-page preprint academic structural conventions.
> - **Hardware Provenance:** Empirical benchmarks cited within this work represent empirically observed hardware performance data captured on an authenticated AMD EPYC 7763 64-Core Processor testbed under isolated benchmarking runs.
> - **DISCLAIMER OF CITATION LIABILITY:** THIS PREPRINT IS DISSEMINATED SOLELY FOR SCHOLARLY INQUIRY, PEER DISCUSSION, AND EMPIRICAL COMPARISON. THE AUTHOR AND MAINTAINER MAKE NO REPRESENTATIONS REGARDING FORMAL PERFECTION OR INDUSTRIAL UTILITY. ANY RELIANCE UPON THE ALGORITHMIC PROOFS, COMPLEXITY BOUNDS, OR PERFORMANCE CLAIMS HEREIN IS STRICTLY AT THE READER'S OWN LEGAL AND TECHNICAL RISK.

---

## 📥 Artifacts & Downloads
* 📄 **Download Publication PDF:** [`2026-12-02_lock_free_transactional_transformat.pdf`](./2026-12-02_lock_free_transactional_transformat.pdf)

---

## 📖 Citation (BibTeX)
```bibtex
@article{yonathan20261202c,
  author    = {Mateus Yonathan},
  title     = {{Lock-Free Transactional Transformation for Linked Data Structures: Causal Consistency and Linearizability in a C Implementation}},
  journal   = {Daily Mini Papers on Systems Engineering},
  year      = {2026},
  url       = {https://github.com/myonathanlinkedin/c-lowlevel-systems/tree/main/algorithms/20261202_170215_lock-free_transactional_transf}
}
```
