# Pipeline compilation experiment

This branch is a work in progress, not a complete or production-ready fix.

- Adapts an upstream atomic-add-of-negation workaround by tyr0nsur, which re-landed earlier work attributed to notquiteog. The original upstream history contains the full attribution.
- Selects an existing wave-wide fallback for one particle shader. Its pipeline creates on the tested RTX 5070, but rendering equivalence has not been established.
- Five investigated pipeline records created with this candidate and the experimental `DARNER_EXACT64=1` setting. This setting is not enabled by this branch; it has a documented risk of washed-out reflective surfaces in some scenes. A short user test looked normal, but does not rule out other rendering errors. It has not been established that these five records are identical to all five originally missing records.
- An earlier shader test run had one validator failure that was independently reproduced on the unchanged baseline. A later full run was stopped before completion to free CPU for gameplay. The source-only patch applies to the original base.

No game files, saves, extracted shaders, or screenshots are included.
