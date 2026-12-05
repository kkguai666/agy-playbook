# Antigravity 账号接入与验证 · 实战笔记

Orca bot（agent=antigravity）换用另一个有 **Google AI Pro** 资格的 Google 账号的完整流程。

**实测环境**：Windows 11 · Orca · Antigravity CLI (`agy`) 1.5.25 · Clash Verge · 2026-12-06

---

## 一句话结论

换号本身不难（删凭据 + OAuth），真正的坑是 **Google 账号验证（强制扫码）** 和 **出口 IP 被判定为不支持地区**。两关过了就能用。

| 关卡 | 现象 | 解法 |
|---|---|---|
| 换号 | `agy` 没有 login/logout | 删 Windows 凭据后重跑 |
| 账号验证 | `403 VALIDATION_REQUIRED` | 用扩展把扫码降级成短信 |
| 地区限制 | `400 User location is not supported` | 换出口 IP，不是换国家 |

---

## 目录

| 文档 | 内容 |
|---|---|
| [docs/01-换号.md](docs/01-换号.md) | 删凭据、OAuth 授权、粘 code |
| [docs/02-过账号验证.md](docs/02-过账号验证.md) | 扫码降级短信的完整步骤 |
| [docs/03-地区与节点.md](docs/03-地区与节点.md) | 哪些 IP 能用、怎么排查、Clash 切节点 |
| [docs/04-接进Orca.md](docs/04-接进Orca.md) | 账号保存、bot 连通性自检 |
| [docs/05-档位与额度.md](docs/05-档位与额度.md) | Pro 有什么、没有什么 |
| [docs/06-踩坑清单.md](docs/06-踩坑清单.md) | 七条，按踩到顺序 |

---

## 快速开始

```bash
# 1. 看现状
agy usage
agy models

# 2. 换号
cmdkey /delete:LegacyGeneric:target=gemini:antigravity
agy                      # 选 1. Google OAuth，浏览器授权，粘 code

# 3. 若报 VALIDATION_REQUIRED → 看 docs/02
# 4. 若报 User location is not supported → 看 docs/03
```

---

## 免责声明

本文档记录一次真实操作与踩坑。涉及删除 Windows 凭据、修改 Clash 节点、启动带调试端口的浏览器，
请先理解再执行。Google 的验证流程和地区判定策略可能随时变化，本文结论基于 2026-12-06 的实测版本。
