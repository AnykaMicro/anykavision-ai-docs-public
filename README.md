# AnykaVision AI Documentation

English | [简体中文](#anykavision-ai-文档)

Documentation for **AnykaVision AI V1.00**, a development platform for AI camera glasses built on Anyka's KM02G series (image SoC) and AK1090 series (Bluetooth audio SoC) chips.

- **Documentation release:** 1.0.0
- **Website:** <https://anykamicro.github.io/anykavision-ai-docs-public/>
- **Languages:** Simplified Chinese and English

## Repository layout

```
docs/
├── conf.py        Sphinx configuration shared by both languages
├── _templates/    language switcher and hreflang links
├── index.html     language picker at the site root
├── glossary.md    Chinese → English terms for translators
├── zh_CN/         Chinese source, the reference version
└── en/            English translation, same file paths as zh_CN
tools/
├── check_links.py           relative-link check (run in CI after the build)
└── check_api_vs_headers.py  compares the API reference with the SDK headers (report only)
requirements.in    top-level dependencies; requirements.txt is the hash-locked install set
```

English pages reuse the images under `docs/zh_CN`, so each image is stored once.

## Build locally

```bash
python3 -m venv .venv
.venv/bin/pip install --require-hashes -r requirements.txt
.venv/bin/sphinx-build -W -c docs -D language=en docs/en _build/html/en
.venv/bin/sphinx-build -W -c docs -D language=zh_CN docs/zh_CN _build/html/zh_CN
cp docs/index.html LICENSE NOTICE _build/html/
python3 tools/check_links.py . _build/html
```

Then open `_build/html/index.html`. Build both languages: the language switcher links between them. Content still waiting for Anyka (removed figures, text that needs a rewrite) is kept in the sources but left out of the site; add `-t anyka_review` to the `sphinx-build` commands to see it.

GitHub Actions builds and checks both languages on every pull request and push to `main`. With the repository variable `PAGES_ENABLED` set to `true`, a successful push build on `main` publishes both languages.

## Translating

1. Find the English page under `docs/en`.
2. Translate it from the same path in `docs/zh_CN`, using the terms in [docs/glossary.md](docs/glossary.md).
3. Keep headings, code blocks, tables and anchors in the same structure as the Chinese page.

## Related packages

To build the Linux demo or the OTA package, use the [KM02G SDK](https://github.com/AnykaMicro/sdk-km02g) and follow [Build Environment Setup](docs/en/software/board/build-environment.md).

The Anyka_Glasses companion app, the AK1090 firmware and the reference board's hardware design files have not been published with this release. They can be added in a later release when the developer makes them available.

## Licence

The documentation and first-party code in this repository are available under the [Apache License 2.0](LICENSE). Guangzhou Anyka Microelectronics Co., Ltd. retains copyright in the material it owns. See [NOTICE](NOTICE) for attribution and release provenance.

For the separately distributed SDK and release assets, see the [SDK licence and notices](https://github.com/AnykaMicro/sdk-km02g/blob/main/NOTICE) and any terms supplied with the individual assets.

---

# AnykaVision AI 文档

[English](#anykavision-ai-documentation) | 简体中文

**AnykaVision AI V1.00** 文档。AnykaVision AI 是基于安凯 KM02G 系列（图像 SoC）与 AK1090 系列（蓝牙音频 SoC）芯片的 AI 拍摄眼镜开发平台。

- **文档版本：** 1.0.0
- **网站：** <https://anykamicro.github.io/anykavision-ai-docs-public/>
- **语言：** 简体中文与英文

## 仓库结构

```
docs/
├── conf.py        两种语言共用的 Sphinx 配置
├── _templates/    语言切换及 hreflang 链接
├── index.html     站点根目录的语言选择页
├── glossary.md    中英术语表（供翻译使用）
├── zh_CN/         中文源文档（基准版本）
└── en/            英文翻译，文件路径与 zh_CN 一致
tools/
├── check_links.py           相对链接检查（CI 在构建后运行）
└── check_api_vs_headers.py  对比 API 参考与 SDK 头文件（仅输出报告）
requirements.in    顶层依赖；requirements.txt 为带哈希的锁定安装列表
```

英文页面直接引用 `docs/zh_CN` 下的图片，每张图片只保存一份。

## 本地构建

```bash
python3 -m venv .venv
.venv/bin/pip install --require-hashes -r requirements.txt
.venv/bin/sphinx-build -W -c docs -D language=en docs/en _build/html/en
.venv/bin/sphinx-build -W -c docs -D language=zh_CN docs/zh_CN _build/html/zh_CN
cp docs/index.html LICENSE NOTICE _build/html/
python3 tools/check_links.py . _build/html
```

然后打开 `_build/html/index.html`。请同时构建两种语言，语言切换链接依赖两者。仍待安凯处理的内容（已移除的图片、需要改写的文字）保留在源文件中，但不会出现在站点上；在 `sphinx-build` 命令中加上 `-t anyka_review` 即可查看。

GitHub Actions 会在每个拉取请求和每次推送到 `main` 时编译并检查中英文文档。仓库变量 `PAGES_ENABLED` 设为 `true` 后，推送到 `main` 并通过检查即可自动发布中英文文档。

## 参与翻译

1. 在 `docs/en` 中找到对应的英文页面。
2. 对照 `docs/zh_CN` 中相同路径的页面进行翻译，术语请参考 [docs/glossary.md](docs/glossary.md)。
3. 标题、代码块、表格和锚点的结构须与中文页面保持一致。

## 相关软件包

编译 Linux 示例程序或 OTA 升级包，请使用 [KM02G SDK](https://github.com/AnykaMicro/sdk-km02g)，操作步骤见[编译环境配置](docs/zh_CN/software/board/build-environment.md)。

Anyka_Glasses 配套 APP、AK1090 固件以及产品板硬件设计资料尚未随本次版本发布。开发者提供这些资料后，可在后续版本中补充。

## 许可证

本仓库的文档及自有代码采用 [Apache License 2.0](LICENSE)。广州安凯微电子股份有限公司保留其拥有的材料的著作权。署名与版本来源见 [NOTICE](NOTICE)。

单独分发的 SDK 及其发布附件适用 [SDK 许可证和声明](https://github.com/AnykaMicro/sdk-km02g/blob/main/NOTICE)以及各附件随附的条款。
