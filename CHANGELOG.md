# Changelog

本项目的所有重要改动都记录在此文件。格式参照 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，版本号遵循[语义化版本](https://semver.org/lang/zh-CN/)。

## [0.3.0] - 2026-12-20

适配 DSH `v0.3.0-rc.4`（包含 0.2.2-rc.2 起客户端状态服务的拆分）。

### 修复

- 修复 DSH 0.3.0-rc.4 上插件加载失败：`cannot get property "uiSession.sessionStatus" without inject`。DSH 0.2.2-rc.2 把状态表拆成独立的 `uiSession.sessionStatus` 服务，读取它必须先声明注入；本插件只需要判断“是否有待交互请求”，因此改用仍属于 `uiSession` 的 `uiSession.pendingInteractions` 只读映射，不再访问 `sessionStatus`。
- 重新构建 `lib/client.js` 与 `lib/client.js.map`。

### 变更

- 声明 `engines.dsh: "^0.3.0-rc.4"`：本版本依赖拆分后的客户端服务结构，旧版 DSH 请继续使用 `0.2.1`。

## [0.2.1] - 2026-10-11

仅元数据变更，运行时代码与 `0.2.0` 完全一致。

### 变更

- 移除未使用的 `@deepseek-ai/cordis` `peerDependencies`：host half 是零 import 的 no-op，该 peer 实际从未被使用；它的版本范围还会静默排除 harness 的预发布构建，删除后消费者安装不再出现 peer 警告。
- 修正 npm `description`：原文写「red when waiting for you」，实际等待介入时是橙色，且未提及音效功能。
- 扩充 `keywords`：补 `notification` / `sound` / `web-audio` / `desktop`。

## [0.2.0] - 2026-10-11

### 新增

- **Desktop 平台识别**：新增 `src/client/platform.js`，通过 `<html data-platform>`、`window.dshDesktop` 预加载桥与 Electron UA 三重信号在运行时区分 Desktop 客户端与浏览器 Web。
- **Desktop 下隐藏「图标样式」设置分组**：Desktop 窗口没有标签栏，Favicon 指示不可见，因此该分组（标题 + 形状行 + 其分割线）在 Desktop 下不再渲染；同时「音效」标题自动成为首个子节点，顶部间距归零。
- **音效作用域纳入窗口失焦**：`仅失焦时` 现在同时覆盖标签页隐藏（Page Visibility API）与 `window` 的 `blur`（切到其他应用或窗口）。

### 变更

- 音效作用域文案：`仅当页面不可见时` → `仅失焦时`（英文 `Only when hidden` → `Only when unfocused`）。存储值仍为 `hidden`，已保存的偏好不受影响。
- 失焦/隐藏的瞬间会重新播种状态跟踪器，**不再补播「离开前已经看见过的」状态变化**；重新聚焦不清空跟踪器，`全部` 作用域的实时行为保持不变。
- Favicon 指示改为驱动页面上的全部 `link[rel="icon"]`——DSH 0.1.7-alpha.1 起壳层用 `media` 区分深浅色图标。
- 设置面板的下拉箭头兼容 DSH 0.1.7-alpha.1 的导出重命名（`IconChevronDownOutlineRegular`），并回退旧名 `IconChevronDownOutline14`。
- 设置面板样式改为随插件生命周期注入/移除，热重载不再叠加重复的 `<style>`。
- 主视图会话（`uiSession.adapter.current` → `SessionListState.current`）与待介入状态（`uiSession.sessionStatus` → `uiSession.pendingInteractions`）保持双代次兼容读取。
- `package.json`：声明 `dsh.client.inject: ["@deepseek-ai/dsh-client-ui-primitives"]`；`files` 由 `lib/*.js` 改为 `lib`，让发布包内的 `lib/client.js.map` 与产物中的 `sourceMappingURL` 引用一致；补入 `CHANGELOG.md`。
- README：安装章节补充 Desktop profile、新增「版本对照 / Version matrix」表、音效选项名与设置面板对齐、音效作用域说明补充窗口失焦。

## [0.1.0] - 2026-09-01

首次公开发布。对应提交 [`ad90e83`](https://github.com/Pudge1996/dsh-task-feedback/commit/ad90e83)。

### 新增

- **Favicon 状态指示**：标签页隐藏时按会话状态显示 绿色（已完成）/ 蓝色（进行中或子代理运行）/ 橙色（等待人工介入），支持小圆点、圆形、圆角矩形三种形状。
- **音效通知**：12 个基于 Web Audio API 实时合成的音效，可分别配置「需要你介入」与「任务已完成」，鼠标悬停即可试听。
- **音效作用域**：`全部` 与 `仅当页面不可见时`。
- **设置 → 反馈** 面板，所有选项持久化在 localStorage 中。

[0.3.0]: https://github.com/Pudge1996/dsh-task-feedback/compare/v0.2.1...v0.3.0
[0.2.1]: https://github.com/Pudge1996/dsh-task-feedback/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/Pudge1996/dsh-task-feedback/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/Pudge1996/dsh-task-feedback/releases/tag/v0.1.0
