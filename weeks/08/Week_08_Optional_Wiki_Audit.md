# Optional case study — Which links would you trust in a personal wiki?

**Allow 25–35 minutes.** Use the tables below and work by hand. You can try this after the Week 8 core or independently. The graph and source excerpts are constructed for teaching. They do not describe an actual building or its energy use.

You maintain a small wiki for a campus facilities team. A teammate asks which note to open first before deciding whether shifting some electricity use away from a peak period reduced demand. An LLM drafts notes and suggests links. A human reviewer has time to inspect three links this week. Your job is to decide what those checks should accomplish.

## One wiki, several graphs

Let the nodes be notes and archived source documents. Use outgoing arrows for relationships the wiki stores. A single graph view may show citations, editorial cross-references, and suggestions from vector search together. Each arrow can help with navigation. To use it as evidence, ask what relationship the arrow claims and what someone actually checked. [Obsidian Graph view](https://obsidian.md/help/plugins/graph)

Karpathy’s LLM Wiki proposal distinguishes preserved source materials, a model-maintained wiki of linked Markdown pages, and a schema that guides maintenance. For this exercise, extend that design by recording a review decision against the specific claim, link, and source version. Model-generated notes and similarity edges can be regenerated. Preserve human review as its own record so a rebuild cannot silently transfer approval to a rewritten claim. [Karpathy’s LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)

### Notes and source excerpts

| Node | Text available to the reviewer |
|---|---|
| A · Meter coverage | “The meter covered the library and gym.” |
| B · Pilot result | “The shift reduced peak demand by 20%.” The note also says the pilot ran on Tuesday and Thursday. |
| C · Pilot limitations | “The pilot ran on Tuesday and Thursday. The peak-demand baseline is missing.” |
| D · Tariff context | “The tariff lists a peak period from 16:00 to 19:00. The meter covered the library and gym.” |
| S1 · Meter log | “The meter covered the library and gym. Peak-demand readings before the pilot were unavailable.” |
| S2 · Operations log | “The schedule change was tried on Tuesday and Thursday.” |
| S3 · Tariff notice | “The tariff lists a peak period from 16:00 to 19:00. The peak-period unit price is 20% above the off-peak price.” |

### Saved arrows

An existing check applies to the claim named in the final column. The date and version of that check are assumed to match this frozen teaching snapshot.

| ID | Arrow | Relationship | Review state and scope |
|---|---|---|---|
| E1 | A → S1 | Source citation | Checked against the meter coverage claim |
| E2 | B → S3 | Model-proposed citation | Pending. Claims S3 supports a 20% fall in peak demand |
| E3 | B → S2 | Model-proposed citation | Pending. Claims S2 supports the days of the pilot |
| E4 | B → C | Model-suggested cross-reference | Pending. Suggested as a useful link to limitations |
| E5 | B → D | Embedding neighbor | Pending. Both notes discuss peak electricity use |
| E6 | C → S2 | Source citation | Checked against the days of the pilot |
| E7 | C → S1 | Source citation | Checked against the missing baseline claim |
| E8 | D → S3 | Source citation | Pending. Claims S3 supports the peak-period hours |
| E9 | D → S1 | Source citation | Pending. Claims S1 supports the meter coverage claim |

## Review exactly three links

1. **Compare two rankings before reviewing.** Rank A–D by outgoing degree in the full saved graph. Then count only citations checked against the named claim and rank again. Keep ties visible. Explain which graph is suited to exploring related material and which can help locate checked evidence. Ask whether either score by itself settles the team’s question about the pilot.
2. **Choose exactly three pending IDs.** Use the link table to choose before consulting the three source excerpts in detail. Write one sentence about what you hope to resolve with each check. You could prioritize a consequential numerical claim, a link likely to change the ranking, or the usefulness of a navigation link. Give a reason tied to the team’s task.
3. **Record each decision.** For a citation, classify the named claim as supported, unsupported by this source, or unresolved from the excerpt. For a navigation link, assess whether the destination helps a reader find relevant context. A navigation check has its own purpose and contributes no checked citation to the evidence graph. Cite the exact words you used. Leave the remaining pending links pending.
4. **Update the graph and your recommendation.** Recalculate the checked-citation degree using only your three decisions and the existing checks. Explain one rank change or tie, or why the ordering stayed stable. Recommend a note to open first and state what additional evidence the team would need to estimate the pilot’s effect.

Use one row per reviewed link.

| Link ID | Claim or navigation purpose | Source words or destination evidence | Decision | Effect on the graph or recommendation |
|---|---|---|---|---|
| | | | | |
| | | | | |
| | | | | |

**One design decision.** Imagine rebuilding this wiki next month with an updated model. Which records should survive the rebuild? Specify what you would retain for source provenance, generation settings and human decisions. Explain what you would do if a previously checked sentence changed.

## Two reports and two kinds of evidence

**A study that elicits underperformance.** In its 2025 study, Anthropic instructed Claude 3.5 and 3.7 Sonnet to reduce performance on machine learning tasks while avoiding detection. The researchers compared task scores and model-monitor judgments under specified prompting conditions. Some strategies lowered performance while proving difficult for the tested monitors to flag. That shows what the experimental setup elicited. Ask what part of the design lets researchers connect the change in performance to the instruction. [Anthropic’s study](https://alignment.anthropic.com/2025/automated-researchers-sandbag/)

**A report about deployed systems.** The linked X post reports long-task stalls, repetitive work, and declining progress in Claude and other models. The accessible excerpt supports describing those as the author’s reported observations. The full methods and the proposed two-hour threshold could not be verified for this reading. Treat deliberate underperformance as one hypothesis. Consider whether accumulated context, tool failures, task difficulty, or differences in the served model could also explain a run. [Original X report](https://x.com/antinuous_/status/2128223592383234203)

**Design a follow-up.** What observable outcome would you measure at several checkpoints? Choose a task with a verifiable answer, record the model identifier and settings you can see, and log tool failures and context changes. Compare repeated runs under a stated baseline, such as a restart from the same saved work, and state what the comparison could establish. If the provider exposes only a model alias, record the alias and date and explain the limit this places on replication.

The same habit applies to the wiki and the model reports. When you accept a result, be able to explain what was observed, which source supports it, what was checked, and what would make you revise your conclusion. **Do not delegate understanding.**
