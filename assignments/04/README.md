# A4 — Which graph communities hold up?

[Starter notebook](Assignment_04_Communities_Starter.ipynb) · [Week 9 materials](../../weeks/09/README.md)

A colleague wants to browse a collection of linked Wikipedia articles through communities. Recommend how they could use the groups and identify where the organization may mislead them.

Use the saved article graph from Week 8 and the Week 9 Louvain workflow. Compare two partitions of the **same article IDs** after changing one setting. Start with the supplied resolution change or compare two seeds at the same resolution. Report the adjusted Rand index (ARI) and explain one result from the overlap table. Inspect a stable group and an article whose peers change using article IDs, links and excerpts. If your seed runs agree exactly, report that result and use the supplied resolution comparison to inspect a changed case.

Submit one executed notebook with the graph policy, settings, comparison, inspected cases, and a **150–250-word recommendation**. Allow about **2–3 hours**. Course-grade weighting, deadline, and submission channel will be announced separately.

| Criterion | Points |
|---|---:|
| Explain the article population, edge policy and projection | 20 |
| Compare two controlled runs and interpret ARI and the overlap table | 30 |
| Support the two cases with actual IDs, saved link evidence and text or metadata | 30 |
| Recommend a use for the groups and qualify it with a relevant limitation | 20 |
| **Total** | **100** |

Optional extension for exploration: rerun on reciprocated links at fixed Louvain settings, preserving the node population.
