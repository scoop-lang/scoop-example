# scoop-example

用 Scoop 编写的离线示例阅读器。可以按分类浏览、按关键词搜索，也可以查看完整程序、运行步骤、预期结果和常见误用。查询只读取内容，不运行示例，也不写入当前目录。

## 快速试用

使用 Scoop 0.2.0-alpha.2，在仓库根目录运行以下命令。构建阅读器时，Scoop 会按清单准备命令行和编解码两个生成器。Windows 上将主命令 `scoop` 换成 `sco`。

```sh
scoop run . --release -- --list
scoop run . --release -- language/option
scoop run . --release -- language/effects
scoop run . --release -- --search "JSON 序列化"
```

`language/effects` 展示同一接口的两个实例怎样分别保留回调的效应。对照 `language/interfaces` 和 `language/generics`，可以看到何时能省略效应行，何时需要给接口方法写出统一上界。

Scoop `0.1.0-alpha.7` 仍随工具链提供同名的 Rust 阅读器。此版本执行 `scoop example` 会调用那份程序，安装同名子命令也会被拒绝。上面的 `scoop run` 可以直接使用本仓库的实现。

## 安装为子命令

选用未自带 `example` 的工具链后，在仓库根目录执行以下命令。

```sh
scoop install --path .
scoop install --list
scoop example --help
```

[Cone.toml](Cone.toml) 的 `[tool.install]` 声明了 `subcommand = "example"`。安装器构建宿主 release 程序并把它放在 `$SCOOP_HOME/commands/scoop-example`，Windows 下带 `.exe` 后缀。首次构建需要从 registry 获取依赖。已安装的阅读器可以离线使用。卸载命令为 `scoop uninstall scoop:scoop-example`。

也可以先发布到本机 registry，再按坐标安装。同一版本只能发布一次。

```sh
scoop pm publish . --registry local
scoop install scoop:scoop-example --registry local
```

## 查询

```sh
scoop example
scoop example language/effects
scoop example --search "效应行 推导"
scoop example --list
scoop example language
scoop example 可选值
scoop example --search "JSON 序列化"
scoop example start/hello --format source
scoop example http/get --format source --file client.scoop
scoop example start/cone --format json
```

- 省略主题时显示推荐起点和分类。分类名、主题 ID 和别名精确匹配。`--list`、`--search` 和位置参数互斥。
- 搜索按空白分词。每个词都要在同一主题的 ID、标题、别名、关键词或摘要中出现。精确 ID 和别名优先，其次是 ID 前缀、其他元数据和仅靠摘要补足的匹配。同级保留目录顺序。
- 默认输出 Markdown。`--format source` 原样输出一个文件，多文件主题必须用 `--file` 指定显示路径。例如 `client.scoop` 是展示给读者的路径。
- JSON 使用 `schema = 1`。成功结果的 `kind` 为 `index`、`list`、`group`、`search` 或 `topic`。还原项目时，按 `files[].path` 保存 `files[].text`，保留子目录结构。`files[].source` 记录材料来源。
- 成功退出 0。没有匹配、内容错误和 I/O 失败退出 1，用法错误退出 2。错误写入 stderr，JSON 模式返回包含 `kind = "error"`、`code` 和 `message` 的单个对象。

## 示例来源

仓库的[索引](share/scoop/examples/catalog.toml)、[正文](share/scoop/examples/topics)和源码最初取自 Scoop `0.1.0-alpha.7` 的发行包，现已按支持效应行的工具链更新，共 15 个分类、38 个主题。74 个文件条目对应 73 份源文件，其中 `start/single-file` 和 `json/typed` 共用 `typed.scoop`。构建通过 `includeDir` 把这套材料嵌入程序，安装后无需保留源码目录。

由驱动调用时，程序使用驱动传入的 `SCOOP_SYSROOT`。可用 `scoop --sysroot /path/to/sdk example <主题>` 选择工具链。如果该根下存在 `share/scoop/examples`，整次查询都从那里读取索引及其引用的文件。损坏或缺失的文件会报错。没有该目录或没有设置安装根时使用内置材料。显示的工具链版本来自安装根的 `VERSION`，缺失时标记为开发内容。

新增主题时，`document` 相对索引目录，`source` 相对仓库或安装根。将内置文件放在 `share/scoop/examples/` 下。编辑源码或正文后重新构建即可更新内置材料。

## 开发验证

```sh
scoop fmt . --check
scoop check . --release
scoop check . --tests --release
scoop test . --release
scoop pm package . --check
```

测试覆盖索引校验、搜索排序、别名、文件选择、不同安装根和读取错误，并逐主题核对 Markdown、JSON 和 source 中的完整文件。

用以下命令从阅读器的 JSON 输出还原示例，实际编译运行并检查结果。单文件示例独立于阅读器的清单，`cli/options` 和 `json/typed` 分别需要安装对应的生成器。去掉 `--topics` 可验证全部主题，部分主题需要图形环境、音频设备或特定平台。

```sh
scoop install scoop:scoop-cli-generator:0.2.0
scoop install scoop:scoop-codec-generator:0.2.0
scoop build . --release -o target/reader
python3 scripts/run_examples.py --reader target/reader --work-dir target/examples --topics start/hello language/effects cli/options json/typed test/assertions
python3 scripts/run_examples.py --reader target/reader --work-dir target/examples --topics language/interfaces language/generics language/visibility language/lambdas
```

省略 `--reader` 时，脚本通过 `scoop example` 验证已安装的阅读器。可用 `--scoop` 和 `--sysroot` 选择编译示例的工具链。

## 发布到 Scoop Registry

[Release](.github/workflows/release.yml) 使用官网最新的 Scoop 工具链，沿用 [scoop-base-cones](https://github.com/scoop-lang/scoop-base-cones) 的标签格式和 Registry 发布脚本。每次发布前先把 `Cone.toml` 的版本改为准备发布的新版本。

1. 在 GitHub Actions 的 Release 页面选择要验证的分支，手动运行并填写 `scoop/scoop-example/v0.2.0` 这样的标签。流程会核对清单、运行测试、检查源码包，并在模拟 S3 中验证上传和重试。产物名为 `registry-candidate`，预演不写入 R2。
2. 确认仓库变量 `R2_ENDPOINT_URL`、`R2_BUCKET_NAME` 已指向 Registry，并在 Actions secrets 中填写 `R2_ACCESS_KEY_ID` 和 `R2_SECRET_ACCESS_KEY`。占位值不能发布。
3. 在验证过的提交上创建并推送与清单坐标匹配的标签。只有标签推送会发布到 R2 并更新包索引和搜索目录。

```sh
git tag scoop/scoop-example/v0.2.0
git push origin refs/tags/scoop/scoop-example/v0.2.0
```

发布后，使用未自带同名子命令的工具链运行 `scoop install scoop:scoop-example`。

## 许可

沿用 Scoop 项目的 [MIT](LICENSE-MIT) 或 [Apache-2.0](LICENSE-APACHE) 双许可证。
