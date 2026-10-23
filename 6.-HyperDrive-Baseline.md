# HyperDrive Baseline Adaptation

The implemented method is **HyperDrive adapted to Clockwork's snapshot model**. Its function placement policy follows the pinned upstream implementation under nonbinding thermal conditions. It is not a reproduction of the complete HyperDrive platform or its published experimental setting.

**Reference:** Pusztai, Marcelino, and Nastic, *HyperDrive: Scheduling Serverless Functions in the Edge-Cloud-Space 3D Continuum*, SEC 2024.
[Paper](https://arxiv.org/abs/2410.16026) | [Code](https://github.com/polaris-slo-cloud/hyper-drive) | Pinned revision `94d753a`.

## Adaptation Steps

1. **Infrastructure mapping.** Use the same orbital snapshot, compound AI workflow, hardware assignment, capacity shares, and execution profiles as Clockwork. This replaces HyperDrive's edge, cloud, and satellite infrastructure.

2. **Ingress enumeration.** Try every visible satellite as the fixed input source. Each attempt starts with an empty resource usage map.

3. **Candidate selection.** Two modes:
   - `matched`: uses Castor's candidate set (shared search space)
   - `vicinity`: preserves the original geographic selector (first 60 satellites within 2000 km of predecessor's ground subpoint, WGS84 geodesic, catalog order)

4. **Resource filtering.** Filter candidates by hardware compatibility and remaining capacity, matching `ResourcesFitPlugin` semantics.

5. **SLO filtering.** Filter incoming network propagation latency against the full workflow SLO. Each chain edge receives the same limit.

6. **Scoring and commitment.** Network scorer normalizes incoming propagation latency to 0-100. Thermal scores fixed at 100 (nonbinding). Scheduler averages both scores, truncates to integer. Stable descending sort retains catalog order on ties.

7. **Resource reservation.** Reserve the selected component's capacity and advance through the chain. No concurrent scheduler competes.

8. **Egress selection.** Choose the visible egress with minimum final ISL propagation plus ground propagation.

9. **Evaluation.** Evaluate the full plan using Clockwork's common evaluator. Among ingress attempts, return the feasible plan with lowest latency.

## Fidelity Checks

`just test-hyperdrive` compares the adapter with unmodified upstream source files retained in `tests/fixtures/hyperdrive_upstream/`, including their license and SHA256 manifest.

Checks cover:
- Network scoring on fractional milliseconds and multiple incoming sources
- Scheduler averaging and tie order over 100 seeded candidate lists
- Resource comparison semantics
- Geographic selection with radius, ordering, and candidate cap
- Complete mapped component sequences against upstream decisions

These establish decision equivalence for the mapped inputs. They do not establish equivalent results in HyperDrive's original deployment.

## Interpreting a Comparison

Use the name **HyperDrive adapted** and identify the candidate mode. Lower provisioning cost alone is not evidence that Castor improves HyperDrive's own objective, since HyperDrive does not optimize provisioning charges. Describe the comparison as the behavior of its adapted placement policy under Clockwork's service contract.

## Running

```bash
just test-hyperdrive                # fidelity checks
just run pQ_hyperdrive_adapter      # bounded comparison run
```
