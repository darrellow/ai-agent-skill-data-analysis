# Compare periods at a fixed mix

For each segment, compute its share of the earlier denominator and its rate in each period. Multiply each later segment rate by its earlier share and sum the products. This gives a later rate standardized to the earlier mix.

Split the observed change into two additive quantities on the percentage-point scale.

| Quantity | Calculation |
| --- | --- |
| Within-segment component | Standardized later rate minus observed earlier rate |
| Mix component | Observed later rate minus standardized later rate |

Use full precision through the decomposition. A positive within-segment result can coexist with a negative overall result when more observations move into a segment with a lower rate.

A segment with positive reference weight and no later observations has no estimable later rate. Identify the missing support. If an analysis is restricted to segments present in both periods, recompute both periods on that subset and disclose how much of each population it covers. The decomposition depends on the chosen reference weights and gives a descriptive accounting.
