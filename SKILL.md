---
name: ai-agent-skill-data-analysis
description: Investigate changes in a business rate across periods or segments using compatible denominators, coverage checks, and fixed-mix comparisons.
---

# Investigate a change in rate

Start with the decision the reader needs to make. Define the numerator, eligible denominator, observation window and counting unit. Fix the data cutoff early enough that both periods have the same opportunity for the outcome to occur.

- Reconstruct totals from counts. Show the rate in each period and its change in percentage points. Check [metric comparability](references/metric-comparability.md) if eligibility, exposure, or tracking could differ.
- Choose segments that might explain a population shift, such as acquisition channel or device. For a decomposition, use one mutually exclusive and exhaustive partition, including unknowns. Keep both counts alongside each segment rate.
- When segment proportions move, calculate what the later rate would have been at the earlier mix. Use the [fixed-mix calculation](references/fixed-mix.md) and disclose the reference population.
- State the observed change, the change at fixed mix, and which unresolved data or causal questions affect the decision. Match precision to sample sizes. If the observations came from a sample or experiment, account for the sampling or assignment unit before reporting uncertainty.

The [checkout example](examples/checkout-conversion.md) shows how the pooled rate can fall while both device-level rates rise.
