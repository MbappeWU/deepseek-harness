# Agent Note: 非字符串或空的本地文件系统路径抛出 FsError

Status: implemented

[English](2026-08-18-fs-local-nonstring-path.md) | 中文

## 问题

`dsh-fs-local` 已经用 `FsError` `FS_NOT_FOUND` 和消息 `file_path must be a non-empty string` 拒绝空或仅空白路径。`resolveLocalTarget` 和 `LocalFileSystem.lstat` 把该检查写成 `path.trim().length === 0`。一个 Creator 模式的 `cordis_run` 插件用未定义路径调用了 `writeText`；`dsh-fs-sandbox` 的 `checkedTarget` 把 `target.displayPath` 转发给 `resolve`，`path.trim` 抛出 `TypeError: Cannot read properties of undefined (reading 'trim')`，被拒绝的宿主 Promise 从 host-runner 服务 façade 逃逸为 `unhandledRejection`。进程启动之后，`installFailLoud` 会把每一次这样的拒绝标成 `fatal load failure` 并退出 `dsh web` 进程。

`resolveLocalTarget` 的 JSDoc 已经把空和仅空白输入命名为 `FS_NOT_FOUND`。`undefined`、`null` 和其他非字符串必须走同一失败，因为动态插件是无类型的 JavaScript 调用方，不是带类型的同进程 TypeScript 边界。

## 决策

`requireNonEmptyPath` 是 `dsh-fs-local` 里唯一的路径谓词。当值不是字符串，或去掉空白后为空时，它抛出 `FsError` `FS_NOT_FOUND`，消息为 `file_path must be a non-empty string`。`resolveLocalTarget` 和 `lstat` 调用它。不存在专门的非法参数 `FsErrorCode`；空路径本来就使用 `FS_NOT_FOUND`。

`dsh-cordis-host-runner` 的 `guardedService` 仍会把被拒绝的宿主领域 Promise 转发给正在等待的插件。它还会挂上一个日志处理器，使未等待的插件调用不会变成导致进程退出的 `unhandledRejection`。启动期 loader 失败仍走 `installFailLoud`。守卫违规仍走 `reportFailure` / `steerGuardFailure`。服务错误不是守卫违规。

## 考虑过的替代方案

**新增 `FS_INVALID_ARGS`。** 否决，因为该包没有这个错误码，而且空路径约定已经用 `FS_NOT_FOUND` 和这条精确消息。新错误码会把同一种用户可见失败拆成两种。

**只在 `dsh-tool-fs` 里校验。** 否决，因为这次线上崩溃从未进入面向模型的工具。插件是通过 host-runner façade 调用 `ctx.fs.writeText` 的。

**用 `String(path)` 强制转换。** 否决，因为 `undefined` 会变成路径 `"undefined"`，可能创建或覆盖真实文件。

**在 `installFailLoud` 里把启动后的每一次 `unhandledRejection` 都当成非致命。** 否决，因为该钩子存在的目的就是对真正的迟发插件初始化拒绝失败即暴露；放宽它会掩盖启动缺陷。代表不受信任的插件代码去调服务的是 host-runner。

**把服务拒绝路由进 `steerGuardFailure`。** 否决，因为 `writeText` 抛出的 `FsError` 是正常的提供方失败，不是沙箱 façade 的守卫拒绝。

## 后果

- `resolve(undefined)`、`resolve(null)`、`resolve('')`，以及 `lstat` 上的同样取值，都会抛出 `FsError` `FS_NOT_FOUND`，而绝不会抛出 `TypeError`。
- `displayPath` 缺失的 workspace-write `writeText` 现在会在 `resolve` 里以同样方式失败，而不会在 `trim` 上把宿主打崩。
- 动态插件如果不 await 被拒绝的注入服务 Promise，不再会杀死 `dsh web`。该拒绝会记到 stderr；正在 await 的 `apply` 仍会让 `cordis_run` 以 `host-half-failed` 失败。
- 已经传入字符串路径的会话和工具保持不变。
- `fs-local` 的无密钥测试把 `undefined` / `null` / `''` 钉成 `FsError` 而不是 `TypeError`。host-runner façade 测试钉住：未等待的服务拒绝不是 `unhandledRejection`，已等待的拒绝仍然 reject。
