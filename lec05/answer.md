# Lecture 05 Answers

## Exercises

- Answering model (`[model]` shown during execution): `gemini-3.1-flash-lite` (set with `AIE_MODEL=gemini-3.1-flash-lite`) for all four methods. My first full-context run used the default `gemini-3.5-flash-lite`; I reran it on `gemini-3.1-flash-lite` so all methods use the same model. Both runs are recorded below.
- Comparison question: "In Lecture 2, what does LoRA freeze and what does it train? What does QLoRA add?" (single page; expected evidence: Lecture 2 p.52). Additional multi-page question: "What's the difference between compaction and cross-session memory? Do all daily notes become long-term memory?" (expected evidence: Lecture 3 p.13, 39, 40).
- Target materials (also record the difference in scope between full context and the other methods): `data/rag_data/lectures.json`. Full context puts all 9 documents (438 pages, 369,490 characters) into the input at once. Vector search, Tree and Graph search only the Lectures 1–3 main materials (214 pages). Because the scopes differ, this is not a strictly equal comparison. Full context also contains both "Japanese source p.N" and "translated PDF p.N" numbering, which showed up in its citations.

### Results by Method

Question: LoRA / QLoRA (single page). Model: `gemini-3.1-flash-lite`. 1 run each.

| Method | Key points and correctness of the answer | Cited pages and evidence | Time (seconds) | Input/output tokens | Model responses | Estimated generation API cost (USD) |
|---|---|---|---|---|---|---|
| Full context | Correct. LoRA freezes the original weights and trains small adapter matrices A and B; QLoRA compresses the frozen weights to 4 bits. Also added an unrequested "Hint for your learning" paragraph. | Lec. 2 p.51–52, cited once at the end, not per claim | 2.52 | 95,823 / 227 | 1 | $0.024296 |
| Vector search | Correct. Same key points; per-claim citations (after my citation instruction, see Homework). | Lec. 2 p.52 (LoRA, QLoRA), p.51 (QLoRA = LoRA + 4-bit) | 3.01 | 2,788 / 273 | 2 | $0.001106 |
| Tree | Correct. Same key points plus "sticky notes" analogy and "less than 1% trainable", both from p.52. Minor embellishment: "single consumer-grade GPU" (p.52 says "one GPU", "16 GB Colab GPU", "48 GB GPU"). | Lec. 2 p.52, cited once at the end | 5.00 | 9,437 / 328 | 5 | $0.002851 |
| Graph | Correct. Same key points plus "billions of parameters on a 16 GB Colab GPU" (on p.52). | Lec. 2 p.51–52, cited once at the top | 4.54 | 5,201 / 216 | 2 | $0.001624 |

First full-context run on the default model (`gemini-3.5-flash-lite`): correct; cited "Lecture 2 · translated PDF p.75, Japanese source p.52" and "Japanese source p.51, 52"; 3.26 s; 95,823 / 144 tokens; 1 response; $0.029107.

Additional question: compaction vs. cross-session memory (multi-page). Model: `gemini-3.1-flash-lite`. 1 run each. Full context and Tree were not run for this question.

| Method | Key points and correctness of the answer | Cited pages and evidence | Time (seconds) | Input/output tokens | Model responses | Estimated generation API cost (USD) |
|---|---|---|---|---|---|---|
| Vector search | Correct and grounded. Compaction = summarizing history within the session; cross-session memory = external storage loaded into the next session; not all daily notes are kept (OpenClaw nightly review keeps only what passes a threshold; one-off lookups stay in daily notes). Added an unrequested "Think about it this way" paragraph. | p.65, p.39, p.38, p.40 (per claim). p.13 not cited. | 3.25 | 2,307 / 527 | 2 | $0.001367 |
| Graph | Correct and grounded, same key points. Added an unrequested "Hint for further thinking" paragraph. | p.39, p.65, p.38, p.40, p.41. p.13 not cited. | 3.11 | 4,830 / 476 | 2 | $0.001922 |

Not run: the "not in the materials" question ("What is our RAG's measured average response time and accuracy?").

