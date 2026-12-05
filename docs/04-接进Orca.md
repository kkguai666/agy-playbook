# 04 · 接进 Orca

## 查看账号状态

```bash
orca account list --json | jq '.result.antigravity'
```

```json
{
  "accounts": [],
  "activeAccountId": null,
  "selectedAccountId": null,
  "currentAccount": {
    "email": null,
    "subject": null,
    "authMethod": "consumer",
    "identityKnown": false,
    "expiresIn": 805895
  },
  "agyInstalled": true,
  "chatUsesAgy": true,
  "chatAgySignedOut": false,
  "chatAgyVersion": "1.5.25"
}
```

关键字段：

- `agyInstalled: true` — 本机装了 agy
- `chatAgySignedOut: false` — agy 已登录
- `expiresIn` — OAuth token 剩余秒数（约 9 天，会自动刷新）

---

## 保存账号到 Orca

**Antigravity 账号不能用 `orca account add`**：

```console
$ orca account add --agent antigravity
Unsupported --agent "antigravity". Use "claude", "codex", "opencode", or "devin".
```

`orca account add` 的帮助里写得很清楚：

> 原文：Antigravity 账号只能从当前 `agy` 的登录状态保存，入口在 Orca 设置里的 AI Provider Accounts（AI 供应商账号）。

所以只能在 **Orca → Settings → AI Provider Accounts → Antigravity** 里，
从当前 `agy` 的登录状态保存。这一步是 GUI 操作，没法用 CLI 代替。

> 如果只是想用，不做「多账号切换」，其实**不保存也能用**——
> bot 直接跑 agy，用的是系统里当前的登录态。

---

## 确认 bot 能跑

Orca bot 走的是 `orca orchestration send`。发一条测试：

```bash
orca orchestration send --to "bot:<你的 bot 名>" --chat new --type question \
  --subject "自检" --body "Reply with exactly: BOTOK"
```

回执会告诉你状态：

```
messageId=msg_xxxxxxxx
Next: <bot 名> answers you by mail, which wakes you; your owner sees the answer on its card...
```

回复以 agent mail 形式回来：

```
──── From: ORCA_SESSION_ID:... (status) ────
Subject: Re: 自检
BOTOK
```

---

## 常见回执含义

| 回执 | 含义 |
|---|---|
| `answers you by mail` | 正常，等它回 |
| `stopped at its usage limit, so this is queued` | 该 bot 的 chat 到额度上限了，排队中 |
| `Delivered, not read yet` | 消息已投递，agent 还没读 |
| `recipient_delivery_held` | agent 状态不允许接收输入，消息在等 |

---

## 用 terminal 直接测（绕过 bot）

如果想确认是 agy 本身的问题还是 Orca 的问题，直接在 shell 里跑：

```bash
agy -p "Reply exactly: OK"
```

这条通、bot 不通 → 是 Orca 侧的问题（模型配置、额度、会话状态）。
这条就不通 → 是 agy / 网络 / 账号的问题，先看 [03-地区与节点](03-地区与节点.md)。
