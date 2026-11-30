# Week 7 — Prepared retrieval artifacts

The [Week 7 notebook](../weeks/07/Week_07_Embeddings_Retrieval_Evidence.ipynb) loads a single verified `week07_retrieval_bundle.zip` automatically. The bundle contains the attributed Wikipedia snapshot, real cached document/query vectors, an embedding manifest, query plan, and proposed relevance judgments. Students use the supplied vectors on CPU; model installation, model-weight downloads, API keys, manual uploads, and archive extraction are unnecessary for the core. First-time notebook dependency installation still needs internet.

## Source and representation

The 120 article introductions are exactly the [Week 6 corpus](WIKIPEDIA_CORPUS.md), attributed to **Wikipedia contributors** under CC BY-SA 4.0, retaining each source/revision URL, attribution and license. Its gzip SHA-256 is `8cd7e9bdcec080488f264832c15dee171729cc52df84b442eb3838ca33932de6`. Keep these notices with the corpus and its adaptations. The bundle redistributes no model weights.

The encoder is [sentence-transformers/all-MiniLM-L6-v2](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2/blob/1110a243fdf4706b3f48f1d95db1a4f5529b4d41/README.md), revision `1110a243fdf4706b3f48f1d95db1a4f5529b4d41`; its model source is Apache-2.0. Genuine vectors were computed using the documented Sentence Transformers library on CPU, with attention-mask-aware mean pooling and L2 normalization. The prepared arrays are float32 with 384 columns. The model uses empty query/document prefixes; the same unprompted encoder serves both roles here. This is a compact general-purpose English sentence/passage model, whose suitability for these retrieval needs is evaluated through examples.

| View | Input to each pipeline | Interpretation |
|---|---|---|
| `short` | First 80 whitespace-separated words of each supplied introduction, or the entire text if shorter | Both pipelines see identical passage strings. Every input fits within the encoder's 256 model-token limit; maximum observed length is 140 including special tokens. |
| `full` | Entire supplied introduction, already capped at 500 words by the corpus | Lexical indexing sees all retained words; dense encoding automatically keeps at most 256 model tokens. 103 inputs exceed this limit, so this is a pipeline-coverage comparison. |

Titles and selection themes are display/provenance metadata and are not appended as features. The lexical baseline uses lowercase word TF–IDF, English stop words, `min_df=1`, at most 4,000 features, smoothed IDF and L2-normalized rows. Fit its weights on the searchable passages, then transform queries with the same vectorizer.

## Files and alignment

- `week07_embeddings.npz`: stable `doc_ids`, `query_ids`, normalized `short` and `full` document matrices (120 × 384), and `queries` (20 × 384). Load with `allow_pickle=False`.
- [week07_embedding_manifest.json](week07_embedding_manifest.json): exact model revision, source/query/vector hashes, row order, per-input text hashes, pretruncation token lengths, preparation packages, pooling and normalization.
- [week07_queries.json](week07_queries.json): 14 development queries and six separately designated teaching evaluation queries, with query IDs and information needs.
- [week07_judgments.json](week07_judgments.json): 47 query–document grades and passage-grounded rationales, plus criteria, missing-label policy and limitations.

The bundle combines these files with the unchanged corpus gzip. The notebook pins its outer SHA-256 and every member's hash, checks IDs and input texts against the cached vectors, and verifies vector shape/normalization before scoring. A download or cache mismatch fails visibly. When an asset download is unavailable, the identical embedded bundle is used and cached automatically.

## Relevance and evaluation scope

The query needs were fixed before inspecting their rankings. For each evaluation query, the teaching judgment pool is the union of both methods' top-five results on the shared short view. Grade 2 is a direct introductory answer; grade 1 provides specific useful background or contrast; grade 0 records insufficient useful evidence for the stated need. Read the exact indexed passage and rationale when interpreting a grade. These are preparation-authored judgment proposals for review, with one interpretation per pair, rather than independent expert consensus.

The same query-specific labels apply to both methods. An absent pair remains **unjudged**. At a larger cutoff or under a changed representation, further judged evidence may be needed. The notebook reports fixed-slot precision and reciprocal-rank bounds when returned candidates are unjudged. The pool does not support an exhaustive collection-wide recall claim. All six queries, outputs and labels become exposed classroom evidence; a later untouched test requires a separate design.

The query bank is deliberately finite so the notebook runs independently of an encoder service. Choose a prepared query ID for the core. A genuinely new string requires a new vector from the same encoder and policy. Changing a displayed query while retaining its old cached vector is rejected by the runtime text-hash check.

For the coverage route, the manifest also supplies decoded dense input prefixes. These show the model's retained token sequence after its cap, with special tokens removed for display. Tokenizer normalization can change case, punctuation spacing and word rendering; the original attributed introduction remains preserved separately. Compare this visible prefix with the full retained passage when explaining a coverage change.

## Reuse limits

Curated English topic coverage, short encyclopedia passages, limited query variety and subjective relevance judgments bound the conclusions. Both representation choices and the relevance criterion can change which result is useful. A numerical cosine is a representation-specific similarity, and a nearest list requires passage inspection. Later graph work can reuse article IDs and source metadata; observed article links and vector similarities represent different relationships.
