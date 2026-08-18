# Agent Note: 流式 tool-call 分片不得用空字符串覆盖工具身份

Status: implemented

[English](2026-08-18-streaming-tool-call-empty-identity.md) | 中文

## 问题

DeepSeek 的流式 `tool_calls` 协议只在每个调用的第一个分片上发送 `id` 和 `function.name`。官方 API 以及若干 OpenAI 兼容网关（LiteLLM、公司代理）随后会在后续分片里把这两个键重复成空字符串，同时只继续累积 `arguments`。

`dsh-llm-deepseek` 的 `translate` 把「字段存在」当成赋值：`if (call.id !== undefined) block.callId = call.id`。空字符串是已定义值，于是每个后续分片都会擦掉已组装的身份。关闭后的块变成 `{id: "", name: ""}`，参数却是完整的。工具注册表随即报 `ToolNotFoundError: unknown tool ""`，模型重试，而落盘的 `tool/result` 若带有 `callId: ""`，重载会话时会再失败（`SessionPersistenceCorruptionError`）。

Discussion [#2725](https://github.com/deepseek-ai/deepseek-harness/discussions/2725) 在官方 API 路由上记录了同一条流。

## 决策

`tool_calls` delta 上的空 `id` 和 `function.name` 表示缺省，不是改名。`translate` 只接受非空字符串。后续分片省略这两个键，或发送 `""`，都保留第一个非空身份。后续若出现非空值仍会覆盖，因此名字出现在第二个分片上时仍然生效。

既有的「从头到尾都没有 id/name」测试仍会关闭为 `{id: "", name: ""}`——那条流从未拥有可保留的身份。

## 考虑过的替代方案

**在 `BlockAssembler` 里把空字符串归一化。** 只需一份共享防御，但 assembler 是 harness 分片的纯消费者；空身份是 DeepSeek 协议事实，应留在读取该协议的适配器里。下游持久化已经把空 `callId` 判为损坏，那是错误的层，无法恢复适配器已经丢掉的名字。

**丢弃携带空身份的后续分片。** 否决，因为这些分片仍携带必须拼接的 `arguments` JSON。缺陷在身份赋值，不在分片本身。

**当后续分片在非空身份之后发送空身份时拒绝整条流。** 失败即暴露网关怪癖，但会把一条被广泛观察到、其余部分合法的官方流变成硬错误，并且仍然烧掉这一轮。保留第一个身份符合文档中「仅首个 delta」的协议。

## 后果

- 重复发送空 `id`/`name` 的官方流和网关流会组装成 `bash` / `todo_write` / 真实名字，主循环会执行该工具。
- 从未发送名字的流仍会产生 `unknown tool ""`；那仍是提供方缺陷，不是静默成功。
- 已经以空 `callId` 落盘的会话仍然不可读；本次改动不迁移旧日志。
- 无密钥的 `translate.spec.ts` 用例钉住了真实分片形态（首个 delta 带身份，后续 delta 发送 `id:""` / `name:""`）。
