# 为 nogua64 做贡献

本文面向开发者：环境、目录结构、构建与测试、Agent 配置、CI / 发布、提交约定。
只想安装和使用请看 [README.md](README.md)。

## 环境要求

- `no`（Nolang 工具链）
- `clang`（macOS 自带 Command Line Tools 即可）
- `make`

若使用的是 plain 版 `no`，编译时还需要 `opt` / `llc`（Homebrew 的 llvm 即可）；
embedded 发行版自带 LLVM，不需要额外安装。未安装编译器时：

```sh
curl -fsSL https://raw.githubusercontent.com/lizongying/nolang/main/install.sh | sh
```

## 目录结构

```text
nogua64/
├── AGENTS.md          # AI agent 指南（结构 / 命令 / 约定）
├── CONTRIBUTING.md    # 本文件：开发者指南
├── README.md          # 用户指南：安装、使用
├── LICENSE            # MIT 许可（默认，可替换）
├── Makefile           # make sync-agents / sync-links
├── workspace.noml     # 登记同名包
├── .agents/           # rules / skills（来自 nolang）+ plans / specs（本地，唯一权威）
├── .github/
│   ├── actions/setup-nolang/  # 安装自带 LLVM 的 no 编译器
│   └── workflows/             # test.yml（自检）/ release.yml（发布）
├── scripts/
│   └── sync-agents.sh # 把 .agents 同步到各工具目录（幂等）
└── nogua64/       # 同名包
    ├── main.no
    ├── lib.no
    ├── package.noml
    ├── src/utils.no
    └── tests/test.no
```

## 本地开发

```sh
no run nogua64 -- -e 123       # 构建并运行入口（示例：编码 123）
no test nogua64/tests          # 跑包内测试
no vet nogua64                 # 静态检查
no fmt -d nogua64              # 格式检查（-w 应用）
```

包名、`package.noml`、入口与导出文件均由官方 `no new nogua64` 生成；`compiler.version`
默认为 `latest`，与 CI 的 `setup-nolang` 默认版本一致。

## Agent 配置（`.agents`）

`.agents/` 是规则与技能的唯一权威来源，各工具目录（`.cursor`、`.codex`、`.claude` 等）通过
软链接指向它。生成项目时已经自动拉取过一次：

```sh
make sync-agents                  # 从 nolang 仓库拉取最新 skills / rules
make sync-agents NO_LANG_BRANCH=dev
make sync-links                   # 刷新各工具目录软链接
sh scripts/sync-agents.sh --check # 只检查软链接，不修改
```

`sync-agents` 用 `git archive` 导出远端提交，不触碰工作树；只覆盖远端存在的文件，
本地独有的 skills / rules 会保留，`.agents/plans/` 与 `.agents/specs/` 完全不动。

写代码前请先读 `AGENTS.md` 与 `.agents/rules/` 里的红线。

## CI / 发布

- push 或 PR：`.github/workflows/test.yml` 用 `setup-nolang` 安装 `no`，编译并运行
  `nogua64`，再跑 `no test nogua64/tests`；可执行文件与 `nogua64-ast.zip`
  上传为 CI 制品。
- 推送 `v*` tag：`.github/workflows/release.yml` 交叉编译多平台二进制、打包
  `nogua64-ast.zip`、生成 checksums 并发布 GitHub Release。
- 也可在 Actions 页手动触发 Release 并指定 tag，给已有 Release 补发资产。

## 提交约定

- 小步提交，提交信息用 `feat:` / `fix:` / `chore:` / `docs:` / `test:` 前缀，中文正文。
- 提交前跑 `no vet` 与 `no fmt -d`；行为变化要补测试。
- 不把构建产物（`dist/`、`*.ll`、`*.wasm`）、`tmp/`、密钥或本机路径写进提交。
- PR 描述写清楚：动机、行为变化、验证方式（跑了哪些命令、结果如何）。

## 行为准则

保持讨论聚焦、对事不对人；安全问题请私下联系维护者，不要在公开 issue 里贴利用细节。