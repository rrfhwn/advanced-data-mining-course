# Assignment 2 — Which retrieval method helps this reader?

[Open the starter](Assignment_02_Retrieval_Starter.ipynb) · [Open in Colab](https://colab.research.google.com/github/rrfhwn/advanced-data-mining-course/blob/main/assignments/02/Assignment_02_Retrieval_Starter.ipynb) once available in the course repository · [Week 7 reference](../../weeks/07/Week_07_Embeddings_Retrieval_Evidence.ipynb)

**Deadline: to be announced.** Submit one executed notebook with responses 1, 2, 3, 4a/4b and 5. Estimated core effort: 2–3 hours, subject to practical completion-time checks. See the [common instructions](../README.md).

## Your task

Repeat Week 7’s small lexical-versus-dense passage-search comparison, using the same 120-document Wikipedia snapshot, prepared MiniLM vectors, query bank and proposed relevance judgments. All loading, indexing, cosine scoring and metric calculations are supplied. The focus is your explanation of which passages help a reader, why the metrics behave as they do, and what the comparison supports.

Both methods search the same first-80-word passages. The core uses the six supplied evaluation queries, five result slots and direct-answer judgments. These queries and labels are familiar classroom evidence; this assignment does not supply an untouched test of new-query performance. You may reuse class code and notes, while explaining your own interpretation.

## Required evidence

1. **Fair comparison:** state the reader’s task, searchable unit and fixed inputs/policy. Predict a possible benefit of learned representations and a possible benefit of exact vocabulary matching.
2. **Metrics:** explain the supplied per-query and mean precision@5 and reciprocal-rank results for all six queries. Give one relevant-slots/5 calculation and one first-relevant-rank calculation. Mean reciprocal rank averages the per-query reciprocal ranks.
3. **Three cases:** inspect the supplied solar-electricity (`e01`), high-speed-rail (`e02`) and inflation (`e03`) results. Write 3–5 sentences per query citing actual document IDs and indexed passage evidence. Include at least one less direct, ambiguous or imperfect result across the cases. A particular method need not win.
4. **One challenge:** before running, predict the effect of also accepting useful background (grade 1). Keep rankings and cutoff fixed, compare the changed metrics, and read the supplied rail background passage. Explain whether the broader criterion fits the reader. The proposed labels may be challenged with a passage-grounded reason applied consistently to both methods.
5. **Recommendation:** write 200–300 words connecting the reader, one metric with its denominator, one inspected case, the policy challenge, an evaluation/corpus limitation and an appropriate next step.

## Assessment guide — 100 points within this assignment

| Evidence | Points |
|---|---:|
| Clear task, shared inputs and fair comparison | 15 |
| Correct explanation of per-query metrics and averages | 25 |
| Three passage-grounded case comparisons | 25 |
| Relevance-policy challenge and its interpretation | 15 |
| Qualified, evidence-based final recommendation | 10 |
| Reproducible notebook and clarity | 10 |

These points describe this assignment’s rubric, not its percentage of the course grade. Core work is sufficient for full credit. Judge conclusions by their evidence; a dense-model victory, high score, new model or optional extension is unnecessary.

## Optional extensions

Try cutoff 3 or 10, using missing-label bounds when needed; inspect another prepared development query pair; or compare short/long text coverage as in Week 7. A hybrid ranker or a different encoder is a larger optional investigation requiring consistent features and judgments. A new model, new corpus, NMF/topic model, projection or graph is not part of the core. The disabled cutoff-ten cell is available as a small first extension.
