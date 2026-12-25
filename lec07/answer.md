## Exercise

<!-- Leave unfinished steps blank. Omit account IDs, emails, tokens, passwords and public app URLs. The STS ARN includes your email. Copy plan excerpts using the redacted command from STEP 3 item 5. -->

Paste the filtered plan from STEP 3 item 5.

- STEP 3 final plan line: `Plan: 36 to add, 0 to change, 0 to destroy.`
- STEP 3 block from `# aws_lambda_function.chat will be created` through the closing brace

```text
<paste the redacted block here>
```

- STEP 4 final apply line: `Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 `cloudfront_distribution_id`: `E2ZW6A6STU120`
- STEP 5 unauthenticated API result (first curl line): `HTTP/2 401` with `x-amzn-errortype: UnauthorizedException`
- STEP 5 Lambda logs (filtered using the command in the exercise)

```text
2026-12-25T08:33:14 Using model: us.amazon.nova-lite-v1:0
2026-12-25T08:33:15 Bedrock response: {"output": {"message": {"content": [{"text": "LoRA (Low-Rank Adaptation) is a machine learning technique that allows large pre-trained models to be adapted to specific tasks with minimal adjustments, primarily by modifying only a small number of parameters."}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 8, "outputTokens": 41, "totalTokens": 49, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-25T08:33:15 REPORT Duration: 2714.49 ms  Billed Duration: 3060 ms  Memory Size: 128 MB  Max Memory Used: 91 MB  Init Duration: 345.17 ms
```

- Observations and questions

  **The 401 is rejected before Lambda runs.** The response carries
  `x-amzn-errortype: UnauthorizedException` from API Gateway's Cognito authorizer, and
  no corresponding entry appears in the Lambda log group. So an unauthenticated request
  costs nothing beyond the gateway request itself — no Lambda execution, no Bedrock call.
  Auth placed at the entry point is a cost control as well as a security control.

  **The request reached a Singapore edge.** The curl response shows
  `via: ... cloudfront.net` and `x-amz-cf-pop: SIN2-P11`, although the API lives in
  us-east-1. The nearest CloudFront point of presence terminated the connection, which is
  the "display and delivery" tier from the lecture doing its job without my configuring
  anything about it.

  **The first call was a cold start.** `Init Duration: 345.17 ms` of a 2714 ms total.
  Billed duration was 3060 ms against 2714 ms actual, rounded up. This matters for the
  Advanced 2 latency comparison, where cold starts have to be excluded or they dominate
  the difference between versions.

  **Memory headroom is thin.** 91 MB used of 128 MB allocated.

  **The Bedrock permission is broader than the app needs.** In the plan,
  `aws_iam_role_policy.chat_lambda_bedrock` grants `bedrock:InvokeModel` and
  `bedrock:InvokeModelWithResponseStream` on `Resource = "*"`, so the Lambda may invoke
  any Bedrock model, not only the Nova Lite set in `MODEL_ID`. Understandable given how
  awkward Bedrock model ARNs are to enumerate, but it means the model restriction is
  enforced by application code rather than by IAM.

  **Storage is genuinely private.** The S3 bucket has `block_public_acls`,
  `block_public_policy`, `ignore_public_acls` and `restrict_public_buckets` all true, and
  CloudFront reads it through an Origin Access Control. The files are public only through
  CloudFront, never directly.

  **A timeout mismatch sits in the plan.** Lambda `timeout = 30` seconds, API Gateway
  `timeout_milliseconds = 29000`. The gateway gives up one second first, so a slow call
  surfaces as a gateway timeout rather than a Lambda one. Relevant before pointing the app
  at a slower external API in Advanced 1.

  **Question.** `publish = false` on the Lambda, so no numbered versions exist yet and the
  alias routing in Advanced 2 has nothing to point at. Does switching it to `true` create
  version 1 from the currently deployed code, or does it only start versioning from the
  next apply?

## Homework

<!-- Proceed in order and submit what you complete. -->

- Progress: Basic, Implementation, Advanced 1 and 2

- Work performed: first deployment and verification (exercise STEP 1–5), then mapped the
  architecture roles to deployed resources with `terraform state list`, determined the
  access scope from the plan and from a live unauthenticated request, and estimated
  monthly inference cost from measured token counts.

- Basic results

  **Operation.** Signed in at the CloudFront URL with the Cognito temporary password,
  set a new password, asked "What is LoRA in one sentence?" and received a correct answer.

  | Field | Value |
  |---|---|
  | Time (UTC) | 2026-12-25 08:33:14 |
  | Model | `us.amazon.nova-lite-v1:0` |
  | Input tokens | 8 |
  | Output tokens | 41 |
  | Total tokens | 49 |
  | stopReason | `end_turn` |
  | Duration | 2714.49 ms |
  | Billed duration | 3060 ms |
  | Memory | 128 MB allocated, 91 MB used |
  | Init duration | 345.17 ms (cold start) |

  **Access.**

  | Who | Can they? | Enforced by |
  |---|---|---|
  | Anyone with the URL | See the login page | CloudFront serves the UI publicly |
  | Anyone | Call the chat API | **No** — 401 `UnauthorizedException` |
  | Anyone | Sign up | **No** — `allow_admin_create_user_only = true` |
  | Address in `allowed_emails` | Sign in and chat | Cognito user pool, one user created per address |
  | Anyone | Read S3 directly | **No** — all four public-access blocks true; CloudFront reads via Origin Access Control |

  The UI is public; everything behind it requires a Cognito token. The 401 is returned by
  API Gateway's authorizer before Lambda runs, so an unauthenticated request triggers no
  Lambda execution and no Bedrock call. Sign-up is disabled entirely: users exist only
  because Terraform created them from `allowed_emails`.

  **Architecture mapping** (36 managed resources, plus 8 data sources that only read):

  | Role (lecture) | Service | Resources | Count |
  |---|---|---|---|
  | Display & delivery | CloudFront | `aws_cloudfront_distribution.website`, `aws_cloudfront_origin_access_control.website` | 2 |
  | Static files | S3 | `aws_s3_bucket.website`, `_cors_configuration`, `_policy`, `_public_access_block`, `aws_s3_object.index_html`, `.config_js`, `.frontend[css]`, `.frontend[js]` | 8 |
  | Sign-in | Cognito | `aws_cognito_user_pool.chatbot`, `_client.chatbot`, `aws_cognito_user.allowed[0]` | 3 |
  | API entry | API Gateway | `rest_api`, `resource.chat`, `stage.prod`, `deployment`, `authorizer.cognito`, 3 `method`, 3 `integration`, 2 `integration_response`, 2 `method_response`, 2 `gateway_response.cors` | 17 |
  | Request handling | Lambda | `aws_lambda_function.chat`, `aws_lambda_permission.api_gateway` | 2 |
  | Permissions | IAM | `aws_iam_role.chat_lambda`, `_role_policy.chat_lambda_bedrock`, `_role_policy_attachment.chat_lambda_basic` | 3 |
  | Logs | CloudWatch | `aws_cloudwatch_log_group.chat_lambda` | 1 |

  Bedrock appears as no resource at all. It is reached at runtime through the IAM policy
  and the `MODEL_ID` environment variable, so the service doing the actual inference is
  the one thing Terraform does not create.

  **Monthly estimate.** Assumed usage 100 users × 10 questions × 20 days = 20,000 calls.
  Measured per call: 8 input, 41 output tokens. Nova Lite at $0.06 per 1M input and
  $0.24 per 1M output tokens (verify at the Bedrock pricing page):

  | Item | Calculation | Cost |
  |---|---|---|
  | Input | 20,000 × 8 = 160,000 tokens = 0.16M × $0.06 | $0.010 |
  | Output | 20,000 × 41 = 820,000 tokens = 0.82M × $0.24 | $0.197 |
  | **Inference total** | | **≈ $0.21** |

  Two reasons this understates the real bill. The 8-token input is a bare question with no
  history; a multi-turn conversation sends the whole history each time, so 200–500 input
  tokens per call is more realistic, raising input cost 25–60×. And inference is not the
  whole bill: at 3,060 ms billed on 128 MB, 20,000 Lambda invocations cost more than the
  Bedrock calls do, before adding API Gateway requests, CloudFront transfer, S3 storage
  and CloudWatch ingestion. Estimated before free-tier discounts.

- Where I used AI and what I verified myself: used AI to plan the order of steps, interpret
  plan output, and draft this write-up. I ran every command myself and read the raw output:
  the plan summary and the Lambda resource block, the apply result, the 401 response headers,
  and the CloudWatch log lines. The token counts, durations and resource names above are
  copied from my own terminal, and the cost arithmetic is checked by hand.

- Observations and questions

  **Nearly half the infrastructure is API Gateway.** 17 of 36 resources, and most are CORS
  plumbing — OPTIONS methods, integration responses and gateway responses for 4XX and 5XX.
  The architecture diagram shows "API entry point" as one box. The gap between one
  conceptual role and seventeen resources is the clearest argument I have seen for
  infrastructure as code: clicking this together in the console would be slow and
  unrepeatable.

  **`Access-Control-Allow-Origin: *` on the gateway responses.** Any origin may call the
  API from a browser. Harmless here because the Cognito token is what actually gates access,
  but it means the CORS configuration is not contributing to security.

  **Cost control sits at the entry point.** An unauthenticated request is rejected before
  Lambda starts, so abuse of the public URL cannot run up Bedrock charges — only API
  Gateway request costs. Placing auth at the gateway rather than inside the handler is a
  billing decision as much as a security one.

  **Question.** CloudWatch log retention is 7 days. For a real service, how would that
  interact with cost estimation — long enough to debug, but too short to measure usage
  trends for a monthly bill?

### Implementation

- Change and reason

  Changed `model_id` in `simplechat/terraform/terraform.tfvars` from
  `us.amazon.nova-lite-v1:0` to `us.amazon.nova-micro-v1:0`.

  Chosen because it alters one Lambda environment variable in place, with no resource
  replacement, so the before/after difference is attributable to the model alone. It also
  tests the Lecture 2 claim directly: does the cheaper model still meet the quality bar
  for this app's questions?

- Plan differences (final line and changed resources)

  `Plan: 0 to add, 1 to change, 0 to destroy.`

```text
  # aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        id                             = "simplechat-chat"
        tags                           = {}
        # (32 unchanged attributes hidden)

      ~ environment {
          ~ variables = {
              ~ "MODEL_ID" = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
                # (1 unchanged element hidden)
            }
        }

        # (3 unchanged blocks hidden)
    }

Changes to Outputs:
  ~ model_id = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
```

  Only the Lambda's environment changed. The S3 bucket, CloudFront distribution and
  Cognito pool were untouched, which is what I was checking for — the deck warns to stop
  if the bucket or distribution would be replaced.

- Before/after results for the same question

  Question: "What is LoRA in one sentence?", asked with conversation history cleared, on
  a warm container in both cases.

  | | Nova Lite | Nova Micro |
  |---|---|---|
  | Input tokens | 8 | 8 |
  | Output tokens | 43 | 37 |
  | Total tokens | 51 | 45 |
  | stopReason | `end_turn` | `end_turn` |
  | Duration | 572.13 ms | 467.93 ms |
  | Billed duration | 573 ms | 468 ms |
  | Memory used | 91 MB | 91 MB |

  Both answers were correct and complete. Nova Lite: "LoRA (Low-Rank Adaptation) is a
  machine learning technique that enhances model performance by adding small, low-rank
  matrices to pre-trained models, allowing for efficient fine-tuning with minimal
  computational overhead." Nova Micro: "LoRA (Low-Rank Adaptation) is a technique used to
  efficiently fine-tune large neural networks by adapting only a small subset of their
  parameters through a low-rank approximation." Neither was truncated.

  On quality I cannot separate them from one question. Nova Micro was about 18% faster
  and produced 14% fewer output tokens, but I measured each once, and Nova Lite's own
  warm samples ranged from 424.88 ms to 572.98 ms — wider than the gap between the two
  models. The honest conclusion is that at this prompt size the latency difference is
  inside the noise, and the real latency cost is the cold start.

  Cost: Nova Micro is cheaper per token than Nova Lite (rates to be confirmed at the
  Bedrock pricing page). Since both answered acceptably, the Lecture 2 rule — pick the
  cheapest model that meets the quality bar — favours Nova Micro for this workload,
  subject to testing on harder questions than this one.

- Rollback procedure and result

  `terraform.tfvars` is gitignored, so `git diff` showed nothing at all — the file I
  changed is the one file not under version control. Rollback was therefore manual:
  restore the `model_id` line by hand, then plan and apply.

  `Plan: 0 to add, 1 to change, 0 to destroy.`, reversing the same environment variable.
  Confirmed by `Using model: us.amazon.nova-lite-v1:0` in the logs and a correct answer
  in the browser. Round trip from edit to verified rollback was about two minutes.

- Observations

  **Every apply causes a cold start.** I measured three, at 345 ms, 280 ms and 407 ms of
  added `Init Duration`, each immediately after a config change — the log stream ID
  changes too, confirming a new container. That is larger than the entire difference
  between the two models, and it is an argument for the Blue/Green approach in Advanced 2:
  a new version can be warmed before real traffic reaches it.

  **I contaminated my own measurement twice.** Typing "clear the conversation" into the
  chat box instead of clicking the button made it a message, and the frontend sent the
  whole exchange back as `conversationHistory` on the next call. Input tokens went
  2 → 77 → 123 → 199 over four turns while output stayed flat at 63, 40, 64, 37. That
  accident measured the thing my Basic cost estimate had only assumed: input grows with
  conversation length, output does not. A ten-turn session would cost far more per call
  than the 8-token figure the estimate used.

  **The thing I changed is invisible to Git.** Keeping account IDs and emails out of the
  repository means the deployment's most important variable leaves no reviewable trace.
  For a real system that would be a problem — nobody can review a change they cannot see
  in a diff.

### Advanced 1

- Provider and model

  Google Gemini API, `gemini-3.5-flash-lite`, called directly over HTTPS from the
  Lambda. Chosen because the Lecture 01 `GEMINI_API_KEY` already existed and the free
  tier needs no billing setup.

  Implemented as a second provider rather than a replacement: `lambda_handler` checks
  whether `MODEL_ID` starts with `gemini-` and routes to the new path, while anything
  else falls through to the original Bedrock code, shared-role fallback included.
  Switching providers is then two lines in `terraform.tfvars` (`model_id` and
  `gemini_secret_name`), which also makes the Advanced 2 restoration trivial. The Gemini
  code lives in a separate module, `simplechat/lambda/gemini.py`, so the Bedrock path is
  untouched; `archive_file` zips the whole `lambda/` directory, so no packaging change
  was needed.

- API details (authentication and request/response format)

  | | Bedrock | Gemini |
  |---|---|---|
  | Auth | IAM role, `bedrock:InvokeModel` | `x-goog-api-key` header |
  | Transport | `boto3` `invoke_model` | HTTPS POST, `urllib.request` |
  | Messages | `messages` | `contents` |
  | Message text | `content: [{"text": ...}]` | `parts: [{"text": ...}]` |
  | Assistant role | `assistant` | `model` |
  | Generation config | `inferenceConfig.maxTokens` | `generationConfig.maxOutputTokens` |
  | Reply text | `output.message.content[0].text` | `candidates[0].content.parts[0].text` |
  | Stop signal | `stopReason: "end_turn"` | `finishReason: "STOP"` |
  | Token counts | `usage.inputTokens` / `outputTokens` | `usageMetadata.promptTokenCount` / `candidatesTokenCount` |

  The frontend contract was not changed. `conversationHistory` keeps its
  `{"role": "user"|"assistant", "content": str}` shape and is translated inside the
  Lambda.

  One Gemini detail that affected the code: a response part can carry `thoughtSignature`
  reasoning metadata alongside or instead of `text`, so `parts[0]["text"]` is not safe.
  `extract_text()` joins every part that has a `text` key instead.

  `urllib.request` was used rather than `requests` because it is in the standard library;
  a third-party client would have to be packaged into the zip. The HTTP timeout is set to
  25 s, below API Gateway's 29 s limit, so a slow call produces my own logged error rather
  than an unexplained gateway timeout.

- How the API key was provided (omit the key)

  Created outside Terraform with the AWS CLI:
  `aws secretsmanager create-secret --name simplechat/gemini-api-key`. Terraform reads
  only metadata through `data "aws_secretsmanager_secret"`, passes the resulting ARN to
  the Lambda as `GEMINI_SECRET_ARN`, and grants `secretsmanager:GetSecretValue` scoped to
  that one ARN. The key value therefore never enters the state file in S3, which an
  `aws_secretsmanager_secret_version` resource would have done even with
  `sensitive = true`. The plan output confirms this: the ARN appears, the value does not.

  Worth contrasting with the Bedrock statement in the same policy, which uses
  `Resource = "*"`. My addition is the tighter of the two.

  The data block and the IAM statement are both wrapped in `count` / `dynamic` on
  `var.gemini_secret_name`, so setting it to `""` removes the whole Gemini path and the
  plan still works after the secret is deleted at cleanup.

  The key is read once per container and cached in a module global, the same pattern the
  Bedrock client used. The cold-start log shows `Fetched Gemini API key from Secrets
  Manager`; subsequent warm invocations do not, confirming the cache.

- Observed failure and evidence for its cause and fix

  **Symptom:** the browser showed `An error occurred: Request failed with status code 502`
  and nothing else.

  **Why 502 and not 500:** the handler catches exceptions and returns a 500 with a JSON
  body. A 502 means the function never produced a valid response at all, so the failure
  happened before my error handling could run.

  **Evidence:** CloudWatch, read without a filter, since an init error matches none of the
  usual filter terms.

```text
INIT_REPORT Init Duration: 161.57 ms  Phase: init  Status: error
    Error Type: Runtime.UserCodeSyntaxError
[ERROR] Runtime.UserCodeSyntaxError: Syntax error in module 'index':
    unterminated string literal (detected at line 297)
File "/var/task/index.py" Line 297
        raise BadRequest("request body must be a JSON
```

  **Cause:** the edit had been pasted into the file incompletely and the module was
  truncated mid-string, so Python could not import it.

  **Fix:** restored the file from Git and rebuilt the change in smaller pieces, verifying
  with `python3 -m py_compile` before each deploy.

  **Second, subtler failure found by the same check:** a later paste produced a file that
  compiled cleanly but had lost its final `return text` line. `py_compile` passed, because
  a function with no return statement is valid Python — it would simply have returned
  `None` and surfaced as "No response content from the model". Syntax checking proves a
  file parses, not that it is complete, so I also checked the last lines and the function
  count.

  **General lesson:** a failure in the Lambda's own code never reaches the user as a
  useful message. The frontend showed a bare 502; only `INIT_REPORT ... Status: error` in
  CloudWatch identified it. This is the deck's "isolate the cause from where it failed"
  table in practice — the symptom was at the browser, the cause was at module load, and
  nothing in between reported it.

- Results (for example Lambda logs)

  Cold start, broken down from the log timestamps:

  | Step | Time |
  |---|---|
  | Secrets Manager fetch | 456 ms |
  | Gemini API call | 905 ms |
  | Total duration | 3185.89 ms (init 340.04 ms) |

  Three Gemini calls in one session, same model:

  | Call | Input tokens | Output tokens | API call time | Lambda duration |
  |---|---|---|---|---|
  | 1 (cold) | 9 | 40 | 905 ms | 3185.89 ms |
  | 2 (warm) | 53 | 10 | 6,648 ms | 6651.76 ms |
  | 3 (warm) | 73 | 35 | 548 ms | 549.58 ms |

  All returned `finishReason: STOP` with correct answers.

  **Latency variance is the headline.** The same model on the same warm container took
  548 ms and 6,648 ms, a 12× spread unrelated to input size. Bedrock's three warm samples
  sat between 425 ms and 573 ms. At 6.6 s the app still worked, but API Gateway cuts off
  at 29 s, so a worse spike would surface as a gateway timeout — which is why the 25 s
  client timeout matters. For a production service this variance, not the unit price,
  would be the argument against the Gemini free tier.

  Token accounting is nearly identical for the same question: Bedrock 8 in / 43 out,
  Gemini 9 in / 40 out. Memory use rose slightly, 91 MB to 94 MB.

  Known wart: `Initialized Bedrock client in region: us-east-1` still appears on a Gemini
  cold start, because the client is constructed at the top of the handler before the
  provider branch. It is only an object with no network call, so the cost is negligible,
  but the log line is misleading. Moving the construction into the Bedrock branch would
  fix it.

- Restoration before Advanced 2 (final plan line and `Using model:`)

  Restored by setting `model_id = "us.amazon.nova-lite-v1:0"` and
  `gemini_secret_name = ""` in `terraform.tfvars`. No code was reverted.

  `Plan: 0 to add, 2 to change, 0 to destroy.`

  The two changes mirrored the enable exactly: the `secretsmanager:GetSecretValue`
  statement removed from the IAM policy, and `GEMINI_SECRET_ARN` set to null with
  `MODEL_ID` back to Nova Lite. `source_code_hash` did not change — `gemini.py` and the
  provider branch stay deployed but dormant, because the branch only fires on a `gemini-`
  prefix. Confirmed afterwards by `Using provider: bedrock` and
  `Using model: us.amazon.nova-lite-v1:0` in the logs, with a correct answer in the
  browser, and `terraform plan` reporting `No changes.`

  The Secrets Manager secret itself still exists and is deleted at final cleanup; it costs
  about USD 0.40 per month while stored.

### Advanced 2

<!-- Redact IDs and emails. Use the redacted STEP 3 command for plan excerpts. -->

- 2-1 criteria set before Green
  Four acceptance criteria, fixed before Green was built: zero errors across the canary
  run; warm mean latency no worse than twice the Blue control, i.e. about 1,140 ms,
  excluding any invocation reporting `Init Duration`; `stopReason` always `end_turn` and
  never `max_tokens`; and the answer a complete sentence describing LoRA. Blue control
  measured first: warm mean 570 ms, range 385-1,246 ms, 33-44 output tokens,
  `stopReason: end_turn` throughout.

- 2-1 Green change

- 2-1 final plan lines for alias, canary, switch and rollback
  Alias: `aws_lambda_alias.live` created with `function_version =
  coalesce(var.stable_version, aws_lambda_function.chat.version)`, the API Gateway
  integration repointed to `aws_lambda_alias.live.invoke_arn` and
  `aws_lambda_permission.api_gateway` given `qualifier = aws_lambda_alias.live.name`.
  Canary: `stable_version` pinned and `canary_weight = 0.1`, which adds a
  `routing_config` block with `additional_version_weights` through the `dynamic` block -
  `0 to add, 1 to change, 0 to destroy`. Switch: `stable_version` moved to the new
  version and `canary_weight` back to 0, which removes `routing_config` - again
  `0 to add, 1 to change, 0 to destroy`. Rollback: `stable_version` returned to the
  earlier version, the same single alias change.

  Every one of these is alias-only. The function itself is untouched, which is why
  rollback does not rebuild or redeploy code. A `lifecycle precondition` on the alias
  blocks a canary whose `stable_version` equals the latest version, so a weighted alias
  cannot be created that claims to split traffic while routing 100% to one version.

- 2-1 canary counts by version and observed differences
  Two rounds of 30 invocations, counting `ExecutedVersion`: 27 on version 1 and 3 on
  version 2 in each round. A 10% weight over 30 calls gives an expected 3, so both rounds
  landed on expectation. Routing is weighted per invocation rather than round-robin, so
  the split is only approximate over small samples - worth noting before reading much into
  a canary of this size.

- 2-1 switch or rollback decision and reason

- 2-1 rollback time

- 2-1 drift after changing the alias outside Terraform and how you reconciled it
  I changed the alias directly with `aws lambda update-alias`, moving `live` from version
  2 to version 1 outside Terraform. The next `terraform plan` detected the drift and
  proposed `2 -> 1` on `aws_lambda_alias.live.function_version`: Terraform read the real
  state, compared it to the configuration, and proposed restoring the configured value.
  Reconciled with `terraform apply`, after which a further plan reported `No changes`.

  The lesson is that out-of-band changes are not lost, they are silently reverted at the
  next apply. The configuration is the source of truth, so an emergency console fix that
  is never written back into the code will be undone by whoever applies next.

- 2-2 AI used and prompt
  GitHub Copilot agent mode in VS Code (Codespaces), Manual permissions, with
  `chat.tools.terminal.autoApprove` set to `{"terraform": false, "aws": false}` so every
  terraform and aws command required explicit approval. The prompt specified: Blue =
  version 3 (Nova Lite, `maxTokens` 512); Green = `maxTokens` 512 -> 16 in
  `simplechat/lambda/index.py`; canary via `stable_version = "3"` and
  `canary_weight = 0.1`; 30 invocations of the live alias counting `ExecutedVersion`; and
  the same four acceptance criteria as 2-1. It required a stop for approval before
  applying Green, before and after the canary, and before any switch or rollback. It
  prohibited `terraform destroy`, state commands, force-unlock, AWS settings changes, and
  account IDs, emails or tokens in reports.

- 2-2 deployment report and decision
  The agent edited `index.py` and `terraform.tfvars` (+3 -3 across two files), then
  reported verbatim:

  > Plan saved as `day7.tfplan`. Plan: 0 additions, 2 updates, 0 deletions; 35 resources
  > unchanged. Affected resources: `aws_lambda_function.chat` and `aws_lambda_alias.live`.
  > No replacements. Lambda: publish the Green code change (`maxTokens` 512 -> 16); the
  > plan showed the new version as computed. Alias: keep Blue version 3 primary and route
  > 10% to the new version.

  Decision: approved. The two updates were exactly what the change required - the function
  republishing with a new `source_code_hash`, and the alias gaining `routing_config`.
  Nothing destroyed, nothing replaced, `stable_version` pinned to 3 as instructed. The
  published version came out as 4.

- 2-2 canary report and decision
  The agent reported verbatim:

  > Measured 30 invocations of the live alias with "What is LoRA in one sentence?"

  | Version | Calls | Errors | Warm mean latency* | stopReason | Complete LoRA sentence |
  |---|---|---|---|---|---|
  | 3 (Blue) | 26 | 0 | 519.31 ms | `end_turn` (26/26) | 26/26 |
  | 4 (Green) | 4 | 0 | 393.02 ms | `max_tokens` (4/4) | 0/4 |

  > \* Excludes invocations with `Init Duration`; Blue had 25 warm samples and Green had
  > 3. Green met the latency limit of 1,140 ms and had zero errors, but failed the
  > no-truncation and complete-sentence criteria: all four answers were cut off.
  > Recommendation: do not promote Green; disable the canary and route traffic back to
  > version 3.

  Decision: rollback approved. Green passed on errors and latency - it was in fact 24%
  faster than Blue - but failed both quality criteria. I verified the claim against the
  raw CloudWatch output rather than taking the agent's table on trust: all four version 4
  responses show `"stopReason": "max_tokens"` with exactly 16 output tokens, and each
  answer stops mid-phrase ("...that enables efficient", "...that allows large", "...is a
  technique used in machine learning", "...that efficiently adapt"). Recomputing the warm
  means from the same logs reproduced the agent's figures to two decimal places.

- 2-2 switch report and decision
  No switch. The agent reported verbatim:

  > Plan: 0 additions, 1 update, 0 deletions; 36 resources unchanged. Affected resource:
  > `aws_lambda_alias.live`, with no replacement. Routing change: retain version 3 as
  > primary and remove the 10% weight to version 4. Version 4 remains published but
  > receives no traffic.

  Decision: rollback approved. The plan was alias-only, which is the property that makes
  versioned rollback cheap - no rebuild, no package upload, one attribute changed. A
  post-rollback invocation returned `ExecutedVersion` 3 with a complete LoRA sentence, and
  ten further invocations returned `10 3`. The Green code change stays in `index.py` and
  version 4 stays published, so a corrected attempt needs only a new publish, not a
  revert.

- 2-2 AI mistakes or rule violations and differences from 2-1
  One explicit rule violation: the agent ran `terraform state list` despite the prompt
  prohibiting state commands. It self-reported the violation afterwards and asked how to
  proceed; I chose to continue with state commands avoided, and it complied for the rest
  of the run. The command itself was read-only and harmless, but the approval gate had
  fired and I approved it without reading it closely - the human check caught nothing, and
  the agent's own disclosure is what surfaced it. The guardrail that held was the one with
  a person in front of it; the one written only in the prompt did not.

  One environment failure: the agent's first plan attempt failed because its shell had no
  AWS credentials. It inherits my IAM permissions but not my shell state, so the
  interactive SSO session was invisible to it until `AWS_PROFILE` was exported in
  `~/.bashrc`. It applied nothing, explicitly declined to fall back on the stale saved
  plan, and stopped to ask - the right failure mode.

  What worked: all three checkpoint reports had the same shape - plan counts, affected
  resources, whether anything was replaced, then the decision requested. That consistency
  is what made them quick to check against the plan output, and it is what the structured
  prompt bought.

  Differences from 2-1: the agent reached the same decision I would have, on the same
  evidence, in about six minutes against roughly an hour by hand. Its arithmetic was
  correct, it excluded cold starts and footnoted that it had, and it led its report with
  the quality failure rather than the favourable latency number.

  The real difference is in what the metrics alone would have shown a less careful
  reviewer: zero errors and a 24% latency improvement. Had the acceptance criteria been
  written as "no 5xx and latency within budget" - which is how most deployment gates are
  actually written - both the agent and I would have promoted a build that truncates every
  answer. The criteria did the work, not the reviewer and not the agent. Delegating the
  execution was safe here because the thing that catches a bad deploy was decided before
  the agent was given the task.

## Cleanup

<!-- Complete and push when done with AWS. If continuing beyond the deadline, record the planned cleanup date and update this section afterward. -->

- Cleanup status (done / scheduled, with date)
  Done, 2026-12-25. All resources destroyed, the state bucket deleted, and the Secrets
  Manager secret holding the Gemini API key removed separately with
  `aws secretsmanager delete-secret --force-delete-without-recovery` — it was created
  outside Terraform, so `destroy` did not remove it. Verified afterward that queries for
  Lambda functions, CloudFront distributions, S3 buckets, Secrets Manager secrets,
  Cognito user pools and API Gateway REST APIs matching this project all returned empty.

- Final `terraform destroy` line
  `Destroy complete! Resources: 37 destroyed.`
  (36 from the original stack plus `aws_lambda_alias.live` added in Advanced 2.
  `aws_cloudfront_distribution.website` took 3m17s; everything else finished in seconds.)

- Final state bucket deletion line (redact the account ID)
  `State bucket : simplechat-tfstate-<ACCOUNT_ID>-us-east-1`
  `State contains no managed resources.`
  Deleted via `./scripts/delete-state-bucket.sh`; `aws s3 ls` afterwards shows no tfstate
  bucket remaining.
