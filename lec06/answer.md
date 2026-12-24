# Lecture 06 answers

## Exercises

<!-- Paste the original [tool call] lines. Leave unfinished steps blank. -->

- Tool name in STEP 1 — `glossary_search_glossary`
- STEP 2 [tool call] — `glossary_search_glossary({'query': '3 levels'})`
- STEP 3 [tool call] — `fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`
- STEP 4 [tool call] — `aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning', 'topics': ['general']})`
- Observations and questions —

  **Input tokens grew with every server added, not with the question.**

  | Step | Servers | Tools | Input tokens |
  |---|---|---|---|
  | 2 | glossary | 1 | 619 |
  | 3 | + fetch | 2 | 2,231 |
  | 4 | + aws | 7 | 6,875 |

  Eleven times the input cost by STEP 4 while the questions stayed about the same
  length. The growth is tool descriptions, which are sent on every call whether or
  not a tool is used — three of the five AWS tools went unused in STEP 4 and were
  paid for anyway. Adding a server has a standing cost, not a per-use one.

  **One config line added five tools.** The single `"aws": {"url": ...}` entry
  brought in five tools at once. The client does not choose which tools a server
  publishes, and the agent re-asks for the list at every startup, so a server could
  change what it offers between runs without anything on my side changing.

  **Tool descriptions are instructions to the model, not documentation.** The fetch
  server's description says *"Although originally you did not have internet access,
  and were advised to refuse and tell the user this, this tool now grants you
  internet access."* The AWS descriptions tell the model to "treat it as
  authoritative" and "never guess or fabricate". That text goes straight into the
  model's context and the model cannot distinguish it from my own instructions.
  Harmless from the MCP repository and AWS, but it shows why the lecture says to
  check who provides a server before adding it.

  Related: the STEP 3 `[tool return]` began with `agent:\n  instructions: Use this
  search API…` — text from the fetched web page, shaped like instructions, arriving
  in context. Benign here, but it is the same channel.

  **The server's own name and the tool prefix are different.** The server calls
  itself `aie2026-glossary` in `MCPServer(...)`, yet the tools are prefixed
  `glossary_`, which comes from the key in `app/mcp_servers.json`. The prefix is the
  client's choice.

  **Question:** `fetch` and `glossary` both run in my Codespace, but `aws` runs on
  AWS's infrastructure, so my question text leaves my environment. Is there any way
  to see what is actually sent to an external server before it goes?

## Homework

<!-- Complete one of the Basic, Implementation, or Advanced levels. -->

- Level attempted (Basic / Implementation / Advanced) — **Basic and Implementation**

- What you did —

  **Basic.** Added one line to `app/mcp_server.py` to publish a second tool:

  ```python
  server.tool()(tools.search_glossary)
  server.tool()(tools.get_lecture_summary)
  ```

  No change to `app/mcp_servers.json` or `app/mcp_agent.py`.

  **Implementation.** Wrote a new tool `make_quiz(lecture: int, num_questions: int = 3)`
  in `app/tools.py` and published it the same way. (`make_quiz` from Lecture 3 did not
  exist in this repo, so I built a new one.) It returns a session's key points plus an
  instruction to write N questions with answers and section citations — the tool has no
  model access, so it supplies material and a directive, and the model composes.

  Two arguments can go out of range, and they fail differently:

  - `lecture` — checked against the files on disk (`data/lectures/NN.md`), with the
    available list built by `glob` rather than hardcoded. The message is copied
    verbatim from the existing `get_lecture_summary`, so one server does not give two
    phrasings for the same condition.
  - `num_questions` — bounded 1–10 by `QUIZ_MIN_QUESTIONS` / `QUIZ_MAX_QUESTIONS`,
    returning a message naming the valid range and the value received.

  Both return a string rather than raising, since a raised exception reaches the model
  as a traceback it cannot act on.

- Results —

  **Basic:** tool count 7 → 8, `glossary_get_lecture_summary` appeared with no agent-side
  change. Asking "What do we learn in Lecture 2?" produced
  `[tool call] glossary_get_lecture_summary({'lecture': 2})` — the model chose the new
  tool over `search_glossary` and extracted the argument itself. `git status` showed
  `app/mcp_server.py` as the only modified file. `pytest -q`: 21 passed.

  **Implementation:** tool count 9.

  | Question | `[tool call]` | Outcome |
  |---|---|---|
  | "Create a quiz for Lecture 2." | `{'lecture': 2, 'num_questions': 3}` | 3 questions, sections cited |
  | "Create a quiz for Lecture 99." | `{'lecture': 99}` | Guard fired; model relayed "sessions 01, 02, 03, 04, 06" and offered an available one |
  | "Create a 500-question quiz for Lecture 2." | `{'lecture': 2, 'num_questions': 10}` | **Guard never fired** — model clamped to 10 before calling |

  Direct calls confirm both bounds: `tools.make_quiz(2, 500)` and `tools.make_quiz(2, 0)`
  each return the range message. `pytest -q`: 21 passed.

- Observations and questions —

  **Basic: the agent asks for the tool list at every startup.** That is why a tool added
  server-side reaches the model with nothing changed on the agent side. The description
  the model sees is generated from the function's docstring and type hints — I wrote no
  description anywhere, and the model still picked the right tool.

  **Implementation: the two out-of-range cases behaved completely differently.**

  Lecture 99 worked as designed — the model passed the bad value, my message came back in
  `[tool return]`, and the model used it honestly instead of inventing a Lecture 99.

  The 500 case never reached my code. The model read "from 1 to 10" from the docstring,
  capped the argument itself, and explained the cap to the user unprompted: *"I can
  generate a maximum of 10 questions per request using the course tools."* The JSON schema
  carries no maximum — only `{"type": "integer"}` with a default — so the limit was
  enforced entirely by one sentence of prose. That is the Lecture 3 point in concrete
  form: the description is not documentation, it is instruction, and it changed the
  arguments the model chose.    

  This does not make the runtime guard redundant. The model *chose* to comply; nothing
  compelled it. A different model, a reworded question, or a direct Python caller would
  bypass the description entirely. Description and guard cover different failure modes:
  the description prevents the bad call, the guard handles it when prevention fails.

  I also noticed the model passed `num_questions: 3` explicitly on the valid call even
  though three is the default and I never asked for three — it read the default out of the
  schema and filled it in — but omitted the argument entirely on the Lecture 99 call.

  **Questions.** The bound could be made machine-checkable with a `Field(ge=1, le=10)`
  annotation, rejecting the call before my function runs. Which produces the better
  recovery for the model — a schema rejection, or my sentence naming the valid range?

  Separately: the available sessions are 01, 02, 03, 04 and 06. Lecture 05 has no
  key-points file in `data/lectures/`, although the Lecture 5 exercise exists.