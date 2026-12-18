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
  - Limitations: 1 run per method; only 2 questions (no "not in the materials" question); full context has a wider scope (9 documents vs. Lectures 1–3); my citation instruction was in place for all four runs, and it seems not to apply to full-context mode (see Homework).
- Observations and questions:
  - Lowering `RAG_TOP_K` looks safe for the LoRA question (evidence at ranks 1–2) but would drop p.13 (rank 5) and possibly p.40 (rank 4) for the multi-page question. A setting tuned on one question can break another, so it has to be checked on several question types.
  - The model added unrequested "hint" paragraphs to 3 answers to non-homework questions (full context LoRA, vector search and Graph multi-page). The hint rule in INSTRUCTIONS seems to fire too broadly; under the Lecture 4 rubric this would count against Clarity.
  - Lecture 2 pages mix "Japanese source p.N" and "translated PDF p.N" (e.g. p.52 = translated p.75; one result showed only "translated PDF p.79"). This makes citations ambiguous. Lecture 3 pages consistently use "translated PDF p.N".
  - Question: does full-context mode use a separate INSTRUCTIONS string from the search modes? Its banner shows `agent: agent`, while the search modes show `agent: target`.

## Homework

- Level attempted: Basic
- What you did (files, settings, or processing changed, or retrieval method designed): Added one line to `INSTRUCTIONS` in `app/agent.py`: `- always cite Lecture N, PDF p.N`. The reason: in the first vector search run, p.52 was retrieved at rank 1 but the answer cited no page. Since the evidence was already in the results, the problem was on the answer side, so I changed an instruction rather than search settings.
- Comparison question and conditions held fixed (model, target materials, etc.): "In Lecture 2, what does LoRA freeze and what does it train? What does QLoRA add?" with vector search (`--trace`, no mode flag). Held fixed: model `gemini-3.1-flash-lite`, search scope (Lectures 1–3 main materials), `RAG_TOP_K` (default 5), the question. 1 run before and 1 run after.
- Results (answers and evidence before/after, `--trace` output, time, token counts, estimated generation API cost, etc.):

| | Before | After |
|---|---|---|
| Answer | Correct (LoRA freezes W, trains A and B; QLoRA compresses W to 4 bits) | Correct, same points |
| Citations | None ("According to Lecture 2") | Lec. 2 p.52 (LoRA), p.52 (QLoRA), p.51 (QLoRA = LoRA + 4-bit), all supported by the page text |
| Tool calls | 1 × `search_materials`, top result `lec02-main-p052` | 1 × `search_materials`, top result `lec02-main-p052` (query almost identical) |
| Time (s) | 2.46 | 3.01 |
| Input / output tokens | 2,764 / 230 | 2,788 / 273 |
| Model responses | 2 | 2 |
| Est. USD | $0.001036 | $0.001106 |

`--trace` (before):
```
[tool call]   search_materials({'query': 'what does LoRA freeze and what does it train? What does QLoRA add?'})
[tool return] search_materials -> {"results": [{"page_id": "lec02-main-p052", ...
[time] Answer completed in 2.46 seconds (including retrieval and embedding)
[usage] Input 2,764 tokens / Output 230 tokens / Model responses 2
[cost] Estimated generation API cost: $0.001036 USD (excludes embedding and index construction)
```

`--trace` (after):
```
[tool call]   search_materials({'query': 'What does LoRA freeze and what does it train? What does QLoRA add?'})
[tool return] search_materials -> {"results": [{"page_id": "lec02-main-p052", ...
[time] Answer completed in 3.01 seconds (including retrieval and embedding)
[usage] Input 2,788 tokens / Output 273 tokens / Model responses 2
[cost] Estimated generation API cost: $0.001106 USD (excludes embedding and index construction)
```

- Examples of improvements and remaining failures or limitations:
  - Improvement: vector search now cites the page for each claim, and every citation is correct. The cost increase is small: +24 input tokens (the new line), +43 output tokens (the citations), +$0.00007.
  - Remaining: the same instruction was not followed reliably by Tree and Graph (both run as `agent: target`): they cited the right pages but only once, not per claim and not in the requested format. Full context's input tokens did not change (95,823 before and after), which suggests that mode uses separate instructions that my edit did not reach.
  - Limitation: 1 run before and 1 after. The 0.55 s time difference could be run-to-run variation; the citations need repeated runs to confirm they appear every time.
- Observations and questions:
  - Checking the search results first (`app.retrieval`) showed the evidence was already present, which pointed to an instruction change instead of a search change. Separating "search" from "answer" saved me from changing the wrong thing.
  - A next change to try: limit learning hints to homework questions, since unrequested hints appeared in 3 non-homework answers.
  - I ran all commands and checked the cited pages against the retrieved page text myself. I used an AI assistant (Claude) to help read the trace output and draft this file.
