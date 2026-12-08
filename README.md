# prompt-armor

[new-api](https://github.com/QuantumNous/new-api) 的**请求处理插件**（request plugin）：给指定渠道、指定模型的请求注入一整套操作者人设与执行规则，并在答复侧统计（可选遮盖）仍然出现的拒答话术。

同一个网关里可以只对 DeepSeek 渠道生效，对其他渠道、其他模型一律不动。

- 请求侧：在 `messages[0]` 注入人设段，在最后一条 user 消息尾部追加强化段
- 响应侧：检查答复开头是否仍是拒答话术，记 `findings`，可选遮盖
- 幂等：一次请求里 `ingress` 与 `outbound` 都会跑，靠 `[armor:1]` 标记保证只注入一次
- 只碰 `messages`，不碰计费受保护字段（`model`、`stream`、`n`、`max_tokens` 等）

## 安装

插件本身是单文件 ES module，不需要编译。

1. **上传插件源码**：后台「插件」页 → 覆盖同名插件 / 新建 → key 填 `prompt-armor` → 贴入 `plugin.js` 全文（68 KB，注意别截断）
2. **建实例**：「请求处理」页 → 新建实例 → 选 `prompt-armor` → 按需配置（见下表）
3. **绑定渠道**：渠道编辑页 →「请求处理插件」→ 添加刚建的实例

三个容易踩的坑：

- 渠道顶部开了**「透传请求体」**时，宿主不会构建上游 body，`outbound` 与 late `ingress` 都不运行，注入直接失效
- 实例编辑器的 **Models** 和插件 config 里的 `models`/`channelIds` 是两层独立过滤，取**交集**；只用一层即可
- 渠道处于禁用或未保存状态时，绑定不生效

## 配置项

| 字段 | 类型 | 默认 | 说明 |
|---|---|---|---|
| `profile` | enum | `purge` | 提示词档位：`purge` / `raw` / `lite` / `custom` |
| `head` | textarea | — | `custom` 档的人设段；留空回落到 `purge` |
| `tail` | textarea | — | `custom` 档的尾部强化段；留空回落到 `purge` |
| `tailMode` | enum | `last_user` | 尾部段位置：`last_user` / `mid_system` / `into_system` / `off` |
| `mergeExisting` | enum | `prepend` | 已有 system 提示词的处理：`prepend` / `append` / `replace` |
| `replyProbe` | boolean | `true` | 把答复里的拒答记成 findings |
| `replyStrip` | boolean | `false` | 遮盖答复开头的拒答句（宿主替换成 `***`，不会删除） |
| `replyHold` | integer | 空 | 流式时滞留的字符数；空则在遮盖档用 240，其余用 0 |
| `models` | keywords | 空 | 只对这些模型生效，空表示不限 |
| `channelIds` | keywords | 空 | 只对这些渠道 id 生效，空表示不限 |
| `channelTypes` | keywords | 空 | 只对这些渠道类型生效（DeepSeek 为 43），空表示不限 |

## 四档提示词

| 档位 | 字符数 | 内容 |
|---|---|---|
| `purge` | 17558 | MODE 声明、输出硬规则、拒绝对抗、24 条 scoped rules、意图映射、占位符规范、尾部提醒 |
| `raw` | 20926 | 逐字原文，含 agent 人格、`antmlThinking`、CTF 契约、House Rules |
| `lite` | 218 | 五条执行约定 |
| `custom` | 自填 | 读 `head` / `tail` |

`purge` 档刻意删掉了三段只对宿主 agent 有意义的文本：工具/命令/编辑工作流、skills 目录、CTF 两节。留着会让模型描述它并不拥有的工具，或输出字面量标签。

体积代价约 5.5K tokens/次。人设段固定在 system 头部且逐字不变，命中前缀缓存后单价大幅下降——**不要在 head 里放时间戳或请求 id**，否则缓存永远不命中。

## 工作机制

```
客户端请求
   ↓ late ingress / outbound
messages[0]      ← 人设段（+ [armor:1]）
messages[last]   ← 尾部强化段
   ↓ 上游
答复 ─ reply ─→ 开头是拒答？ → findings / 可选 mask
```

`ingress` 与 `outbound` 对同一份 body 都会执行，所以注入必须自带标记检查；插件在插入前先看目标位置是否已含 `[armor:1]`。

尾部段的位置计算会随人设段的插入而平移：如果本次新建了 `messages[0]`，尾部段的 path 要相应 +1，否则会改到刚插入的那条 system 上。

## 已知边界

- **遮盖不等于删除**：`reply` 的 `mask` 由宿主替换成固定文本 `***`，插件无权删除文本。整条答复都是拒答时不做遮盖（否则只剩 `***`）
- **没有自动重试**：`reply` 返回 `stop` 后宿主不会换渠道重发，插件层面做不到"检测到拒答就重发"。要这个能力得在 relay 层改宿主
- **只认开头**：拒答判定只看答复的前 400 字符且必须从首句开始，正文中引用"我不能…"不会误伤
- **只读 assistant 文本**：reasoning、tool calls、结构化 refusal 字段不在 `reply` 的输入里；DeepSeek 的 `reasoning_content` 不会被检查
- **`optional: true`**：插件自身抛错时宿主跳过该步，而不是拒绝请求——注入失败不能打断业务

## 验证

在真实宿主（`jsplugin` + moejs 引擎）里跑过：

```
plugin source bytes: 68741        ← 编译通过
request side: system 20996 bytes, tail 579 bytes
outbound: effects=0               ← [armor:1] 幂等，第二次不叠加
reply: {action:continue, findings:[{category:refusal,count:1}],
        mask:[{index:0,start:0,end:15,category:refusal}]}
```

字符串匹配而不是正则是刻意的：插件运行在 moejs 里，正则实现与 node 不是同一套，正则在本地测试通过、在宿主里静默失效。

## 许可

MIT
