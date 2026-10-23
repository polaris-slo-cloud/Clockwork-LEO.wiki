# Clockwork

**Scheduling Compound AI System in Space Data Centers**

Clockwork is a planning framework for provisioning compound AI workflows on LEO satellite constellations under end-to-end latency SLOs. It uses predicted orbital geometry to plan provisioning decisions across constellation snapshots, jointly optimizing plane activation, component placement, and reprovisioning cost over time.

<img src="images/Clockwork.png" width="800">

This companion wiki provides the full technical documentation for the Clockwork framework beyond the paper's page limit. It covers three areas:

---

### 1. Full System Model

The [System Model](1.-System-Model) page is a standalone reference for the complete Clockwork formalization. It builds from first principles — a single satellite's orbital mechanics through to the cyclic provisioning schedule — covering:

- Satellite position equations, Earth rotation, and ground subpoint computation
- Walker Star and Delta constellation topologies and +Grid ISL construction
- Visibility, elevation angle, and access latency
- Provisioning state, feasibility constraints, cost model, and end-to-end latency (Eqs. 1–6 from the paper)
- All physical constants with provenance, and a code–math reference table

A reader can understand and reimplement the full model from this document alone.

### 2. Algorithms and Complexity Analysis

The [Castor](2.-Castor) and [Pollux](3.-Pollux) pages document the two algorithms with their full pseudocode and complexity analysis — content that was cut from the paper for space:

- **[Castor](2.-Castor):** Per-snapshot provisioning via layered graph search with dominance and bound pruning. Complexity: $O(mn^2B^2)$ dominance comparisons, $O(mnB)$ memory.
- **[Pollux](3.-Pollux):** Cyclic schedule construction via two-pass dynamic programming over the candidate pool. Complexity: $O(NMH)$ time, $O(NM)$ memory.

### 3. Experiments — Including Additional Results Beyond the Paper

The [Experiments](4.-Experiments) page presents the full experimental setup with a literal snapshot trace, all paper experiments with figures and findings, and **supplementary experiments not included in the paper:**

- **Reprovisioning cost sensitivity:** how $\lambda$ controls schedule stability
- **Snapshot granularity sensitivity:** planning resolution vs. inter-snapshot attainment loss
- **AoI and shell selection:** complementary geographic coverage of Star and Delta shells
- **Scalability** *(in progress)*

---

### Additional Pages

| Page | Contents |
|------|----------|
| [Reproducibility](5.-Reproducibility) | Installation, running experiments, output structure |
| [HyperDrive Baseline](6.-HyperDrive-Baseline) | Adapted HyperDrive placement policy, fidelity checks, and interpretation |
