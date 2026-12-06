# Week 8 — Saved article-link graph

The [Week 8 notebook](../weeks/08/Week_08_Graphs_Links_Importance.ipynb) reuses the unchanged [Wikipedia teaching snapshot](WIKIPEDIA_CORPUS.md). It requires no new dataset, graph preparation or live article query. The compressed file’s SHA-256 remains `8cd7e9bdcec080488f264832c15dee171729cc52df84b442eb3838ca33932de6`.

## Observation and construction

A node is one of the 120 selected articles, identified by its stable `doc_id`. All nodes are added before edges, including any that become isolated under a policy change. An ordered edge A → B records B in A’s saved `outgoing_doc_ids` list. These lists came from full-article canonical-title link queries at acquisition; they are independent of the retained introduction’s 500-word cap and Week 7’s 80-word indexing policy.

The baseline is a simple, directed, unweighted graph with 1,600 distinct ordered edges and no self-loops. Repeated mentions do not become repeated edges or weights. The constructor checks unique node IDs, unique outgoing targets, known endpoints and the no-self-link policy before insertion. Node titles and selection themes remain inspection/provenance attributes, not edge-generating rules or ground-truth community labels.

The saved baseline has one weak component containing 120 nodes, two strong components (119 nodes and one node), no isolates, and one node with zero outgoing degree. Water supply (`enwiki:684928`) is that destination; incoming links still connect it to the baseline graph.

## Measures and conventions

- **In/out-degree:** distinct incoming/outgoing saved edges, reported as counts.
- **Betweenness:** exact unweighted directed shortest-path centrality; endpoints excluded; normalized over `(n−1)(n−2)` possible ordered endpoint pairs for `n>2`. Unreachable pairs contribute zero. A two-hop witness explains one pair’s contribution, rather than the whole score.
- **PageRank:** uniform personalization/jumps and dangling redistribution, following probability `.85`, equal outgoing edge weights, tolerance `1e-12`, maximum 1,000 iterations. Scores are stationary mass under that declared process. They are separate from observed traffic, query relevance and article quality.
- **Rank comparisons:** same node set and scoring settings; top-ten membership overlap is shared IDs divided by ten. Exact score ties receive the same competition rank. Stable IDs break display/cutoff ties, with the boundary caveat stated.

NetworkX 3.7 supplies the algorithms, with the tested version installed in Colab and recorded in the local lockfile. Constructed tiny graphs and a separate one-step mass example establish the mechanisms before the real graph.

## Policy challenges

The reciprocal route retains an original edge only when its saved reverse also exists. It keeps all nodes and 1,010 directed edges, producing three weak/strong components: a 118-node component plus Data structure (`enwiki:8519`) and Water supply as isolates. The filter asks about mutual referencing; it is not a correction that proves removed one-way links invalid.

The reversal route swaps every ordered edge, retaining 120 nodes and 1,600 edges. It swaps in/out-degree and preserves the declared all-ordered-pair directed betweenness, while PageRank answers a reverse-navigation question and can change. A reversed edge in the experiment is a constructed traversal, not a claim that the source snapshot recorded the reverse link.

## Source limits, attribution and access

**Wikipedia contributors; adapted text distributed under CC BY-SA 4.0.** Source/revision URLs, attribution and license remain attached to every article. See the [corpus guide](WIKIPEDIA_CORPUS.md) and [manifest](wikipedia_manifest.json) for the selection and adaptation. Keep those notices with the data.

The 120-node collection is curated and incomplete. Links outside it are omitted, redirect aliases are not exhaustively resolved, and link queries were not an atomic revision-pinned snapshot. Revision metadata concerns text acquisition and does not pin every saved edge to that text revision. Missing edges therefore leave relationship coverage uncertain. Full-article links may lie outside the retained introduction; a live page may now differ from the saved list.

The notebook verifies a bundled/cache copy or downloads the public corpus automatically. The same bytes are embedded as an offline fallback; a checksum mismatch fails visibly. Students do not upload, scrape or manually extract anything. First-time dependency installation still needs internet. Drawings show a bounded labeled slice, while centralities are calculated on the complete declared graph.
