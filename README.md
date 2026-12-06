# 破甲中转站 · 破甲助手（pojia）

破甲助手 / 破甲中转站 / 破甲满血 —— 一个 `base_url` 打通 GPT / Claude / Gemini / Grok / DeepSeek，Windows 桌面客户端 + 统一 API 中继。

> 破甲中转站 · 破甲助手下载 · 破甲满血 · pojia · AI 中转站

## 两件事别混

| | 破甲助手（桌面端） | 破甲中转站（API） |
|---|---|---|
| 是什么 | Windows 的客户端工作台，管技能、客户端配置、本地代理与诊断 | HTTP 端点，回答模型请求 |
| 装在哪 | 本机 | 不用装，填 base_url |
| 计费 | 桌面授权 | 按量计费，与授权分开 |

桌面授权不包含 API 额度，两边分别算。

## 接入三步

1. 下载并安装桌面端；
2. 在中转站生成 API Key（只显示一次）；
3. 把客户端 base_url 指向中转站，模型名填账号里已启用的那个。

```bash
# OpenAI 兼容：base 带 /v1
curl https://ai.tt2066.top/v1/models -H "Authorization: Bearer $RELAY_KEY"

# Anthropic 兼容（Claude Code）：base 不带 /v1
export ANTHROPIC_BASE_URL=https://ai.tt2066.top
export ANTHROPIC_AUTH_TOKEN=$RELAY_KEY
```

## 常见问题

**Q：base_url 填到哪？**
OpenAI 兼容填 `https://ai.tt2066.top/v1`；Anthropic 兼容填 `https://ai.tt2066.top`。两套约定相反，抄错就是 404。

**Q：403 是什么？**
模型没在账号里启用，或该 Key 没有这个模型权限。

**Q：能开多个 Key 吗？**
可以，按项目分开建，泄露时只吊销那一个。

## 相关

- [AI 中转站接入文档](https://kuku-momo.github.io/ai-relay/)
- [Claude Code 配置脚本](https://kuku-momo.github.io/claude-code-relay-config/)
- [中转站测速脚本](https://kuku-momo.github.io/api-relay-benchmark/)
- 服务入口：[ai.tt2066.top](https://ai.tt2066.top/) · 官方指南：[ai.tt2066.top/guide/](https://ai.tt2066.top/guide/)
