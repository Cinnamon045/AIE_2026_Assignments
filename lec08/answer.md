# Lecture 08 answers

## Exercise

- STEP 1–3 decisions (pass / fail):
  - STEP 1: The first run failed 1 of 3 cases (lec02-lora). The answer cited "Lecture 02 (slide 52)", a form the citation rule does not recognize. A rerun with no changes passed 3 of 3.
  - STEP 2: Fail. All 3 cases failed the Citation and Expected lecture rules (exit code 1), although all 30 tests passed.
  - STEP 3: Pass. All 3 cases passed after restoring the line (exit code 0).
- Why STEP 2 failed, based on the runs and traces:
  - I deleted the citation instruction from INSTRUCTIONS in app/agent.py, so instructions_sha changed from 28311a20723b to 189ff346c6ad.
  - Compared with the passing STEP 1 run, citation_rate and pass_rate fell from 1.00 to 0.00, while search_error_rate stayed at 0.00.
  - In the no-citation trace for lec02-lora, search_materials returned five Lecture 2 pages (51, 52, 54, 60, 61), each with lecture, page and citation. The answer still had no page citation, so the cause was the missing instruction, not the search.
- Notes or questions:
  - The tests use a fake model with fixed responses, so they could not detect that the citations were gone.
  - The first STEP 1 run shows that a single gate run can fail an unchanged agent. Repeated runs would separate normal variation from a real drop.

## Homework

- Level (Basic / Implementation / Advanced): Implementation
- What I did:
  - Added a rule, cited_pages_retrieved (shown as "Cited pages"), to check_answer in app/gate.py. It passes only if every (lecture, page) pair cited in the answer is among the pages returned by search.
  - Added extract_cited_pages, because the existing CITATION regex captures only the first page. It also reads lists (p.51, p.52) and ranges (p.51-52).
  - Added 12 test cases to tests/test_gate.py. I used an AI tool to write the code and tests, then ran and checked them myself.
- Results:
  - With only page 52 retrieved, the rule returned True for p.52 and False for p.99. For p.99, the four original rules all passed, so only the new rule caught the invented page.
  - All 42 tests passed. The full gate (run name: new-rule) passed 3 of 3 cases in two separate runs, both with exit code 0.
- Notes or questions:
  - The rule checks that a cited page was retrieved, not that the page supports the claim. That needs LLM-based or human grading.
  - It misses a bare number in a list. "p.52, 99" returned True even though page 99 was not retrieved.
  - Some pages have two numbers. Lecture 2 page 52 is also translated PDF p.75, and the rule compares only the first number, so citing only p.75 returned False.
  - Adding a rule changes the grader, so pass_rate from this run is not strictly comparable with the earlier runs.

- Level (Basic / Implementation / Advanced): Advanced

- What I did:
  - Added .github/workflows/gate.yml so the gate runs on every PR, with GEMINI_API_KEY stored as an Actions secret.
  - Opened a test PR (lec08-gate-test into lec08) that deleted the citation instruction, then reverted it. I closed the PR without merging.
- Results:
  - PR #1 passed: Stage 0 passed 42 tests and Stage 1 passed 3 of 3 cases.
  - Test PR without the instruction: ✗. Stage 0 passed 42 tests, but Stage 1 failed 3 of 3 cases on Citation and Expected lecture (exit code 1).
  - After the revert, the first run was still ✗: lec02-lora failed because it cited "Lecture 02 (slide 52)". Re-running with no code change gave ✓.
- Notes or questions:
  - With the original instructions, 2 of 8 gate runs failed, both on lec02-lora with the same "slide 52" wording. A single run can block a good PR, so repeated runs or a clearer citation rule would help.
  - The rule checks the form of a citation, not its meaning. In the failed test PR, lec02-lora wrote "Slide 51 and Slide 52", which names a source but is not an accepted form.
  - Gemini returned 503 (busy) during some runs. The gate retried, but a long outage would also turn the check ✗, so the log must be read before blaming the change.
  - GitHub still allowed merging while the check was ✗. Branch protection that requires this check would enforce it.
  - To stop authors rewriting the gate, I would use CODEOWNERS with required code-owner review for app/gate.py, tests/, data/eval/ and .github/workflows/. The workflow needs protection too, because a PR runs its own version of it.