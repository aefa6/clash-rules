# Clash Rules Collection

[![GitHub Release](https://img.shields.io/github/v/release/aefa6/clash-rules)](https://github.com/aefa6/clash-rules/releases)
[![jsDelivr](https://data.jsdelivr.com/v1/package/gh/aefa6/clash-rules/badge)](https://www.jsdelivr.com/package/gh/aefa6/clash-rules)
[![Last Commit](https://img.shields.io/github/last-commit/aefa6/clash-rules)](https://github.com/aefa6/clash-rules/commits/main)

一个轻量、精选的 **Clash / Mihomo 分流规则补充库**。

专注于特定服务的直连与代理需求，收录主流规则集可能遗漏、覆盖不完整或需要单独处理的域名。

适用于 **OpenClash、Mihomo（Clash Meta）** 等兼容客户端。

## 🎯 项目特点

本项目不追求大而全，也不重复维护已有的成熟规则库。

- ✅ **特定服务分流**：针对需要直连或代理的服务提供独立规则
- ✅ **AI 服务优化**：补充 Microsoft Copilot、ChatGPT、GitHub Copilot 等相关域名
- ✅ **冷门域名补充**：收录主流规则集可能遗漏的小众网站及应用
- ✅ **精细化控制**：减少宽泛规则带来的不必要代理或直连
- ✅ **轻量易维护**：规则按用途分类，方便更新和调整
- ✅ **远程自动更新**：支持通过 GitHub Raw 或 jsDelivr CDN 订阅

> 本项目定位为现有分流规则的补充，而非完整的代理规则解决方案。

## 📦 规则列表

| 规则文件 | 分流策略 | 主要用途 |
|---|---|---|
| `bypass.yaml` | DIRECT | 国内访问良好或需要直连的特定服务 |
| `proxy.yaml` | PROXY | AI 服务、海外平台及其他需要代理的服务 |

### 🌐 jsDelivr CDN

**直连规则（bypass.yaml）**

```text
https://cdn.jsdelivr.net/gh/aefa6/clash-rules@main/bypass.yaml
```

**代理规则（proxy.yaml）**

```text
https://cdn.jsdelivr.net/gh/aefa6/clash-rules@main/proxy.yaml
```

### 🌐 GitHub Raw

**直连规则**

```text
https://raw.githubusercontent.com/aefa6/clash-rules/main/bypass.yaml
```

**代理规则**

```text
https://raw.githubusercontent.com/aefa6/clash-rules/main/proxy.yaml
```

> 以上订阅地址要求仓库中存在对应的 YAML 文件。

## 📋 规则内容

### 🟢 bypass.yaml：直连规则

针对无需代理、直连访问效果更好的特定服务。

主要包括：

- Apple 相关服务
- Microsoft 部分服务
- 其他适合直连的特定域名

通过独立直连规则，减少不必要的代理流量。

### 🔵 proxy.yaml：代理规则

针对需要代理访问或需要独立分流的特定服务。

| 分类 | 主要服务 |
|---|---|
| AI 服务 | Microsoft Copilot、ChatGPT、OpenAI |
| 开发工具 | GitHub Copilot |
| Microsoft 365 | Office、身份认证及相关依赖 |
| 搜索服务 | Bing、MSN |
| Google | Google API、reCAPTCHA 等 |
| 社交平台 | WhatsApp、LinkedIn |
| 云服务 | MultCloud、Backblaze |
| 其他服务 | HDHive 等 |
| 基础设施 | 身份验证、CDN、实时通信及部分第三方依赖 |

**说明：**

- 部分域名属于共享基础设施，并非某个服务独占。
- Microsoft 365 等服务的代理规则可能影响其他 Microsoft 应用。
- 实际分流效果取决于规则顺序、DNS 配置及代理节点。
- 本项目不保证覆盖相关服务的全部域名。

## 🚀 快速使用

### OpenClash / Mihomo 配置示例

在配置文件中添加规则提供者：

```yaml
rule-providers:
  custom_bypass:
    type: http
    behavior: domain
    format: yaml
    url: "https://cdn.jsdelivr.net/gh/aefa6/clash-rules@main/bypass.yaml"
    path: ./ruleset/custom_bypass.yaml
    interval: 86400

  custom_proxy:
    type: http
    behavior: domain
    format: yaml
    url: "https://cdn.jsdelivr.net/gh/aefa6/clash-rules@main/proxy.yaml"
    path: ./ruleset/custom_proxy.yaml
    interval: 86400
```

在 `rules` 中引用：

```yaml
rules:
  # 自定义直连规则
  - RULE-SET,custom_bypass,DIRECT

  # 自定义代理规则
  - RULE-SET,custom_proxy,PROXY

  # 其他分流规则
  # ...

  - MATCH,PROXY
```

**注意：**

1. `PROXY` 必须是配置中实际存在的代理策略组名称。
2. 规则按顺序匹配，命中后不再继续匹配后续规则。
3. 自定义规则建议放在通用规则之前。
4. 如果同一域名同时出现在直连和代理规则中，以先匹配的规则为准。
5. OpenClash 使用覆写配置时，应避免自定义内容被配置更新覆盖。

## 📝 规则格式

本项目使用 Mihomo 兼容的 YAML 域名规则集格式。

示例：

```yaml
payload:
  # Microsoft Copilot
  - '+.copilot.microsoft.com'
  - '+.copilot.cloud.microsoft'

  # OpenAI
  - '+.chatgpt.com'
  - '+.openai.com'
```

`+.example.com` 用于匹配该域名及其子域名。

规则文件仅包含域名匹配条目，不包含代理节点或策略组配置。

## 🔄 更新机制

规则集通过远程订阅获取。

示例配置中：

```yaml
interval: 86400
```

表示客户端每 **24 小时**检查一次规则更新。

使用 jsDelivr CDN 时，更新可能受到缓存影响。

需要立即获取最新内容时，可使用 GitHub Raw 地址或客户端支持的手动更新功能。

## 🤝 贡献与反馈

欢迎通过 [GitHub Issues](https://github.com/aefa6/clash-rules/issues) 或 Pull Request 提交建议。

特别欢迎以下内容：

- 主流规则集遗漏的域名
- 特定服务新增或变更的域名
- 直连与代理规则冲突
- 已失效或不再需要的规则
- 更合理的域名分类建议

提交新规则时，建议提供：

1. 服务名称
2. 域名
3. 建议分流方式
4. 添加原因或实际使用场景

## ⚠️ 注意事项

- 本项目仅提供补充规则，不包含完整的分流配置。
- 建议搭配 [Loyalsoldier/clash-rules](https://github.com/Loyalsoldier/clash-rules) 等成熟规则集使用。
- 不同地区、运营商及网络环境可能需要不同的分流策略。
- 部分域名可能同时服务于多个产品，使用前请评估影响范围。
- 规则不保证服务可用性，也不负责解决代理节点、账号或网络环境问题。
- 使用前请确保客户端支持对应的规则提供者格式。

## 📄 许可与声明

本项目仅供学习、交流及个人网络分流配置使用。

请遵守所在地法律法规及相关服务的使用条款。
