# Agent Note: Streaming tool-call fragments must not overwrite identity with empty strings

Status: implemented

English | [中文](2026-08-18-streaming-tool-call-empty-identity.zh.md)

## Problem

DeepSeek's streaming `tool_calls` protocol sends `id` and `function.name` on the first fragment of each call. The official API and several OpenAI-compatible gateways (LiteLLM, company proxies) then repeat those keys on later fragments as empty strings while only `arguments` accumulates.

`dsh-llm-deepseek`'s `translate` treated field presence as an assignment: `if (call.id !== undefined) block.callId = call.id`. An empty string is defined, so each later fragment wiped the assembled identity. The closed block was `{id: "", name: ""}` with intact arguments. The tool registry then failed as `ToolNotFoundError: unknown tool ""`, the model retried, and persisted `tool/result` events with `callId: ""` later failed session reload (`SessionPersistenceCorruptionError`).

Discussion [#2725](https://github.com/deepseek-ai/deepseek-harness/discussions/2725) records the same stream on the official API route.

## Decision

Empty `id` and `function.name` on a `tool_calls` delta are absence, not a rename. `translate` assigns only a non-empty string. A later fragment that omits the keys, or sends `""`, keeps the first non-empty identity. A later non-empty value still overwrites, so a name that arrives on the second fragment still lands.

The existing test that never receives id or name still closes as `{id: "", name: ""}` — that stream never had an identity to keep.

## Alternatives considered

**Normalize empty strings in `BlockAssembler`.** One shared defense, but the assembler is a pure consumer of harness chunks; the empty identity is a DeepSeek wire fact and belongs in the adapter that reads that wire. Downstream persistence already rejects empty `callId` as corrupt, which is the wrong layer to recover a name the adapter already discarded.

**Drop later fragments that carry empty identity.** Rejected because those fragments still carry `arguments` JSON that must concatenate. The defect is identity assignment, not the fragment itself.

**Refuse the stream when a later fragment sends empty identity after a non-empty one.** Fail-loud would surface the gateway quirk, but it turns a widely observed, otherwise-valid official stream into a hard error and still burns the turn. Keeping the first identity matches the documented "first delta only" protocol.

## Consequences

- Official and gateway streams that repeat empty `id`/`name` assemble as `bash` / `todo_write` / the real name, and the loop executes the tool.
- A stream that never sends a name still produces `unknown tool ""`; that remains a provider defect, not a silent success.
- Sessions already persisted with empty `callId` stay unreadable; this change does not migrate old logs.
- The keyless `translate.spec.ts` case pins the live fragment shape (first delta has identity, later deltas send `id:""` / `name:""`).
