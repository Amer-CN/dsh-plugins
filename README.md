# Amer-CN 的 DSH 插件集合

这里是 Amer-CN 个人维护、**目前公开可安装**的 DeepSeek Harness 插件集合索引。插件源码继续保存在各自代码仓库；本仓库只提供 Discover 索引和安装入口。

## 在 DSH 添加索引源

启用 DSH 实验性插件市场后，打开 **插件 → 发现 → 添加索引源**，只添加这一条：

```text
https://raw.githubusercontent.com/Amer-CN/dsh-plugins/main/plugin-market.json
```

搜索插件包名或中文标题，查看版本和安装来源后确认安装。

## 当前收录

| 插件 | 包名 | 说明 | 源码仓库 |
|---|---|---|---|
| 用量洞察 | `dsh-token-insights` | 本地 Token 趋势、模型分布与会话下钻 | [dsh-token-insights](https://github.com/Amer-CN/dsh-token-insights) |
| 断线重试 | `@amer994/dsh-auto-retry` | 请求重试、自动继续、模型故障转移与中断恢复 | [dsh-retry-panel](https://github.com/Amer-CN/dsh-retry-panel) |
| 下一句建议 | `@amer994/dsh-next-prompt` | npm `0.1.6` 支持 DSH 原生版本检查；建议默认关闭，Tab 只填入、不发送 | [dsh-next-prompt](https://github.com/Amer-CN/dsh-next-prompt) |

只列出公开、可安装且有确定版本/代码 commit 的个人插件；本地草稿、私有项目或第三方插件不会伪装成集合发布物。

## 兼容说明

旧的 `dsh-token-insights` 原索引地址继续兼容，并只列出用量洞察；新入口与跨插件集合以后统一以本仓库为准。

旧版「下一句建议（旧版 Git）」继续保留在索引中。新安装请选 `@amer994/dsh-next-prompt@0.1.6`；已装旧 Git 版的用户可在确认 npm 版可用后通过 DSH 插件管理器切换来源，不要同时启用两个版本。
