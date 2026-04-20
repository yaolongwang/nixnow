# NixNow

**零锁定、全透明的本地开发环境脚手架。**

`NixNow` 目标：帮助用户更快地初始化和维护基于 Nix 的开发环境，同时尽量保留原生 Nix 配置的可读性和可修改性。不引入额外的私有配置格式，生成和维护的仍然是标准的 `flake.nix` 或 `shell.nix`。

## 它解决什么问题

`NixNow` 可以：

- 完成开发环境初始化
- 搜索和维护常用依赖
- 将最终配置保留为标准 Nix 文件，方便继续手动维护

## 面向的使用场景

`NixNow` 主要适用于以下场景：

- 希望快速给项目加上一个可复现的本地开发环境
- 希望让 AI Agent 能安全地读写开发依赖，而不是直接手改 Nix 文件

## 命令

`NixNow` 提供以下命令：

- `nixnow setup`：初始化全局 `direnv` / `nix-direnv` 环境
- `nixnow init`：在当前目录生成标准 Nix 模板
- `nixnow search <keyword>`：搜索 Nixpkgs 包
- `nixnow add <package>`：向项目中添加依赖
- `nixnow rm <package>`：从项目中移除依赖
- `nixnow list`：列出当前项目依赖

其中：

- 读取型命令会支持 `--json`，方便脚本和 AI 使用
- 交互型命令会支持 `-y` / `--yes`，方便无头执行

## 使用方式示例

```bash
# 初始化全局环境
nixnow setup -y

# 在项目目录生成 Nix 配置
nixnow init

# 搜索依赖
nixnow search nodejs --json

# 添加依赖
nixnow add nodejs
nixnow add python311

# 查看当前依赖
nixnow list --json

# 移除依赖
nixnow rm python311
```

## 设计原则

- 生成标准 Nix 文件，不引入私有格式
- 保留配置的透明性和可修改性
- 依赖增删优先通过结构化方式处理，避免脆弱的文本替换
- 兼顾命令行用户和 AI Agent 的使用需求

## 致谢

我们感谢开源社区的出色工作，特别是：

- [NixOS / Nixpkgs](https://github.com/NixOS/nixpkgs)
- [direnv](https://github.com/direnv/direnv)
- [nix-direnv](https://github.com/nix-community/nix-direnv)
- [rnix-parser](https://github.com/nix-community/rnix-parser)