- Pages found by running search alone, and what their text confirmed:
  - `app.retrieval "LoRA QLoRA difference"`: 1. Lec. 2 p.52 (LoRA and QLoRA; the expected evidence: freeze W, train A and B, QLoRA stores W at 4 bits, about 1/4 memory), 2. p.51 (PEFT; one-line summaries of LoRA and QLoRA), 3. p.60 (QLoRA exercise), 4. translated p.79 (RAG vs. FT), 5. p.61 (exercise steps). Only results 1–2 support the answer; 3–5 share the words but not the answer.
  - `app.retrieval "compaction cross-session memory daily notes long-term memory"`: 1. Lec. 3 p.65 (supplement: compaction = "history within the loop", memory tool = "records across sessions"), 2. p.38 (without memory every session starts from scratch), 3. p.39 (Claude: compaction within a session vs. memory tool / auto memory across sessions), 4. p.40 (OpenClaw: daily notes → nightly review → only items over the threshold go to MEMORY.md), 5. p.13 (memory concept: write out → load back). All three expected pages are in the top 5, but p.13 is last.
- Tool calls shown by `--trace` (names, arguments, counts, table-of-contents paths followed by Tree, etc.):
  - Full context: no tools (`tools: 0`), 1 model response.
  - Vector search: 1 call, `search_materials({'query': 'What does LoRA freeze and what does it train? What does QLoRA add?'})`; the query was the question almost word for word. Top result `lec02-main-p052`.
  - Tree: 4 calls of `browse_tree`: `{}` (lecture list) → `lec02-main` (5 chapters + intro pages) → `lec02-main-s045` ("When and how to adapt the selected model", 18 pages, titles/first lines only) → `lec02-main-p052` (full text, 1,238 characters). It chose p.52 from its title and read only that page in full; p.51 was seen only as a candidate.
  - Graph: 1 call, `search_graph({'query': 'what does LoRA freeze and train in Lecture 2 AIE2026? What does QLoRA add?'})`. The model added "AIE2026", which is not in my question. First seed `lec02-main-p052`.
