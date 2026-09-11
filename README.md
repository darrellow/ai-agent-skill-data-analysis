# Data analysis agent skill

Profile a dataset, choose an analytical method, check the result, and communicate the answer. The skill covers descriptive, comparative, inferential, and predictive questions. Its [worked conversion example](examples/checkout-conversion.md) examines a rate shift as the population mix changes.

Place the repository folder in your agent's skill search path, or provide [SKILL.md](SKILL.md) with your data, the decision you need to make, and definitions that affect interpretation.

**Example prompt**

> Which product groups contributed most to the change in repeat orders? Here are the order and customer tables. Account for incomplete follow-up and return a reproducible summary.
