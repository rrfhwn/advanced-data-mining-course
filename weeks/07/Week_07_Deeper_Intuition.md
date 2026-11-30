# Week 7 — Deeper intuition and self-checks

This Markdown companion supports expandable sections in GitHub. The [notebook](Week_07_Embeddings_Retrieval_Evidence.ipynb) uses the same compact inline disclosures in Colab, matching Week 4’s self-checks. Optional intuition adds no required tasks; attempt checkpoints before opening their separate self-checks.

## Reading A

<details><summary>Deeper intuition — relationships can stay the same when the coordinates change</summary>

Imagine rotating the entire two-dimensional drawing, including the query and every passage, by a quarter turn. Query (1, 0) becomes (0, 1), and passage (.8, .6) becomes (−.6, .8). Their coordinates have changed, while their lengths, relative angle, and cosine of .8 have stayed the same. The retrieval order based on those cosines therefore stays the same too.

This gives us a concrete reason to interpret the geometry through relationships. The useful information can survive a common rotation even though a particular coordinate now has different values. For a learned text space, reading neighboring passages and evaluating the task is a practical way to investigate those relationships. Giving an isolated coordinate a label such as “energy” would require additional evidence about that coordinate.

**Try mentally:** rotate the orthogonal passage (0, 1) in the same way. It becomes (−1, 0), still at cosine zero to the rotated query (0, 1). Keeping the same transformation for all objects preserves the comparison.

</details>

<details><summary>Deeper intuition — partial alignment across models: Plato’s Key (25 November 2026)</summary>

**Research update, published 25 November 2026:** [Hazy Research’s “Plato’s Key”](https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key) tests whether factual representations can transfer between frozen language models. The authors fit a map using paired factual hidden states: center the vectors, apply a rotation/reflection and one global scale, then restore the recipient’s mean. In their example, mapping a donor’s “France” state into a recipient’s “Germany” position changes its answer from Berlin to Paris.

Across 12 base models and 20 model pairs, median transfer accuracy was 41%, against a 55% within-recipient self-swap reference. These percentages measure successful answer-changing interventions. Our retrieval precision measures passage usefulness; the denominators and tasks differ.

The proposed property is **partly shared representational structure that can be aligned**. Our common-rotation example is an exact geometric identity. Cross-model transfer is an empirical finding requiring a fitted map and held-out testing. For our search, keep queries and passages in the same encoder space unless a cross-model mapping has been validated. Equal vector widths alone supply only compatible shapes.

