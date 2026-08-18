# Agent Note: Local filesystem paths that are not non-empty strings throw FsError

Status: implemented

English | [中文](2026-08-18-fs-local-nonstring-path.zh.md)

## Problem

`dsh-fs-local` already rejects an empty or whitespace-only path with `FsError` `FS_NOT_FOUND` and the message `file_path must be a non-empty string`. `resolveLocalTarget` and `LocalFileSystem.lstat` implement that check as `path.trim().length === 0`. A Creator-mode `cordis_run` plugin called `writeText` with an undefined path; `dsh-fs-sandbox` `checkedTarget` forwarded `target.displayPath` into `resolve`, `path.trim` threw `TypeError: Cannot read properties of undefined (reading 'trim')`, and the rejected host Promise escaped the host-runner service façade as an `unhandledRejection`. After boot, `installFailLoud` labels every such rejection `fatal load failure` and exits the `dsh web` process.

The JSDoc on `resolveLocalTarget` already names empty and whitespace-only input as `FS_NOT_FOUND`. `undefined`, `null`, and other non-strings must share that failure, because a dynamic plugin is an untyped JavaScript caller, not a typed same-process TypeScript boundary.

## Decision

`requireNonEmptyPath` is the single path predicate in `dsh-fs-local`. It throws `FsError` `FS_NOT_FOUND` with message `file_path must be a non-empty string` when the value is not a string or the trimmed string is empty. `resolveLocalTarget` and `lstat` call it. There is no dedicated invalid-args `FsErrorCode`; empty paths already used `FS_NOT_FOUND`.

`guardedService` in `dsh-cordis-host-runner` still forwards a rejected host-realm Promise to an awaiting plugin. It also attaches a logging handler so a fire-and-forget plugin call cannot become a process-fatal `unhandledRejection`. Boot-time loader failures still go through `installFailLoud`. Guard violations still go through `reportFailure` / `steerGuardFailure`. A service error is not a guard violation.

## Alternatives considered

**Add `FS_INVALID_ARGS`.** Rejected because the package has no such code and the empty-path contract already uses `FS_NOT_FOUND` with this exact message. A new code would split one user-visible failure.

**Validate only in `dsh-tool-fs`.** Rejected because the live crash never entered a model-facing tool. The plugin called `ctx.fs.writeText` through the host-runner façade.

**Coerce with `String(path)`.** Rejected because `undefined` would become the path `"undefined"` and could create or overwrite a real file.

**Treat every post-boot `unhandledRejection` as non-fatal in `installFailLoud`.** Rejected because that hook exists to fail loud on genuine late plugin-init rejections; widening it would hide boot defects. The host-runner is the layer that called the service on behalf of untrusted plugin code.

**Route the service rejection through `steerGuardFailure`.** Rejected because an `FsError` from `writeText` is a normal provider failure, not a sandbox-façade guard rejection.

## Consequences

- `resolve(undefined)`, `resolve(null)`, `resolve('')`, and the same values on `lstat` throw `FsError` `FS_NOT_FOUND` and never `TypeError`.
- A workspace-write `writeText` whose `displayPath` is missing now fails the same way inside `resolve` instead of crashing the host on `trim`.
- A dynamic plugin that does not await a rejected injected-service Promise no longer kills `dsh web`. The rejection is logged on stderr; an awaiting `apply` still fails `cordis_run` as `host-half-failed`.
- Sessions and tools that already passed a string path are unchanged.
- Keyless tests in `fs-local` pin `undefined` / `null` / `''` as `FsError` and not `TypeError`. The host-runner façade test pins that an unawaited service rejection is not an `unhandledRejection` and that an awaited one still rejects.
