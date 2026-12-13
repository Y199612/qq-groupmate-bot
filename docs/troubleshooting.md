# Troubleshooting

All entries are real pitfalls hit during actual deployment, recorded as "symptom → cause → fix".

## 1. NapCat container exits silently

- Symptom: the container exits shortly after starting, with almost no log output.
- Cause: NapCat needs an interactive terminal; without stdin/tty it exits silently. Some community mirror images also need output redirection to stay up.
- Fix: add `stdin_open: true` and `tty: true` to the napcat service in compose. If it still fails, change the image source and read the image's own notes first.

## 2. The provider key field must be a list

- Symptom: a newly added model provider errors on every call with `AttributeError: 'str' object has no attribute 'copy'`, then silently falls back to another model. The bot still replies, so it looks fine, but the new model is never actually used.
- Cause: when hand-editing `cmd_config.json`, the key was written as a string; AstrBot handles it internally as a list.
- Fix: write the key as a list, `["your-api-key"]`, copying the format of an existing provider. After changing it, check the logs to confirm the new provider is selected as default — don't just check whether the bot replies.

## 3. Thinking content leaks into the group

- Symptom: the bot's replies include the model's reasoning process.
- Cause: the model response carries `reasoning_content`, and AstrBot's "show reasoning" toggle being off doesn't stop it — when the upstream splices thinking into the body text, the framework cannot tell them apart.
- Fix: turn thinking off at the source. Add `{"thinking": {"type": "disabled"}}` to the provider's `custom_extra_body`; verified to bring thinking length to zero with normal body text. Group chat doesn't need deep thinking anyway, and it saves tokens and time.

## 4. Replies start with a #number

- Symptom: replies look like "#9 here I am, 1+1=2".
- Cause: the joining-in plugin numbers context messages (#1, #2, ...), and the model learns to prefix its own replies with a number too.
- Fix: add a line to the persona: "Do not start replies with a #number; the #numbers in context are just message sequence numbers — do not imitate them."

## 5. LivingMemory stores zero memories

- Symptom: the long-term memory plugin is installed but the database has 0 entries, and logs show embedding connection refused (connecting to a default localhost port).
- Cause: the embedding provider config field name was wrong. The plugin reads `embedding_api_base`; writing `api_base` has no effect, so it keeps connecting to the default address.
- Fix: correct the field name to point at your embedding service (e.g. local Ollama bge-m3), verify it returns vectors, then restart. Note memories are written by reflection after a certain number of chat rounds, so checking the database immediately after fixing still shows empty — chat a while first.

## 6. Default provider empty, silently falling back

- Symptom: you think model A is in use, but reply quality/speed don't match.
- Cause: the agent's default provider was never set (empty), so the framework silently falls back to some provider in the pool.
- Fix: set the default provider explicitly and order the fallbacks. After every model change, check the log line "Selected ... as default chat model provider".

## 7. Slow models are unusable in group chat

- Symptom: a model answers well, but the group waits forever for a reply.
- Cause: upstream queueing/instability; single replies take tens of seconds or time out. Group chat rhythm can't wait.
- Fix: benchmark before choosing: ask several candidates the same questions and compare correctness, latency, and token usage. Pick a stable model under 5 seconds per reply for the main role; slow ones only suit offline scenarios.

## 8. Free image APIs change without notice

- Symptom: image generation suddenly stops working, or moderation strictness changes.
- Cause: free image APIs adjust policy at any time (e.g. start requiring a key, tighten moderation).
- Fix: make image generation replaceable: keep trigger words and call logic, swap the endpoint when it dies. Don't promise things like "no moderation" in the persona or publicity.

## 9. QQ login risk control

- Symptom: after logging in from a changed IP, verification is required or the account gets restricted.
- Cause: unofficial protocol plus device-fingerprint/IP changes.
- Fix: fixed MAC, keep the login IP as stable as possible, use a spare account. If it does get banned, switch accounts and log in again; persona and memory live on the AstrBot side and are unaffected.
