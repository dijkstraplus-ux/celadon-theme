# 青瓷主题 · Celadon Theme

一组受宋代青瓷启发的个人配色主题插件（非官方社区插件），包含浅色与深色两套配色，零额外权限、纯外观定义。

A personal, community-made theme plugin inspired by Song-dynasty celadon porcelain, bundling paired light and dark palettes with zero extra permissions.

## 包含主题 · Included Themes

| 主题 | ID | 模式 | 主底色 `bg` | 边框 `chrome` | 主文字 `fg` | 强调色 `accent` |
|---|---|---|---|---|---|---|
| **青瓷 · 晴** | `celadon-day` | `light` | `#f6f8f5` | `#eaf0eb` | `#1a2824` | `#226b5e` |
| **青瓷 · 窑夜** | `celadon-night` | `dark` | `#111a18` | `#0c1312` | `#e3ede9` | `#66c2ae` |

两套主题均包含定制侧栏、卡片层次、边框与代码语法配色，全部文本对比度均通过 WCAG AA 标准校验。

## 安装方式 · Install

- **从 Mira 插件市场**：在 **设置 › 扩展 › 插件 › 主题** 中搜索「青瓷主题 / Celadon Theme」并安装（审核上架后可见）。
- **手动添加**：在 **设置 › 扩展 › 插件 › 手动添加 › 从 Git 添加** 输入 `dijkstraplus-ux/celadon-theme`（或从本地目录添加）。
- **当前客户端兼容说明**：本插件按 `extensions["pro.mira"].contributes.themes` 规范声明主题文件；若当前版本 Mira 尚未把插件主题自动接入右上角外观切换器，也可以将 `pro.mira/themes/*.json` 复制到本机 `~/.mirasim/themes/` 目录立即生效。

## 许可证 · License

[MIT](LICENSE) © fulin
