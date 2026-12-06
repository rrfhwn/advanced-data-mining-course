# Week 8 — Deeper intuition and self-checks

Optional explanations from the [notebook](Week_08_Graphs_Links_Importance.ipynb), using compact inline disclosures. Attempt checkpoints before opening their self-checks.

## Reading A

<details><summary>Deeper intuition — what does a link in a personal wiki mean?</summary>

In Obsidian’s Graph view, a note is a node and a saved internal link connects two notes. If a note on PageRank links to a note on random walks, you can inspect the immediate neighborhood in the local graph and follow the link back to the sentence that gives it context. [Obsidian Graph view](https://obsidian.md/help/plugins/graph)

Karpathy’s LLM Wiki proposal from April 2026 describes three layers: preserved source files, a linked wiki of model-maintained summaries and concept or entity pages, and a schema that tells the model how to maintain the wiki. A graph of that wiki could contain both source-document nodes and concept-note nodes. The schema describes how to build and maintain the wiki. [Karpathy’s LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)

For our graph exercise, imagine adding a provenance and review policy to that design:

| Link type | What the edge records |
|---|---|
| Source citation | A wiki note points to the specific source or passage it draws on. The citation gives a reader somewhere to check the claim. |
| Human-authored or reviewed link | A person added the link or checked the proposed relationship against the source. Record what they checked, such as whether the link is useful for navigation or whether the source supports a claim. |
| LLM-suggested cross-reference | A model proposed that two notes belong together. Keep the inputs and generation settings so suggestions can be regenerated when the wiki changes. Preserve any human review separately because a new run may produce different suggestions. |
| Embedding neighbor | Two notes ranked close under the chosen model and neighbor cutoff. This view can be rebuilt from the note versions and settings, just as Week 7 ranked passages through their vectors. |

A link can have both a type and a review status. For example, an LLM can propose a source citation and a human can then check it. Recording both lets you trace the proposal and the evidence for accepting it.

**Discuss:** If I wrote a link myself, an LLM suggested it, or embedding similarity generated it, what would each edge tell me? Which links would you include when looking for the best-supported note, and which would you include when exploring related ideas? How might that choice change the highest-ranked note?

</details>

<details><summary>Deeper intuition — an adjacency table preserves the arrow</summary>

Place the same ordered node IDs along the rows and columns of a square table. Entry (A, B) is one when A points to B, otherwise zero. A row describes outgoing targets; a column describes incoming sources. The transpose exchanges those roles. For an undirected graph, the table is symmetric because the relationship has the same interpretation in both directions.

This is another representation of the same graph. A drawing makes small patterns visible; an edge list makes individual observations easy to inspect; an adjacency table makes direction and matrix operations explicit. Keep the node ordering alongside the matrix, just as we kept document IDs alongside embeddings.

</details>

<details><summary>Deeper intuition — repeated rows and weighted relationships</summary>

Imagine a table with A → B written three times and A → C once. It could describe four message events, or one copied link observation repeated accidentally. A simple graph gives A two outgoing targets in either case. A message-count graph could give the first edge strength three and the second strength one. Both constructions can be appropriate for a clearly stated observation process.

The counting decision changes a random walker’s transition probabilities if weights are used. With equal edge weights the walker chooses B or C with probability one half. With event-count strengths three and one, the corresponding probabilities are three quarters and one quarter. Establish what repetition means before choosing that interpretation.

</details>

<details><summary>Deeper intuition — a destination is different from an isolate</summary>

In A → B → C, C has zero outgoing degree but one incoming link. Starting at A, a reader can reach C. An isolated Z has neither kind of connection. A drawing that places C and Z at the same distance from the center can hide this difference; the edge list and degree table reveal it directly.

A weak component groups A, B and C together. Their strongly connected components are singletons because the arrows do not provide return routes. Z is its own weak and strong component. A singleton strong component can thus describe an isolated node or a node connected one way to other articles.

</details>

<details><summary>Self-check — open after writing</summary>

B has in-degree one and out-degree one. There are two weak components, {A,B,C} and {Z}, and four strong components. Retaining Z preserves the declared population and its missing observed connections. Our article arrow records a saved full-article link to a selected canonical target; interpretation remains limited by the collection and acquisition policy.

</details>

## Reading B

<details><summary>Deeper intuition — an inspected route is one contribution</summary>

A route through X helps explain the mechanism, while the full score combines many endpoint pairs. Our witness helper finds a two-edge shortest route source → X → target and counts every possible intermediate on an equally short route. It reports X’s fraction for that one pair. This connects an inspected example to the score’s definition without claiming that one example accounts for the complete ranking.

If source already points directly to target, the two-edge route through X is longer and contributes nothing for that pair. The helper excludes those cases. A different pair can still contribute, which is why the library calculates the graph-wide measure before we inspect a small witness.

</details>

<details><summary>Deeper intuition — where destination mass goes</summary>

Consider three nodes A → B and C, with B and C having no outgoing links. At α=.8, start with one third mass per node. Uniform jumps give each node .2/3. The following mass from B and C totals .8 × 2/3 and is redistributed equally, adding .8 × 2/9 to each. A additionally sends .8/3 to B. The new masses are approximately .2444, .5111, .2444 and sum to one.

Keeping C as a node matters: it participates in uniform redistribution even though it has no saved edge. Removing it changes the population and the process. Our core keeps every selected article and uses the same uniform redistribution policy across compared graphs.

</details>

<details><summary>Deeper intuition — changing outgoing choices redistributes mass</summary>

If a source with fixed current mass points only to B, its following contribution goes entirely to B. Add an edge to C and that one-step contribution splits between them. Across repeated updates the source’s own mass can also change. This explains why adding a link can affect articles beyond its two endpoints.

Uniform PageRank has no query input. To choose a passage for “storing electricity,” we still need the text-based retrieval and reader criterion from Week 7. A highly visited structural hub can be a useful navigation candidate while leaving a specific information need unresolved.

</details>

<details><summary>Self-check — open after writing</summary>

Use in-degree for incoming-reference count, betweenness for shortest-route position, and PageRank for the declared random-browsing process. Each link receives .16 from that source in the example, with .05 uniform-jump mass per node. Sources carry different browsing mass and divide it across different numbers of exits, so equal incoming counts can yield different PageRank scores.

</details>

## Reading C

<details><summary>Deeper intuition — an edge filter can create an apparent boundary</summary>

Imagine two groups connected by one arrow. A mutual-link filter removes that arrow unless the reverse is also present. The graph now contains separate weak components even though the saved baseline connected the groups in one direction. The separation is a consequence of a rule applied to the observed links.

A later community analysis must account for such choices before assigning meaning to groups. In this lesson we first inspect component membership and removed edges. The question is whether the relationship definition serves the intended investigation, with the original observations preserved for comparison.

</details>

<details><summary>Deeper intuition — ties and cutoffs</summary>

Suppose the tenth and eleventh articles each have incoming degree five. Displaying one first by stable ID makes the output reproducible, but their degree evidence remains tied. An edge change that exchanges their positions can alter top-ten membership without creating a substantial distinction in the measure.

Our table uses equal competition ranks for exactly equal scores and a deterministic ID tie-break only for display. Inspect scores near the boundary and qualify a membership claim when ties or small gaps matter. You can show a larger neighborhood of ranks as an optional check while retaining the original top-ten definition.

</details>

<details><summary>Deeper intuition — weights require a movement rule</summary>

The same attribute name `weight` can mean interaction count, travel cost or similarity strength in different datasets. For PageRank, a nonnegative strength can determine the proportions sent across outgoing edges. For shortest paths, a cost determines what is minimized. A graph change that introduces weights therefore needs a stated rule for each algorithm.

In the core every link has equal strength and one-step length, so we pass `weight=None` explicitly. A meaningful extension could add a documented event-count weight from another dataset. Inventing a weight from title length would change the experiment without supplying evidence about stronger article relationships.

</details>

<details><summary>Self-check — open after writing</summary>

Reversal swaps in/out-degree and preserves the all-ordered-pairs directed betweenness used here. Reciprocal filtering can create isolates while retaining every node. Overlap .7 means seven of the ten IDs are shared; it does not describe their order or establish correctness. Interpret each consequence through the changed relationship definition.

</details>
