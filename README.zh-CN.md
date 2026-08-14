# DeepSeek Harness 插件总入口

[English](README.md) | [中文](README.zh-CN.md)

这是 [sunshine-lang](https://github.com/sunshine-lang) 开发的 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)（`dsh`）插件统一入口。一切皆插件——下面的插件都可以一条命令安装。

## 插件列表

| 插件 | 功能 | 安装 |
| --- | --- | --- |
| [dsh-weather](https://github.com/sunshine-lang/dsh-weather) | 任意城市实时天气与多日预报，数据来自 Open-Meteo（免费，无需 API key） | `dsh plugin --profile web add "github:sunshine-lang/dsh-weather"` |
| [dsh-pdf](https://github.com/sunshine-lang/dsh-pdf) | PDF 工具箱：提取文本、元数据与页码范围，基于 pdfjs-dist（本地解析，无需 API key） | `dsh plugin --profile web add "github:sunshine-lang/dsh-pdf"` |
| [dsh-plugin-template](https://github.com/sunshine-lang/dsh-plugin-template) | 新插件脚手架：bundle 格式、工具 DSL、配置、测试，一条命令生成 | `git clone https://github.com/sunshine-lang/dsh-plugin-template` |

所有插件都打上了 [`dsh-plugin`](https://github.com/topics/dsh-plugin) 话题；发布到 npm 后也可直接安装：

```sh
dsh plugin --profile web add dsh-weather
dsh plugin --profile web add dsh-pdf
```

## 生态状态

- [awesome-deepseek-harness](https://github.com/0xsline/awesome-deepseek-harness) 收录 PR：[dsh-weather #49](https://github.com/0xsline/awesome-deepseek-harness/pull/49)、[dsh-pdf #52](https://github.com/0xsline/awesome-deepseek-harness/pull/52) —— 等待维护者合并。

## 自己做一个

这里每个插件都由 [dsh-plugin-template](https://github.com/sunshine-lang/dsh-plugin-template) 脚手架生成：

```sh
git clone https://github.com/sunshine-lang/dsh-plugin-template
node scripts/scaffold.mjs dsh-myplugin --description "what it does" --git
```

完整的发布清单（bundle 清单、提交 `lib/`、`dsh-plugin` 话题、awesome 列表 PR）见模板的 [README](https://github.com/sunshine-lang/dsh-plugin-template)。
