# DeepSeek Harness Plugins

[English](README.md) | [中文](README.zh-CN.md)

A unified portal to the [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) (`dsh`) plugins made by [sunshine-lang](https://github.com/sunshine-lang). Everything is a plugin — install any of these with one command.

## Plugins

| Plugin | What it does | Install |
| --- | --- | --- |
| [dsh-weather](https://github.com/sunshine-lang/dsh-weather) | Current conditions and multi-day forecasts for any city, powered by Open-Meteo (free, no API key) | `dsh plugin --profile web add "github:sunshine-lang/dsh-weather"` |
| [dsh-pdf](https://github.com/sunshine-lang/dsh-pdf) | PDF toolbox: extract text, metadata, and page ranges via pdfjs-dist (local parsing, no API key) | `dsh plugin --profile web add "github:sunshine-lang/dsh-pdf"` |
| [dsh-plugin-template](https://github.com/sunshine-lang/dsh-plugin-template) | Scaffold new plugins: bundle format, tool DSL, config, tests, and a one-command generator | `git clone https://github.com/sunshine-lang/dsh-plugin-template` |

All plugins are tagged [`dsh-plugin`](https://github.com/topics/dsh-plugin) and can also be installed from npm once published:

```sh
dsh plugin --profile web add dsh-weather
dsh plugin --profile web add dsh-pdf
```

## Ecosystem status

- [awesome-deepseek-harness](https://github.com/0xsline/awesome-deepseek-harness) PRs: [dsh-weather #49](https://github.com/0xsline/awesome-deepseek-harness/pull/49), [dsh-pdf #52](https://github.com/0xsline/awesome-deepseek-harness/pull/52) — pending maintainer review.

## Make your own

Every plugin here was scaffolded from [dsh-plugin-template](https://github.com/sunshine-lang/dsh-plugin-template):

```sh
git clone https://github.com/sunshine-lang/dsh-plugin-template
node scripts/scaffold.mjs dsh-myplugin --description "what it does" --git
```

See the template's [README](https://github.com/sunshine-lang/dsh-plugin-template) for the full publishing checklist (bundle manifest, `lib/` committed, `dsh-plugin` topic, awesome list PR).
