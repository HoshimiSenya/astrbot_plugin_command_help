<div align="center">

<img src="https://cdn.jsdelivr.net/gh/HoshimiSenya/astrbot_plugin_command_help@main/logo.png" width="120" alt="指令大全 Logo">

# 指令大全

**一条指令汇总所有已加载插件的指令，在本机画成一张卡片图**

[![AstrBot](https://img.shields.io/badge/AstrBot-%E2%89%A54.16-5865f2?style=flat-square)](https://github.com/AstrBotDevs/AstrBot)
[![License](https://img.shields.io/badge/license-MIT-3b82f6?style=flat-square)](LICENSE)

</div>

> **项目状态：自用为主。** 没有自动化测试，改动只能放进 AstrBot 人工发图验证。

发一条 `/指令大全`，扫一遍当前已加载的插件，每个插件出一张卡片：插件名、简介、这个插件的全部指令。图片由 Pillow 在本机画出来，不经过任何在线渲染服务。

<div align="center">

<img src="https://cdn.jsdelivr.net/gh/HoshimiSenya/astrbot_plugin_command_help@main/docs/preview.jpg" alt="效果预览">

</div>

> 预览图用示意数据渲染，实际内容取决于你装了哪些插件。每个插件一张卡片；`< >` 是必填参数，`[ ]` 是可选参数；卡片右侧角标表示这条指令仅 AstrBot 管理员或群管可用。

## 为什么用它

AstrBot 自带的 `/help` 只列框架指令，装了几个第三方插件之后就不知道总共有哪些能用了。

- **一次看全**：不管装了多少插件，一条指令把它们全部指令汇总成一张图。
- **按身份裁剪**：发送前先看发送者身份，普通用户拿到的图里根本不会出现仅 AstrBot 管理员或群管可用的指令。同一个群不同身份看到不同的图，这是设计而不是故障。
- **可以裁**：隐藏规则能按插件或按指令裁掉不想展示的内容，规则填 `*` 就把整个插件藏掉。

**它不做什么**：只收 `@filter.command` / `@command_group` 注册的指令，用正则监听或只挂事件钩子的隐式触发不会出现。只读，不改任何插件。

### 与上游的差异

这是 [AcceleratorYue/astrbot_plugin_command_help](https://github.com/AcceleratorYue/astrbot_plugin_command_help) 1.0.1 的修改版，独立维护，不是官方分支。**如果你只想要上游的原样功能，直接用上游版本更省事**——本项目的改动服务于自用部署习惯。

| 能力 | 上游 1.0.1 | 本项目 |
| --- | --- | --- |
| 视觉 | 蓝色渐变标题条、纯白卡片、页脚统计 | 底图 + 半透明卡片，无页脚 |
| 卡片内容 | 首字徽标、插件名、版本、作者、内置标记、简介 | 插件名、简介 |
| 管理指令 | 由配置决定是否包含 | 先按发送者身份鉴权，普通用户始终看不到 |
| 隐藏规则 | 无 | `exclude_rules`，可按插件或指令裁剪 |
| 图片缓存 | 一张图 + `cache_seconds` 秒过期 | 按渲染内容指纹复用，最多留 8 张 |

**两个插件不能同时装**：插件标识和显示名都与上游相同，会撞插件名，也会抢同一条 `/指令大全`。想跟上游对照就先卸掉一个。

## 前提

| 项目 | 要求 |
| --- | --- |
| AstrBot | ≥ 4.16 且 < 5 |
| Pillow | AstrBot 自带，`requirements.txt` 也会装 |
| 中文字体 | 需装 `fonts-noto-cjk` 或 `fonts-wqy-microhei` |

系统里一个中文字体都找不到时会直接报错。Pillow 不可用时会降级成纯文本输出（截断到 1800 字），不会直接报错。

## 快速开始

**方法一：WebUI 上传**

把插件目录压成 zip，在 WebUI →「插件管理」→ 从本地安装 / 上传里选中它，重载插件。

**方法二：手动安装**

```text
<AstrBot 根目录>/data/plugins/astrbot_plugin_command_help/
```

装好后：

```text
/指令大全
```

## 命令

| 命令 | 别名 |
| --- | --- |
| `/指令大全` | `/帮助`、`/指令帮助`、`/指令列表` |

所有用户可用。普通用户看不到仅 AstrBot 管理员或群管可用的指令。

## 配置

| 配置项 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `title` | string | `指令总览` | 图片顶部的大标题 |
| `include_builtin` | bool | `true` | 是否包含 AstrBot 内置指令（`/reset`、`/new`、`/stats` 这类） |
| `include_admin_only` | bool | `true` | AstrBot 管理员查看时是否显示仅 AstrBot 管理员/群管可用的指令 |
| `show_aliases` | bool | `true` | 是否显示指令别名 |
| `columns` | int | `2` | 卡片列数，`1` 单列长图，`2` 左右两栏，`3` 三栏紧凑 |
| `exclude_rules` | list | 空 | 隐藏规则，见下 |

`include_admin_only` 只决定**AstrBot 管理员自己查看时**是否显示管理指令。普通用户无论如何都看不到这些指令。

### 隐藏规则

设置页里的「隐藏指定插件的指令」是一个可增删的列表，每条规则两个字段：

- **插件**：插件显示名（如 `签到系统`）或目录名（如 `astrbot_plugin_demo_signin`），支持 `*` 通配，填 `*` 表示所有插件。
- **要隐藏的指令**：指令名，多个用逗号、顿号或分号分隔（如 `重置, 同步数据`）；指令组的子指令也能单独隐藏。留空或填 `*` 表示把这个插件的全部指令都藏掉——指令被藏空的插件连卡片一起消失。

匹配时忽略大小写、`astrbot_plugin_` 前缀、空格和连字符，所以填 `demo_signin` 或 `astrbot_plugin_demo_signin` 是同一回事。也兼容旧式写法：直接填多行文本，每行一条 `插件名: 指令A, 指令B`。

## 工作原理

```mermaid
flowchart LR
    A[/指令大全/] --> B{官方指令管理接口}
    B -- 可用 --> C[list_commands]
    B -- 不可用 --> D[遍历 handler 注册表]
    C --> E[按身份过滤管理指令]
    D --> E
    E --> F[应用隐藏规则]
    F --> G{内容指纹}
    G -- 命中 --> H[复用上次 PNG]
    G -- 未命中 --> I[Pillow 渲染]
    I --> J[发送]
    H --> J
```

**采集**优先走 AstrBot 官方的指令管理接口（能拿到 WebUI 里改过的名称和禁用状态），接口不可用时回退遍历 handler 注册表。取到后按发送者身份过滤管理指令、应用隐藏规则，再渲染。

画布布局、底图处理与缓存指纹的构成见 [docs/RENDERING.md](docs/RENDERING.md)。

## 安全与隐私

- **按身份出图**：普通用户拿到的图里不包含仅 AstrBot 管理员或群管可用的指令，不存在「图里藏了但看不清」的情况。
- **不读敏感配置**：只读插件元数据和指令注册表，不碰 API Key 等配置。
- **纯本地渲染**：不依赖远端 T2I 服务，指令列表不出本机。
- **底图素材**：`background.jpeg` 只是默认底图，自行分发或商用前请自己确认素材授权。

## 常见问题

<details>
<summary><b>和上游插件能一起装吗？</b></summary>

不能。插件标识和显示名都与上游相同（`astrbot_plugin_command_help` / 指令大全），会撞插件名，也会抢同一条 `/指令大全`。想对照就先卸掉一个。
</details>

<details>
<summary><b>某些指令没出现在图里</b></summary>

- 只收 `@filter.command` / `@command_group` 注册的指令，正则监听或事件钩子触发的不算。
- 已禁用的插件和指令不出现。
- 可能被隐藏规则裁掉了。
- 普通用户看不到仅 AstrBot 管理员/群管可用的指令。
</details>

<details>
<summary><b>同一个群里两个人看到的图不一样</b></summary>

设计如此。普通用户和 AstrBot 管理员看到的指令集合不同，图是按发送者身份现场过滤的。
</details>

<details>
<summary><b>报错说找不到中文字体</b></summary>

系统里一个中文字体都没有。装 `fonts-noto-cjk` 或 `fonts-wqy-microhei` 之类的包。
</details>

<details>
<summary><b>内置指令的说明是英文</b></summary>

AstrBot 内置指令只有英文 docstring，代码里给 11 条常用的补了中文说明；之后新增的内置指令会显示原文。
</details>

## 测试

**仓库里没有自动化测试**（上游的 `tests/` 没跟过来）。改完只能放进 AstrBot 人工发图验证。

建议至少确认这几条：普通用户与 AstrBot 管理员看到的指令集合不同、隐藏规则生效、改 `columns` 后分栏正确、换底图后图片重新生成。

## 许可证

[MIT](LICENSE)，与原仓库一致。原作者 [AcceleratorYue](https://github.com/AcceleratorYue)，本 fork 的修改部分同样以 MIT 发布。

`LICENSE` 保留了上游的版权声明并加了本项目的修改版权。`background.jpeg` 只是默认底图，自行分发或商用前请自己确认素材授权；不想要它就删掉，插件会退回纯色背景。
