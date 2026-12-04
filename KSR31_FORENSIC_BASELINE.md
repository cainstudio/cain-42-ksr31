# KSR-31 Forensic Baseline

**Status:** `AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED`

Reconstructed from the repository, not from prompts. A mission prompt is not evidence that a mission ran.

| Study | Seal | Verdict | Measured finding | Relevance to KSR-31 |
|---|---|---|---|---|
| `KSR-23` Trinity-verified RSI | OMEGA-000001642 | PARTIAL/SUPPORTED tracks | Live Claude campaign + Trinity verification; 18/18 Track 1 supported. | Shows model-assisted loops can be verified, but does not demonstrate repeated meta-improvement. |
| `KSR-24` Unbounded-synthesis RSI | OMEGA-000001647 | SEALED_BASELINE | Sealed unbounded-synthesis baseline. | A capability baseline, not an RSI-compounding result. |
| `KSR-25` Latent-subgoal RSI | OMEGA-000001653 | 7/7 CONFIRMED_DECISION_GRADE | Primary 0.2001 -> 0.3956 (SG); depth-3 0.0969 -> 0.3357; transfer 0.1924 -> 0.3274; SG beats a 2x no-subgoal control on depth-3 by +0.1641 (CI +0.1300..+0.1981). | The strongest validated capability gain in the lineage. It is a subgoal *content* gain, not proof that the loop improves itself. |
| `KSR-25L` Long-horizon memory RSI | OMEGA-000001657 | LONG_HORIZON_PERSISTENCE_PARTIAL | Long-horizon persistence is PARTIAL at 64 worlds/salt, 6 generations. | Memory helps some horizons but does not establish compounding. |
| `KSR-25M` Long-horizon utility retention | OMEGA-000001658 | UTILITY_RETENTION_PARTIAL | Utility retention is PARTIAL at 64 worlds/salt, 6 generations. | Retention is not solved; this is a KSR-31 target. |
| `KSR-28P` Persistent governed-memory RSI | OMEGA-000001661 | PERSISTENT_GOVERNED_MEMORY_RSI_PARTIAL | 76 paired worlds; cumulative depth-3 0.0634 (amnesia) -> 0.1202 (32-item) -> 0.3998 (64-item); the safe quorum's poison defence is +0.0445, below the 0.05 SESOI (H5 UNDERPOWERED). | Capacity, not the search rule, was binding. A direct warning for KSR-31's loop-architecture search. |
| `KSR-29I` In-flight RSI study | — | IN_FLIGHT / NO SEALED RESULT | Freeze + preregistration + pilot exist; confirmatory run was active at KSR-31 freeze. | Read-only; not used as evidence. |
| `KSR-30` Feedback revision vs best-of-N | — | IN_FLIGHT / NO SEALED RESULT | Freeze, generation log, 9 live model calls and revision/best-of-N programs exist; no final sealed report. | Read-only; not used as evidence. |
| `KSR-31-prior` KSR-31 prior partial session | — | PILOT_ONLY / NO SEALED RESULT | Design pilot on 2 non-sealed salts x 4 worlds: FULL-FROZEN +0.1056, FULL-NONREC +0.0064, COMPOSED-BEST_OF_4 -0.0048. | Design screen; the confirmatory study is this record. |

## Reconciliation

- KSR-25's gain is a subgoal-content gain measured against a no-subgoal 2x control; it is not a meta-improvement result.
- KSR-25L and KSR-25M are PARTIAL and must not be merged into KSR-25's confirmed result.
- KSR-28P's capacity result and quorum result are separate: capacity compounded, the poison defence missed its SESOI.
- KSR-29I and KSR-30 had no sealed result at this freeze and are read-only.
- The prior KSR-31 pilot is a design screen on spent salts; it is not confirmatory.
- No result in the lineage counts as an external reproduction (0 attestations).

## 15 RSI squares

- 13 VERIFIED, 1 VERIFIED_UNSEALED, 1 STALE_COUNT.
- SQ07 points at an unsealed historical E93 bundle.
- SQ15 displays a stale study count (registry 555/112 vs snapshot 482/102).
- External reproductions: 0.

## Freeze

The protected starting architecture is `BASELINE_OBJ` / `BASELINE_META` in `cain/ksr31/sim.py`. Every KSR-31 arm starts from that checkpoint or from an explicitly declared architecture; no arm may alter it.

`AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED`
Entity: FIRME AI CORPORATION.