**Background:** [The Platonic Representation Hypothesis](https://arxiv.org/abs/2405.07987), first submitted **13 May 2024**, develops the broader shared-geometry hypothesis. The 2026 post adds a functional transfer experiment.

</details>

<details><summary>Deeper intuition — how word order can influence a mean-pooled vector</summary>

Follow the computation in its actual order: the encoder first processes token positions in context; pooling happens afterward. Compare “the dog chases the person” with “the person chases the dog.” Position and surrounding words give the encoder information about who acts on whom. The contextual vectors supplied to the average can consequently differ between the two sentences.

An average of a fixed list of vectors stays the same when we reorder that list. Here, changing the input sentence can change the vectors themselves before we average them. That is the mechanism through which an order-sensitive encoder can supply a sentence-level distinction to a simple pooling operation. How reliably a particular model preserves that distinction is an empirical question we can test with paired examples.

Padding has a different role. It is added to make a processing batch rectangular, and the mask excludes it from the passage average. Imagine batching one short passage beside a much longer one: the short passage receives more padding positions, but its meaning should remain connected to its actual tokens. Masked averaging keeps this part of the calculation tied to those included positions.

</details>

<details><summary>Deeper intuition — temperature and the alternatives in contrastive learning</summary>

Suppose the designated positive has similarity .8 and two alternatives have similarities .7 and .1. At temperature τ=1, the positive's relative weight is approximately .416. At τ=.1, it is approximately .731. You can calculate these by dividing `exp(.8/τ)` by the sum of the three exponentials. The smaller temperature makes the same score differences more pronounced in the weighting.

The .7 alternative matters because it is close to the designated positive. Training must improve their relative separation to give the desired pair a much stronger weight. This illustrates why a plausible alternative can provide a useful learning challenge. Its label needs care: a passage that genuinely answers the query could also deserve a positive relationship, so the quality of training examples affects the geometry being encouraged.

**Interpretation boundary:** these relative weights depend on the chosen alternatives and temperature. Adding another close candidate changes the denominator even when the original positive's cosine stays .8. This training calculation explains a learning signal; the classroom retrieval evaluation will connect passages to a separately declared usefulness criterion.

</details>

<details><summary>Self-check after your attempt</summary>

Tokenize the passage; compute contextual position vectors; pool included positions; normalize the pooled vector. The mean is (1, 1), with length √2, so its normalized form is approximately (.707, .707). Paired training adjusts encoder parameters to organize relationships across examples. TF–IDF derives interpretable vocabulary weights from the indexed collection's document frequencies. Each supplies a different basis for the retrieval comparison.

</details>

## Reading B

<details><summary>Deeper intuition — what normalization removes from the comparison</summary>

Take query (1, 0) and two passage vectors (.8, .6) and (8, 6). The passages point in the same direction, but the second has ten times the length. Their raw dot products with the query are .8 and 8. Dividing each passage by its length gives (.8, .6) in both cases, so both cosines are .8. Normalization makes this comparison depend on direction while removing a uniform length multiplier.

The operation can be useful when vector magnitude varies for reasons outside the similarity question. Its suitability still depends on the representation and task. In our experiment, both pipelines explicitly produce unit vectors, so the matrix–vector dot product implements the declared cosine comparison.

For unit vectors a and b, squared Euclidean distance is `||a−b||² = 2−2(a·b)`. This follows by expanding the square and using `||a||² = ||b||² = 1`. A larger cosine then corresponds to a smaller Euclidean distance on that unit sphere. This connection helps you interpret familiar distance intuition under a precisely stated normalization policy.

</details>

<details><summary>Deeper intuition — why encoding the collection once is useful</summary>

Imagine our 120 passages being searched with 20 queries. The separate-encoding design prepares 120 passage vectors and 20 query vectors. It then makes 2,400 relatively small vector comparisons. The passage vectors remain available for another query as long as the model, input policy, and texts stay fixed.

Another possible design processes each query together with each candidate passage through a model. That design would have 2,400 query–passage inputs in this example. Joint processing can make each representation depend on the specific pair, while the separate design supports reuse of passage vectors. These counts describe the work being organized; actual runtime also depends on sequence lengths, batching, hardware, and the particular models.

Our prepared artifacts make the reusable design especially visible. Opening the notebook loads a fixed passage matrix; choosing a query selects the matching query vector; multiplying and sorting yields a list to inspect. A changed model or text policy requires a matching new matrix. This is also why recording provenance and keeping IDs aligned is part of explaining the retrieval system.

</details>

<details><summary>Deeper intuition — text boundaries change which evidence can be found</summary>

Suppose an article introduces electricity generally and explains a storage mechanism in a later paragraph. An 80-word view may end before that explanation, leaving both of our main pipelines with only the general introduction. A longer lexical view can include the later paragraph. Whether the longer dense view includes it depends on the tokenizer's 256-token boundary. The decoded prefix supplied by the notebook lets you inspect that boundary directly.

Dividing the article into passages offers another route: a later paragraph can become its own searchable object. We would then have to define what a result means. A top-five list could contain five passages from the same article, or we could combine passage results into distinct article results. Those policies offer different amounts of source diversity and require matching relevance judgments.

**Question to carry forward:** is the reader selecting a helpful passage or a helpful article? Answering this fixes the evaluation unit. We can then preserve parent article IDs, identify each passage, and choose how repeated results count. This is the same data-mining habit used when distinguishing invoice lines from customers: the observation unit shapes the claim.

</details>

<details><summary>Deeper intuition — newer embedding options and how to choose (checked 30 November 2026)</summary>

An encoder choice fixes what inputs we can represent and how we must prepare them. A multilingual collection needs suitable language coverage; an image archive needs an image-capable representation; long documents need an explicit coverage policy. Start by naming the reader’s task, then choose candidates whose model cards describe the required inputs and retrieval use.

Use the [Hugging Face MTEB leaderboard](https://huggingface.co/spaces/mteb/leaderboard) to discover candidates. MTEB benchmarks evaluate embedding models across several tasks. Open a relevant benchmark and inspect its tasks, languages, modalities, and evaluation protocol before comparing scores. A broad average combines different kinds of work; our passage-search question needs retrieval evidence. Record the benchmark, model revision, and lookup date because results and available models change. The table below is a set of examples checked on **30 November 2026**, with no claimed current ranking.

| Candidate and primary reference | What it makes possible | What to inspect before a comparison |
|---|---|---|
| [Qwen3-Embedding-0.6B](https://huggingface.co/Qwen/Qwen3-Embedding-0.6B) | Multilingual, instruction-aware text embeddings with a 32K-token context window; part of a family with larger models. | Query instructions, input length, output dimension, and CPU/memory cost. The 0.6B model uses Apache 2.0. |
| [EmbeddingGemma-300m](https://huggingface.co/google/embeddinggemma-300m) | A compact multilingual text encoder aimed at on-device use, with a 2,048-token input limit and selectable embedding sizes. | Task-specific input formatting, the chosen vector width, and Gemma license/access conditions. |
| [BGE-M3](https://huggingface.co/BAAI/bge-m3) | Multilingual inputs up to 8,192 tokens, with dense, sparse, and multi-vector retrieval outputs. | Which output and scoring method we are evaluating. Its dense-vector cosine experiment is one particular configuration. |
| [Mistral Multimodal Embed / Clipstral](https://mistral.ai/news/mistral-multimodal-embed/) | Text, images, and video represented in a shared 1,024-dimensional space; Apache 2.0 open weights. | Modality-specific preprocessing, retrieval direction, compute cost, and evidence on the actual collection. |

**New release — 30 November 2026:** Mistral’s announcement introduces Multimodal Embed, also called Clipstral, with approximately 1.2 billion parameters. Its [official lifecycle record](https://legal.mistral.ai/ai-governance/models/mistral-mutlimodal-embed/) confirms that release date. A useful extension of our task would be to encode photographs or video clips of energy-storage equipment and search them with a text query. Joint training places the different input types in a space intended for these cross-modal comparisons. We would then inspect the returned media and define what counts as a useful image or clip.

The announcement reports image/video retrieval and classification benchmarks. Treat those as manufacturer-reported results under the stated protocol, and evaluate a text-only replacement on our own passage task. Parameter count describes model size; retrieval quality also depends on training, input policy, and the information need.

**A manageable next experiment:** choose one suitable text encoder, re-encode both passages and queries, and retain our IDs, shared passage strings, query split, and relevance policy. Compare per-query evidence and cost alongside the same metrics. This is optional future work: the prepared MiniLM features keep today’s notebook independent of model downloads, accounts, API keys, and accelerator availability.

</details>

<details><summary>Self-check after your attempt</summary>

Hold fixed document membership/IDs, passage strings, query wording, and cutoff; also preserve alignment and the declared relevance policy. A zero lexical query has no retained feature overlap under that vocabulary. The dense encoder can map token pieces to a vector, allowing a nearest-neighbor ranking even when the query lacks useful meaning for this task. The full-view experiment compares pipelines with different effective text coverage, including dense truncation, so it needs that qualification.

</details>

## Reading C

<details><summary>Deeper intuition — what a judgment pool covers</summary>

Imagine method A returns passages [a, b] and method B returns [b, c]. Their union is [a, b, c], so judging the pool requires three query–passage judgments. Passage b keeps the same judgment whichever method returns it. The pool gives us common evidence for comparing both original lists.

Now a third method returns [d, a]. We already have a judgment for a, while d introduces a new evidence requirement. The earlier pool was built from particular candidate generators and cutoffs. A wider pool can increase coverage, and retaining an explicit unknown state makes the remaining gaps visible.

Our top-five pool follows this logic across six queries. Its 47 pairs reflect overlaps between the two methods' lists. It supports complete judgments for their frozen top-five comparison. Expanding the cutoff or changing the index can expose pairs outside that pool. Before interpreting a new aggregate, check which returned passages have actually been judged under the stated need.

</details>

<details><summary>Deeper intuition — two rankings can serve different readers</summary>

Consider two fully judged rankings under the direct-answer policy. Ranking A has grades [2, 0, 0, 0, 0]; ranking B has [0, 2, 2, 2, 2]. A has P@5=.2 and RR@5=1. B has P@5=.8 and RR@5=.5. One list provides a direct answer immediately, while the other offers four direct answers after an initial miss.

A reader seeking one quick definition may value the first result especially highly. A reader assembling several useful sources may care more about the set within their reading budget. The metrics make these aspects of the experience explicit, allowing the task description to guide which evidence receives emphasis.

**Try mentally:** swap B's first and fifth passages. P@5 stays .8 because four passages still qualify; RR@5 rises to 1. Conversely, moving A's only direct answer to position five leaves P@5=.2 and lowers RR@5 to .2. These controlled changes isolate which part of the ranking each measure responds to.

</details>

<details><summary>Deeper intuition — completing labels and generalizing to new queries are different questions</summary>

Hold a five-position ranking fixed with grades [2, unknown, 0, 1, unknown]. Under direct-only relevance, there is one known hit and two possible additional hits. Assigning both unknowns grade 0 gives P@5=.2; assigning both grade 2 gives P@5=.6. Every completion lies within those endpoints. These bounds summarize what the currently missing judgments could change in this particular list.

Once somebody judges the two unknown passages, that label-completion interval can collapse to a single number. We would still have a separate question: how useful is the system for other needs? Answering it requires suitable new queries, their relevance evidence, and an explanation of how those queries relate to intended users. A fully judged example can remain a very narrow example.

The practical next action depends on the question. If a decision about this fixed query depends on unknown labels, read and judge those passages. If the claim concerns future users, design additional evaluation needs and preserve an appropriate separation from configuration choices. Distinguishing the two helps direct effort toward the evidence that could actually change the recommendation.

</details>

<details><summary>Self-check after your attempt</summary>

The complete ranking has P@5=.4 and RR@5=.5. The incomplete ranking has precision [.2, .4] and RR [.5, 1]. Unjudged indicates missing evidence; grade 0 records an actual judgment under the declared criterion. A larger cutoff may expose that missing evidence even when both systems had fully judged top-five results.

</details>
