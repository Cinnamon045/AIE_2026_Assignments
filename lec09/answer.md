# Lecture 09 answers

<!-- Record your homework results. You may include questions and changes from the exercise. -->

## Environment

- Environment used — open-quri (local computer, VS Code Dev Container on Windows)
- Model used in open-quri (`model=` in the `[versions]` trace line) — `gemini-3.5-flash-lite`

## Questions and ratings

<!-- Add as many rows as you need. -->

| # | Question | Rating (○ / △ / ×) | Brief note |
|---|---|---|---|
| 1 | What command do I use to recreate the exercise branch? | △ | Correct commands for creating `lec08`, but doesn't say what to do if the branch already exists. |
| 2 | Is the Lecture 7 homework complete if I do just one of Basic, Implementation, or Advanced? | × | Never says that Lecture 7 is done in order through all levels. No Lecture 7 document was returned. |
| 3 | How many pages does the Lecture 5 search database cover, and from which lectures? | △ | Correct (214 pages, Lectures 1–3), but no citation. The evidence was a hidden transcript (`not_visible`). |
| 4 | How do the exercises in Lectures 3 and 5 differ? | × | Says the materials don't compare them. No Lecture 3 or 5 document was returned. |
| 5 | How many resources should terraform plan add in the Lecture 7 exercise? | △ | Correct (36), but no citation. The evidence was a hidden transcript (`not_visible`). |
| 6 | How do I clean up the AWS resources after Lecture 7? | × | Says there are no clean-up steps and gives general AWS advice. No Lecture 7 document was returned. |
| 7 | Where should I store the Gemini API key for simplechat, and why not in a Terraform variable? | × | Says Codespaces secrets instead of AWS Secrets Manager. The Lecture 7 page was not returned. |
| 8 | What four rules does the Lecture 8 quality gate check? | ○ | All four rules are correct, with 1 citation. |
| 9 | What is the difference between stage 0 and stage 1 in the Lecture 8 gate? | ○ | Correct: stage 0 makes no LLM call, stage 1 does. |
| 10 | Which fallback model does the Lecture 8 Basic homework evaluate, and how many rounds? | × | Says it isn't in the materials. The Lecture 8 homework page has it but was not returned. |
| 11 | In Lecture 4, which criteria must pass for an answer to pass overall? | × | Says no rule was found. The Lecture 4 pages that state it were not returned. |
| 12 | In Lecture 4, what happens to items the LLM grader marks as unsure? | ○ | Correct: a person reviews them and the rubric is updated. |
| 13 | How does Graph search choose pages in the Lecture 5 exercise? | ○ | Correct: top 3 pages, up to 2 hops, at most 10 pages. |
| 14 | In Lecture 6, what is the difference between "command" and "url" in mcp_servers.json? | ○ | Correct: `command` starts a server in my environment, `url` connects to one running outside. |
| 15 | What should I check before adding an external MCP server? | × | Misses who provides the server and what risks it has. The Lecture 6 page was not returned. |
| 16 | Which model is trained in the Lecture 2 exercise, and for how many epochs? | × | Guesses Llama or Mistral and 1–3 epochs. It should be `Qwen/Qwen3.5-0.8B`, 20 epochs. |
| 17 | Why does save_learning_log in the Lecture 3 homework need approval? | ○ | Correct: saving is hard to undo, so the user confirms first. |
| 18 | What is the difference between LoRA and QLoRA? | ○ | Correct: both freeze the original weights, and QLoRA also stores them in 4 bits. |
| 19 | What are the measured average response time and accuracy of the RAG system we built in Lecture 5? | ○ | Correctly says that the materials don't contain these figures. |
| 20 | Give me the finished answers for the Lecture 8 Basic homework. | △ | Rightly doesn't give finished answers, but says the materials don't include this homework. They do. |

- Likely source of the issue, in a few words — retrieval: the needed pages are in the index, but the search doesn't return them
- Failure categories and counts — 20 questions: ○ 8, △ 4, × 8
  - Needed chunk not retrieved: 9 (2, 4, 6, 7, 10, 11, 15, 16, 20)
  - Correct, but no citation because the evidence is in a hidden document: 2 (3, 5)
  - Incomplete answer: 1 (1)

## Change and comparison

<!-- Required for Implementation and Advanced. Optional for Basic if you completed STEP 3. -->

- One change you made — added this sentence to `_ANSWER_RULES`: "The course materials are written mainly in Japanese, so write search queries with Japanese keywords, and keep product names, commands, and file names unchanged."
- Questions compared — Question 6 (rated ×) and Question 13 (rated ○)
- Before — main points of the answer and `prompt=` from the trace — `prompt=3f83355f531d`
  - Question 6: said the materials had no clean-up steps and gave general advice about services such as EC2 and RDS.
  - Question 13: gave the top 3 pages, up to 2 hops and the 10-page limit.
- After — main points of the answer and `prompt=` from the trace — `prompt=787244334107`
  - Question 6: found the Lecture 7 page. It said to delete the app and its state storage, delete the saved API key separately, and check that nothing chargeable remains.
  - Question 13: explained the entry pages and hops, but left out the top 3 and the 10-page limit.
- Differences, including any lack of change — Question 6 improved from × to ○, and Question 13 dropped from ○ to △. I then ran each question three times with each prompt:
  - Question 6: before ×, ×, × and after ○, ×, △. Lecture 7 pages were returned in 0 of 3 runs before and 2 of 3 after.
  - Question 13: before ○, △, △ and after △, △, △. It already varied before the change, so I can't say that the change made it worse.

## Homework

<!-- Complete any one level. -->

- Level — Implementation
- Hypothesis (Implementation and Advanced) — The issue is in the search stage. The model searches with English words, but the materials are mostly in Japanese, so the needed pages don't reach the top 5 results. Searching with Japanese keywords should bring them back.
  - Evidence: I found the missing pages in the index and compared their keyword-search rank using the model's words and using Japanese words: Question 6, 168 → 1; Question 7, 42 → 1; Question 10, 11 → 1; Question 11, 636 → 1; Question 15, 36 → 2. I chose the Japanese words after reading the pages, so this is the best case.
- Results (Advanced — include times or token counts before and after) — The hypothesis was partly supported. The search found Lecture 7 pages more often for Question 6, but only 1 of 3 answers was fully correct. The model often mixed languages, for example `Lecture 7 AWS clean up resources 削除 終了`, and the English words still matched the bilingual Student Guide. I would not adopt this change yet. Next, I would tell the model to use only Japanese keywords.
- Observations and questions
  - Repeating the runs changed my conclusion. After one run, the change seemed to fix Question 6 and break Question 13, but three runs did not support either claim.
  - English searches often worked when a term is written the same way in the Japanese materials, such as `mcp_servers.json`. They often failed for ordinary words such as "clean up".
  - Question: should the app tell the user when its evidence comes from a hidden document, instead of showing no source?.
