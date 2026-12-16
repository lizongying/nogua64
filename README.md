# nogua64

[![nohub](https://img.shields.io/badge/nohub-nogua64-147a47)](https://lizongying.github.io/nohub/?package=nogua64@github.com/lizongying/nogua64)

六十四卦编码（gua64）的 Nolang 实现。将任意字节流编码为由 64 个卦象字符组成的文本，
并可解码、校验。

例如："hello，世界" 会编码为 "䷯䷬䷿䷶䷸䷬䷀䷌䷌䷎䷼䷲䷰䷳䷸䷘䷔䷭䷒〇"。

参考实现：[go-gua64](https://github.com/lizongying/go-gua64)。

## 安装

已发布到 [nohub](https://lizongying.github.io/nohub/?package=nogua64@github.com/lizongying/nogua64)，
可通过 `no` 命令安装可执行文件或导入为项目依赖。

先安装 `no` 编译器（已安装可跳过）：

```sh
curl -fsSL https://lizongying.github.io/nolang/install.sh | sh
```

若 `$HOME/.local/bin` 不在 `PATH`，先加入：

```sh
export PATH="$HOME/.local/bin:$PATH"
```

安装可执行文件：

```sh
no install nogua64@github.com/lizongying/nogua64
```

安装后终端里直接运行 `nogua64`：

```sh
nogua64 -e 123
# 输出: ䷽䷺䷎䷼
```

在 Nolang 项目中导入包：

```sh
no add nogua64@github.com/lizongying/nogua64
```

版本列表与更多信息见 nohub 页面：
<https://lizongying.github.io/nohub/?package=nogua64@github.com/lizongying/nogua64>

## 本地运行

```sh
no run nogua64 -- -e 123
# 输出: ䷽䷺䷎䷼
```

## 命令行用法

```sh
no run nogua64 -- -e 123                  # 编码
no run nogua64 -- -d ䷽䷺䷎䷼              # 解码，输出 123
no run nogua64 -- -v ䷽䷺䷎䷼              # 校验，输出 true
no run nogua64 -- -e 123 -o encode.txt    # 编码并写入文件
no run nogua64 -- -f -e input.txt -o out.txt   # 以文件作为输入
no run nogua64 -- -h                       # 帮助
no run nogua64 -- -version                 # 版本
```

| 选项 | 说明 |
| --- | --- |
| `-e <str>` | 待编码的字符串 |
| `-d <str>` | 待解码的卦象文本 |
| `-v <str>` | 判断文本是否为 gua64 |
| `-f` | 把 `-e` / `-d` / `-v` 的值当作文件路径 |
| `-o <path>` | 输出文件路径，缺省打印到标准输出 |
| `-h` | 显示帮助 |
| `-version` | 显示版本 |

`-e`、`-d`、`-v` 三者互斥，必须且只能提供一个。

## 作为库使用

```no
# nogua64/src/gua64

text = gua64.encode('hello'.to-bytes())
print(text)

raw = gua64.decode(text)
print(raw.to-str(): {
    ok -> it
    -> ''
})
print(gua64.verify(text))
```

`src/gua64.no` 提供：

- `encode(input []byte) (out str)` —— 字节流编码为卦象文本，尾部以 `〇` 补齐
- `decode(input str) (out []byte)` —— 卦象文本解码为字节流
- `verify(input str) (ok bool)` —— 文本是否只由卦象字符或 `〇` 组成

## 构建与测试

```sh
no build nogua64            # 产物位于 nogua64/dist/nogua64
no test nogua64/tests       # 运行测试
no vet nogua64              # 静态检查
```

## 文档

- [`CONTRIBUTING.md`](CONTRIBUTING.md) —— 开发者指南：目录结构、构建与测试、Agent 配置、
  CI / 发布、提交约定
- [AGENTS.md](AGENTS.md) —— AI agent 与工作区约定（红线、命令、路由）
- `.agents/` —— 规则与技能的权威来源

## 许可

本项目默认采用 [MIT License](LICENSE)；如需更换许可，请替换 `LICENSE` 并更新本节。
