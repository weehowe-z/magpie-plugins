# MiniMax-M4 endpoint limit probes — 2026-12-08

Endpoint: `https://agent.minimax.cn/mavis/api/v1/llm/v1/messages` (MiniMax Code, China site), model `MiniMax-M4`.
The requests went through the plugin's own loader (`packages/minimax` `auth.loader`) with the account already signed in. No credential appears in this log.

## Method

- Body: Anthropic messages — `{ model, max_tokens, output_config: { effort: "low" }, messages: [{ role: "user", content: <UNIT repeated N times> + "\n\nReply with the single word: ok" }] }`.
- `UNIT` = `"The quick brown fox jumps over the lazy dog. "` (44 characters).
- Input accounting: `total_input = usage.input_tokens + usage.cache_read_input_tokens + usage.cache_creation_input_tokens`. A refused request returns no `usage`.
- Token model: `total_input = 206 + 10 × repeats`. Every accepted probe's `usage` matched the prediction exactly.

## Calibration (max_tokens 16)

| repeats | status | input_tokens | cache_read_input_tokens | total_input | output_tokens |
|---|---|---|---|---|---|
| 2,000 | 200 | 2,158 | 18,048 | 20,206 | 2 |
| 2,000 | 200 | 2 | 20,204 | 20,206 | 2 |

## Input probes (max_tokens 16)

| repeats | predicted input | status | total_input (usage) | output_tokens | error |
|---|---|---|---|---|---|
| 98,981 | 990,016 | 200 | 990,016 | 2 | |
| 100,030 | 1,000,506 | 200 | 1,000,506 | 2 | |
| 102,433 | 1,024,536 | 200 | 1,024,536 | 2 | |
| 103,634 | 1,036,546 | 200 | 1,036,546 | 2 | |
| 104,235 | 1,042,556 | 200 | 1,042,556 | 10 | |
| 104,535 | 1,045,556 | 200 | 1,045,556 | 10 | |
| 104,685 | 1,047,056 | 200 | 1,047,056 | 10 | |
| 104,760 | 1,047,806 | 200 | 1,047,806 | 2 | |
| 104,798 | 1,048,186 | 200 | 1,048,186 | 11 | |
| 104,817 | 1,048,376 | 200 | 1,048,376 | 10 | |
| 104,826 | 1,048,466 | 200 | 1,048,466 | 10 | |
| 104,831 | 1,048,516 | 200 | 1,048,516 | 10 | |
| 104,833 | 1,048,536 | 200 | 1,048,536 | 2 | |
| 104,834 | 1,048,546 | 400 | — | — | invalid params, context window exceeds limit (2013) |
| 104,836 | 1,048,566 | 400 | — | — | invalid params, context window exceeds limit (2013) |
| 379,982 | 3,800,026 | 400 | — | — | invalid params, context window exceeds limit (2013) |

The last row was an early probe whose size had been mis-scaled: its calibration had ignored `cache_read_input_tokens`, so a request meant to be about 410,000 tokens was about 3.8M.

## Output probes (input 1,206 tokens)

| max_tokens | status | output_tokens | error |
|---|---|---|---|
| 1,000,000 | 400 | — | invalid params, model[MiniMax-M4] does not support max tokens > 262144 (2013) |
| 600,000 | 400 | — | invalid params, model[MiniMax-M4] does not support max tokens > 262144 (2013) |
| 524,289 | 400 | — | invalid params, model[MiniMax-M4] does not support max tokens > 262144 (2013) |
| 524,288 | 400 | — | invalid params, model[MiniMax-M4] does not support max tokens > 262144 (2013) |
| 262,145 | 400 | — | invalid params, model[MiniMax-M4] does not support max tokens > 262144 (2013) |
| 262,144 | 200 | 2 | |
| 128,001 | 200 | 2 | |
| 128,000 | 200 | 2 | |

## Result

- Largest accepted input: **1,048,536** tokens, with `max_tokens: 16`. Smallest refused: **1,048,546**. The probe step is 10 tokens, so the input cap is in **[1,048,536, 1,048,545]**.
- Output cap: **262,144** exactly (262,145 refused, 262,144 accepted).

## Not established

- Whether `max_tokens` counts against the input cap: every boundary probe used `max_tokens: 16`, so the gap between 1,048,536 and 2^20 (1,048,576) is not separated into "`max_tokens` counted" and "a fixed reserve".
- Whether the output cap still holds when the input is near the input cap; the output probes used a 1,206-token input.
- A refused request returns no `usage`, so the server's own count for the refused sizes is not reported.
- Two early probes aimed at about 395,000 input tokens were sent, but their output was lost when the run was cancelled; they are not counted here. One attempt aborted before sending anything.

## Context

- MiniMax Code's live model config (`GET /mavis/api/v1/models`) declares `MiniMax-M4` at `limit: { context: 400000, output: 128000 }`, with `context_window_options: [400000, 1000000]` and `context_window_option_hints: { "1000000": "higher_usage" }`.
- MiniMax's public docs list M4 with a 1,000,000-token context window and say the maximum token count is the total of input and output. The endpoint measured here accepts more input than that.
