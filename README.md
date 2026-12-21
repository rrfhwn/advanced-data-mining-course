# Advanced Data Mining

Master-level course of eleven lectures on discovering and critically evaluating patterns in structured, text, and graph data. This follows Neural Architectures and Representation Learning. See the [planned lecture sequence](syllabus/syllabus.md#course-sequence); materials are supplied progressively.

**Start here:** [From Representation Learning to Advanced Data Mining](syllabus/START_HERE_FROM_REPRESENTATIONS_TO_DISCOVERY.md): the course arc and its connection to representations, embeddings, and experimental evaluation.

| Week | Material | Preparation |
|---|---|---|
| 1 | [Data quality and knowledge discovery](weeks/01/Week_01_Data_Quality_Knowledge_Discovery.ipynb) | Read the dataset description; review pandas filtering and grouping. |
| 2 | [Similarity, clustering, and stable patterns](weeks/02/Week_02_Similarity_Clustering_Stable_Patterns.ipynb) | Review Week 1's policy note and the difference between invoice lines and customers. |
| 3 | [Anomalies and review decisions](weeks/03/Week_03_Anomalies_Review_Decisions.ipynb) | Review RFM definitions, representation choices, and the difference between a rare case and a verified error. |
| 4 | [Association rules beyond popularity](weeks/04/Week_04_Association_Rules_Beyond_Popularity.ipynb) | Review observation units and baselines; no earlier notebook outputs are required. |
| 5 | [Rules and fresh evidence](weeks/05/Week_05_Rules_Fresh_Evidence.ipynb) | Review support, confidence, lift, and the difference between selecting a rule and checking it. |
| 6 | [Documents, retrieval, and topics](weeks/06/Week_06_Documents_Retrieval_Topics.ipynb) | Start with the visual matrix example; review feature representations and cosine similarity. |
| 7 | [Embeddings, retrieval, and evidence](weeks/07/Week_07_Embeddings_Retrieval_Evidence.ipynb) | Begin with the illustrated vector/search examples; review passage usefulness and cosine similarity. |
| 8 | [Graphs, links, and importance](weeks/08/Week_08_Graphs_Links_Importance.ipynb) | Begin with graph/direction visuals; review stable article IDs and the difference between text similarity and an observed link. |
| 9 | [Communities and stability](weeks/09/Week_09_Communities_Stability.ipynb) | Review Week 8’s distinction between directed links and undirected connectivity. |

## Local setup

Install [uv](https://docs.astral.sh/uv/getting-started/installation/). Download the complete course folder, then run from its root:

```sh
uv sync --locked
uv run jupyter lab
```

Python 3.12 is used. Choose the environment's Python kernel. Each notebook runs independently, top to bottom, on CPU. Keep `data/` beside `weeks/`. First-time dependency installation needs internet; the core datasets are included.

## Colab setup

Click your session below, connect to a CPU runtime, and choose **Runtime → Run all**. Dependencies install automatically and the dataset is downloaded, verified, and cached by the notebook. No uploads or ZIP extraction are required. If Colab requests a runtime restart after installation, restart and run all again.

- [Open Week 1 in Colab](https://colab.research.google.com/github/rrfhwn/advanced-data-mining-course/blob/main/weeks/01/Week_01_Data_Quality_Knowledge_Discovery.ipynb)
- [Open Week 2 in Colab](https://colab.research.google.com/github/rrfhwn/advanced-data-mining-course/blob/main/weeks/02/Week_02_Similarity_Clustering_Stable_Patterns.ipynb)
- [Open Week 3 in Colab](https://colab.research.google.com/github/rrfhwn/advanced-data-mining-course/blob/main/weeks/03/Week_03_Anomalies_Review_Decisions.ipynb)
- [Open Week 4 in Colab](https://colab.research.google.com/github/rrfhwn/advanced-data-mining-course/blob/main/weeks/04/Week_04_Association_Rules_Beyond_Popularity.ipynb)
- [Open Week 5 in Colab](https://colab.research.google.com/github/rrfhwn/advanced-data-mining-course/blob/main/weeks/05/Week_05_Rules_Fresh_Evidence.ipynb)
- [Open Week 6 in Colab](https://colab.research.google.com/github/rrfhwn/advanced-data-mining-course/blob/main/weeks/06/Week_06_Documents_Retrieval_Topics.ipynb)
- [Open Week 7 in Colab](https://colab.research.google.com/github/rrfhwn/advanced-data-mining-course/blob/main/weeks/07/Week_07_Embeddings_Retrieval_Evidence.ipynb)
- [Open Week 8 in Colab](https://colab.research.google.com/github/rrfhwn/advanced-data-mining-course/blob/main/weeks/08/Week_08_Graphs_Links_Importance.ipynb)
- [Open Week 9 in Colab](https://colab.research.google.com/github/rrfhwn/advanced-data-mining-course/blob/main/weeks/09/Week_09_Communities_Stability.ipynb)

## Study and assessment

Each notebook includes a core classroom path, guided experiments, a short reading path, and optional extensions. Weekly TODOs and reports are formative preparation, not additional graded assignments. The [four assignment packages](assignments/README.md) cover association rules, passage retrieval, anomaly review and graph communities. Deadlines, course-grade weights and submission instructions will be confirmed separately; the overall passing score remains 60%. See the [syllabus](syllabus/syllabus.md).

Weeks 1–6 alternate three 10–15-minute reading-and-reflection windows with independent experiments. Attempt the written checkpoints before opening their self-checks. Choose one route in each practical investigation; the other route is an extension. Weeks 7–8 use independent windows of 15–20 minutes each, including reflection. Weeks 5–8 put visual starters before the main explanations. External resources are optional; the notebook's explanations and experiments are self-contained. Use the separate assignment briefs for assessed requirements; weekly practice remains formative.

The supplied retail data is an attributed adaptation under CC BY 4.0. See [data provenance and limitations](data/README.md). Always distinguish observations from interpretations, and preserve the assumptions used to obtain a result.

Week 6 uses a separate [Wikipedia teaching snapshot](data/WIKIPEDIA_CORPUS.md), attributed to Wikipedia contributors under CC BY-SA 4.0. It loads automatically with a bundled/cache copy, verified download, or identical embedded fallback. Retain document IDs, source links, attribution, and license information when reusing it.

Week 7 adds [prepared retrieval vectors and a query bank](data/WEEK07_RETRIEVAL.md) for the same attributed corpus. The notebook loads everything automatically; the core needs no model installation or weight download. Its proposed relevance judgments and missing-label bounds support a small, inspectable teaching comparison.

Week 8 reuses the corpus’s [saved article links](data/WEEK08_GRAPH.md) for graph construction, centrality and an edge-policy challenge. The same 120 IDs remain present, including isolates created by a filter. All graph work remains formative.