- Examples where retrieved information was insufficient, or was retrieved but not used in the answer:
  - Multi-page question: p.13 was retrieved (rank 5, same query as the agent's) but neither vector search nor Graph cited it. This is an answer-side choice, not a search miss. It is not an error: p.13 is a general diagram, and p.38, p.39 and p.65 make the same point more specifically. The expected-evidence list is sufficient evidence, not a list of required citations.
  - p.65 was not in the expected evidence, but it states the compaction vs. memory difference most directly, so citing it was valid.
  - Vector search before my instruction change: p.52 was retrieved at rank 1, but the answer cited no page at all ("According to Lecture 2"). The evidence was retrieved but not cited.
  - LoRA question: retrieval results 3–5 were similar-topic noise that still went into the input.
- Method you would adopt for this use case, your reasons, and limitations of the comparison conditions:
  - I would adopt vector search. It answered both questions correctly with per-claim citations at the lowest cost ($0.001106 and $0.001367). All expected evidence was in its top 5 for both questions.
  - Full context was also correct but used about 34× the input tokens and about 22× the cost of vector search on the same question. It is a reasonable baseline, not a failure.
  - Tree fetched precisely (only p.52 in full) but needed 5 model responses, so it was the slowest (5.00 s) and the second most expensive search method.
  - Graph's extra pages roughly doubled the input tokens without adding needed evidence on either question. It would help only when the evidence is outside vector search's top k.
  - Limitations: 1 run per method; only 2 questions (no "not in the materials" question); full context has a wider scope (9 documents vs. Lectures 1–3); my citation instruction was in place for all four runs, but it does not apply to full-context mode: `run_full_context` in `app/retrieval.py` calls `agent.override(tools=[], instructions=instructions)`, so that mode passes its own instructions.
- Observations and questions:
  - Lowering `RAG_TOP_K` looks safe for the LoRA question (evidence at ranks 1–2) but would drop p.13 (rank 5) and possibly p.40 (rank 4) for the multi-page question. A setting tuned on one question can break another, so it has to be checked on several question types.
  - The model added unrequested "hint" paragraphs to 3 answers to non-homework questions (full context LoRA, vector search and Graph multi-page). The hint rule in INSTRUCTIONS seems to fire too broadly; under the Lecture 4 rubric this would count against Clarity.
  - Lecture 2 pages mix "Japanese source p.N" and "translated PDF p.N" (e.g. p.52 = translated p.75; one result showed only "translated PDF p.79"). This makes citations ambiguous. Lecture 3 pages consistently use "translated PDF p.N".
  - Full-context mode uses its own instructions: `run_full_context` in `app/retrieval.py` calls `agent.override(tools=[], instructions=instructions)`. This explains why its input tokens stayed at 95,823 after my INSTRUCTIONS edit and why its banner shows `agent: agent` instead of `agent: target`.

## Homework

- Level attempted: Implementation (I also completed Basic earlier; it is summarized at the end of this section).
- What you did (files, settings, or processing changed, or retrieval method designed):
  - Goal: when vector search finds a page, also return the page just before and just after it, because a slide's explanation often continues on the next slide.
  - `app/config.py`: added `RAG_NEIGHBOR_PAGES = int(os.environ.get("AIE_RAG_NEIGHBORS", "0"))`. The default is 0 (off), so normal behaviour is unchanged, and before/after runs use the same code with only `AIE_RAG_NEIGHBORS=0` or `=1` changed.
  - `app/retrieval.py`: added `add_neighbor_pages(hits, window)` and called it at the end of `search()`. For each hit it takes the page at list position ±1 in `load_pages()` order (document → section → page). Rules:
    - Same document only: a neighbour is skipped if its `document_id` differs from the hit's.
    - No duplicates: a `seen` set skips pages that are already hits or already added.
    - Original hits first, neighbours after, so the strongest evidence stays at the start of the input.
    - Each neighbour is labelled with `neighbor_of` (the hit it came from) and `distance: None` (it has no search score).
  - Because neighbours are appended after the hits, `search_graph` (which takes the first 3 results as seeds) is unaffected. The change affects vector search only.
  - The `python -m app.retrieval` output prints "(Added as a neighbour of …)" for added pages.
- Tests of the retrieval step alone (before running the agent):

| Test | Command (query) | Result |
|---|---|---|
| Neighbours off = unchanged baseline | `AIE_RAG_NEIGHBORS=0`, "LoRA QLoRA difference" | `p052, p051, p060, p047, p061`, identical to the original search |
| Neighbours on: correct pages, no duplicates | `AIE_RAG_NEIGHBORS=1`, same query | 11 pages: the 5 hits, then `p053, p050, p059, p046, p048, p062`; `duplicates: 0`; `documents: {'lec02-main'}`. 5 candidate neighbours were skipped because they were already hits (p051↔p052, p060↔p061) |
| Document boundary | `AIE_RAG_NEIGHBORS=1`, "Next lecture: AI agents, design assumptions" | Hits included `lec03-main-p001` (first page of Lecture 3); no Lecture 2 page was added as its neighbour. 11 pages, no duplicates |

- Comparison question and conditions held fixed (model, target materials, etc.):
  - Questions: (1) "In Lecture 2, what does LoRA freeze and what does it train? What does QLoRA add?" (evidence on a single page, Lecture 2 p.52); (2) "What's the difference between compaction and cross-session memory? Do all daily notes become long-term memory?" (evidence across Lecture 3 p.13, 39, 40; p.38–40 are consecutive pages).
  - Held fixed: model `gemini-3.1-flash-lite`, INSTRUCTIONS (including my citation line from the Basic homework), search scope (Lectures 1–3 main materials), `RAG_TOP_K = 5`, vector search mode. Varied: `AIE_RAG_NEIGHBORS` 0 → 1. 1 run per condition.
  - Not controllable: the agent writes its own search query and decides how many searches to make, so these can differ between runs.
- Results (answers and evidence before/after, `--trace` output, time, token counts, estimated generation API cost, etc.):

| Question | Neighbours | Search calls (query) | Evidence cited | Correct / notes | Time (s) | Input / output tokens | Est. USD |
|---|---|---|---|---|---|---|---|
| LoRA | Off | 1 ("What does LoRA freeze and what does it train? What does QLoRA add?") | p.52, p.51–52, per claim | Correct; all claims on p.52/p.51 | 2.26 | 2,788 / 283 | $0.001122 |
| LoRA | On | 1 ("LoRA freeze train QLoRA") | p.52 only, cited loosely ("p. 52") | Core correct, but added "on consumer-grade GPUs": p.52 says one 48 GB GPU, so this is not supported by the text | 2.39 | 4,825 / 269 | $0.001610 |
| Memory | Off | 2 ("what is compaction and cross-session memory…", "do all daily notes become long-term memory?") | p.65, 39, 13, 38, 40 | Correct; all three expected pages cited (13, 39, 40). Minor slip: "bloat" cited to p.38 (it is on p.40). Unrequested question at the end | 3.39 | 4,062 / 487 | $0.001746 |
| Memory | On | TODO | TODO | TODO | TODO | TODO | TODO |

`--trace` (LoRA, neighbours off):
```
[tool call]   search_materials({'query': 'What does LoRA freeze and what does it train? What does QLoRA add?'})
[time] Answer completed in 2.26 seconds (including retrieval and embedding)
[usage] Input 2,788 tokens / Output 283 tokens / Model responses 2
[cost] Estimated generation API cost: $0.001122 USD (excludes embedding and index construction)
```

`--trace` (LoRA, neighbours on):
```
[tool call]   search_materials({'query': 'LoRA freeze train QLoRA'})
[time] Answer completed in 2.39 seconds (including retrieval and embedding)
[usage] Input 4,825 tokens / Output 269 tokens / Model responses 2
[cost] Estimated generation API cost: $0.001610 USD (excludes embedding and index construction)
```

`--trace` (memory, neighbours off):
```
[tool call]   search_materials({'query': 'what is compaction and cross-session memory in the course materials?'})
[tool call]   search_materials({'query': 'do all daily notes become long-term memory?'})
[time] Answer completed in 3.39 seconds (including retrieval and embedding)
[usage] Input 4,062 tokens / Output 487 tokens / Model responses 2
[cost] Estimated generation API cost: $0.001746 USD (excludes embedding and index construction)
```

`--trace` (memory, neighbours on): TODO

- Examples of improvements and remaining failures or limitations:
  - LoRA (single-page evidence): neighbours added cost without adding evidence. Input tokens +73% (2,788 → 4,825), cost +43%, and the answer did not improve: it cited only p.52, in a looser format, and added "consumer-grade GPUs", which p.52 does not say. I cannot attribute that error to the neighbours, because the Tree run in the exercise (no neighbours) wrote the same phrase. But the extra pages did not prevent it either.
  - Memory (evidence on consecutive pages): TODO after the neighbours-on run. Check whether pages added as neighbours of p.38/39/40/65 (e.g. p.37, p.41, p.64, p.66) were cited, and whether they support the claims.
  - Limitation 1: the model wrote a different search query in the LoRA neighbours-on run ("LoRA freeze train QLoRA"), so the 5 hits may not be the same 5 pages I tested with the retrieval command. The query is a variable I could not hold fixed.
  - Limitation 2: the baseline itself varies. In the exercise, the memory question used 1 search call and 2,307 input tokens and did not cite p.13; in this homework, with identical code and settings, it used 2 search calls and 4,062 input tokens and cited p.13. So token differences must be read together with the number of search calls, and 1 run per condition is not enough to separate the effect of neighbours from run-to-run variation.
  - Limitation 3: with 2 search calls, neighbours apply to each call's results, so the input can grow to roughly 20+ pages.
- Observations and questions:
  - Neighbour pages help only when the answer continues on the next slide. For a question answered by one slide, they are mostly noise, which matches the lecture's point that RAG is "noisy ICL" and that more retrieved text can stop helping.
  - Testing `search()` on its own first (off = unchanged, on = correct pages / no duplicates / no document crossing) let me confirm the code was correct before judging answer quality. This is the same idea as slide 13: check search separately from the answer.
  - A possible next step: add neighbours only when they are likely useful, e.g. only for the top 1–2 hits, or only when the hit page's title suggests a multi-slide topic. Another option is a window of 1 page after (not before), since explanations usually continue forward.
  - Question: should the tool tell the model which pages are search hits and which are neighbours (the `neighbor_of` field), and does the model use that label when choosing what to cite?
  - Bonus from Basic: the LoRA neighbours-off run is a second run of my citation instruction, and per-claim citations appeared again (first run: p.52, p.52, p.51; second run: p.52, p.51–52).

### Also completed: Basic

- Change: added `- always cite Lecture N, PDF p.N` to `INSTRUCTIONS` in `app/agent.py`. Reason: in vector search, p.52 was retrieved at rank 1 but the answer cited no page. The evidence was present, so the fix belonged on the answer side, not in search settings.
- Held fixed: model `gemini-3.1-flash-lite`, the LoRA question, vector search, `RAG_TOP_K = 5`.

| | Before | After |
|---|---|---|
| Citations | None ("According to Lecture 2") | p.52 (LoRA), p.52 (QLoRA), p.51 (QLoRA = LoRA + 4-bit), all correct |
| Search calls | 1, top result `lec02-main-p052` | 1, top result `lec02-main-p052` |
| Time (s) | 2.46 | 3.01 |
| Input / output tokens | 2,764 / 230 | 2,788 / 273 |
| Est. USD | $0.001036 | $0.001106 |

- The instruction added about 24 input tokens and about 43 output tokens (the citations), +$0.00007. Tree and Graph followed it only loosely, and it never reached full-context mode, which passes its own instructions.

- I ran all commands and checked the cited pages against the retrieved page text myself. I used an AI assistant (Claude) to help design the neighbour function, read the trace output, and draft this file.
