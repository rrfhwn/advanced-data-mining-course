# Assignment 1 — Which rules deserve further investigation?

[Open the starter](Assignment_01_Rules_Starter.ipynb) · [Open in Colab](https://colab.research.google.com/github/rrfhwn/advanced-data-mining-course/blob/main/assignments/01/Assignment_01_Rules_Starter.ipynb) once available in the course repository · [Week 5 reference](../../weeks/05/Week_05_Rules_Fresh_Evidence.ipynb)

**Deadline: to be announced.** Submit one executed notebook with six short response sections. Estimated core effort: 2–3 hours, subject to practical completion-time checks. See the [common instructions](../README.md) for submission and assessment conventions.

## Your task

Use the same retail extract and working calculations as Week 5 to explain whether three co-purchase rules deserve further investigation. Leave the defaults in place for the easiest path. Data acquisition, basket construction, rule mining, tables, plots, source inspection, and the concentration check are supplied. You are assessed on understanding and interpreting that evidence, with no requirement to implement a new algorithm.

The comparison is retrospective: this extract and both calendar periods were explored in class. Treat later-period recurrence as evidence within that familiar extract, with recurring customers and sampling limits explicitly acknowledged.

## Required evidence

1. **Setup:** explain the invoice basket, included positive purchases, date split, and why invoices containing no selected catalog product remain in the denominator. Name one sampling or scope limitation.
2. **Three rules:** keep the default discovery-lift shortlist or choose the familiar confidence route before inspecting later scores. Explain each rule and write a prediction. Keep exactly those pairs for the comparison; the freeze record documents identity, not a verified decision timestamp.
3. **Comparison:** explain all three rules using earlier/later joint and antecedent counts, consequent prevalence and lift. Show why confidence needs its baseline comparison. Retain weakened or undefined results and explain what their counts permit.
4. **Source evidence:** inspect the supplied matching invoice and A-without-B invoice for the first rule, where available. Cite actual IDs/products and explain what those observations support. Explain why reversing the rule can change confidence.
5. **One challenge:** use the supplied largest-customer concentration check for that rule. Report the joint-invoice share, all removed invoices, changed counts and lift, then explain how the changed population affects your recommendation.
6. **Recommendation:** write 200–300 words connecting the strongest evidence, an inspected invoice, the challenge, one limitation and a reasonable next investigation. A recommendation to wait or gather more information can be strong work.

## Assessment guide — 100 points within this assignment

| Evidence | Points |
|---|---:|
| Clear setup, units and denominator choices | 15 |
| Three-rule comparison and correct interpretation of counts/confidence/lift | 35 |
| Source-grounded invoice interpretation | 15 |
| Concentration check and qualified conclusion | 15 |
| Evidence-based final recommendation | 10 |
| Reproducible notebook and clear presentation | 10 |

These points describe this assignment’s rubric, not its percentage of the course grade. Avoid counting the same error twice. No positive association finding, particular winning rule, or optional extension is required for full credit.

## Optional extensions

Compare discovery rankings by confidence and lift; try Week 5’s evidence-volume check; or investigate the reverse rule more deeply. Preserve the core comparison and label additional work. The starter has an optional, disabled shortlist-comparison cell. All required calculations already run without enabling it.
