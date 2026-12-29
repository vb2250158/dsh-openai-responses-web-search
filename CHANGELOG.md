# Changelog

## 0.1.9 (2026-12-29)

- 扩展兼容范围，新增 Schemastery 3.21.1-alpha.1。
- Add Schemastery 3.21.1-alpha.1 to the supported version ranges.

## 0.1.8 (2026-12-26)

- 安装清单增加对 Schemastery 3.20.2-alpha.4 的支持，原有版本范围保持不变。
- The manifest adds support for Schemastery 3.20.2-alpha.4 and retains the previous version ranges.

## 0.1.7 (2026-12-23)

- 插件安装清单新增 Schemastery 3.20.2-alpha.3，保留原版本范围。
- The plugin manifest now accepts Schemastery 3.20.2-alpha.3. Previous version ranges remain in the manifest.

## Unreleased

- Allow explicitly configured subscription search fallbacks after a provider failure; bound each attempt, preserve cancellation, and report exhausted attempts.

## 0.1.5 (2026-10-11)

- Add the `model-native` backend: route Codex, Grok, and Claude subscription requests to their own native web search service; retain configured Responses search for other routes. Preserve HTTP status and service identity in gateway errors, and require the hosted search tool.
- 增加随当前模型路由的 `model-native` 搜索后端；订阅模型调用各自原生搜索，其余路由保留配置的 Responses 服务；网关错误保留 HTTP 状态与服务身份。

## 0.1.4 (2026-10-07)

- 缩小图标绘制内容约三分之一，增加方框内的留白。
- Reduce icon artwork by one third with a centered, padded viewBox.

## 0.1.3 (2026-10-07)

- 为插件列表提供中英文名称与说明，并发布独立的 SVG 图标。
- Publish English and Chinese plugin display metadata and a dedicated SVG icon.
