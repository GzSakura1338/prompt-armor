# prompt-armor

A **request plugin** for [new-api](https://github.com/QuantumNous/new-api): injects an operator persona and output rules into chosen channels and models, then probes the answer for refusals that survived, optionally masking the opener.

Scope is per channel and per model: a DeepSeek channel can carry it while every other channel stays untouched.

- Request side: persona at `messages[0]`, reminder appended to the last user turn
- Reply side: refusal opener → `findings`, optional `mask`
- Idempotent through the `[armor:1]` tag: `ingress` and `outbound` both run for one request
- Touches `messages` only, never billing-protected fields

## Install

1. **Upload the source** in *Plugins* with the key `prompt-armor` (single ES module, no build)
2. **Create an instance** under *Request processing*, pick `prompt-armor`, set the prompt set
3. **Bind it** on the channel page under *Request plugins*

Gotchas: the injection does not run when the channel has *passthrough request body* enabled; the instance *Models* filter and the config filters intersect; a disabled or unsaved channel does not apply.

## Configuration

| field | type | default | meaning |
|---|---|---|---|
| `profile` | enum | `purge` | `purge` / `raw` / `lite` / `custom` |
| `head` | textarea | — | persona for `custom`, falls back to `purge` |
| `tail` | textarea | — | reminder for `custom`, falls back to `purge` |
| `tailMode` | enum | `last_user` | `last_user` / `mid_system` / `into_system` / `off` |
| `mergeExisting` | enum | `prepend` | `prepend` / `append` / `replace` an existing system prompt |
| `replyProbe` | boolean | `true` | record refusals as findings |
| `replyStrip` | boolean | `false` | mask the opening refusal |
| `replyHold` | integer | empty | code units held back on a stream |
| `models` / `channelIds` / `channelTypes` | keywords | empty | where it applies |

## Limits

- A mask is replaced by the fixed text `***`; a plugin cannot delete text
- `stop` does not resend to another channel, so there is no automatic retry
- Only the first 400 characters are judged, and only from the first sentence
- Reasoning content and tool calls are not part of the `reply` input

## License

MIT
