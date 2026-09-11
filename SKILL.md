---
name: ai-agent-skill-data-analysis
description: Analyze tabular or event data to answer a decision question, from data profiling and exploration through comparisons, inference, or prediction and a reproducible handoff.
---

# Data analysis

Define the question, decision, observation unit, population, measure, and time horizon. Identify which comparisons the available data can support. Keep the source data intact and record the transformations, filters, and assumptions that create the analysis population.

## Inspect the evidence

Read the schema and a few representative records before aggregating. Profile key uniqueness, types and units, date coverage, and missingness by source and period. Check whether a join, filter, or deduplication changed the row count or unit. Investigate extreme values against the collection process. Record any exclusion that materially changes the answer.

## Select the method

| Question | Method and checks |
| --- | --- |
| What happened? | Summarize counts and relevant quantiles or rates. Show absolute magnitudes, time coverage, and variation. Weight group rates by exposure when estimating an overall rate. |
| What changed? | Use comparable cohorts and observation windows. Compare absolute and relative change where each aids interpretation. For conversion or retention shifts, use the [rate-change guide](references/investigate-a-rate-change.md). |
| How are variables related? | Plot the relationship at the observation unit. Check for subgroup structure, time trends, and influential observations. Describe plausible selection or measurement effects. |
| Did an intervention have an effect? | Inspect assignment, exposure and follow-up. For randomized comparisons, analyze with the assignment unit in mind. For observational comparisons, state the assumptions needed for a causal interpretation and what the design can establish. |
| How well can an outcome be predicted? | Define what is available at prediction time, establish a simple baseline, and hold out observations in a way that reflects deployment. Keep future periods or repeated entities from leaking across the split when that would overstate performance. |

## Check and communicate

Recompute an important total independently. Check whether alternate defensible definitions, missing-data treatment, or influential groups change the decision. Report sample sizes, units and uncertainty appropriate to the design. Deliver the answer with the relevant table or chart and enough query or notebook detail to reproduce it.

**Example request**

> Using these support tickets, estimate how much resolution time changed after the queue redesign. Account for open tickets and show how the answer depends on the issue mix.
