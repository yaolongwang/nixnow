# NixNow

零锁定、全透明的本地开发环境脚手架。

`NixNow` 想解决一个很现实的问题：很多开发者并不排斥 Nix 本身，而是讨厌那些把 Nix 再包一层、最后既失去灵活性又不好排查问题的工具。这个项目的目标不是重新发明一种“更简单的 Nix 语言”，而是提供一套围绕原生 Nix 的自动化工作流，帮助人类开发者和 AI Agent 更快地完成开发环境初始化、依赖搜索和依赖维护。

最终产物不是隐藏细节的私有配置，而是标准、可读、可手改的 `flake.nix` 或 `shell.nix`。你随时都可以脱离 `NixNow` 继续维护项目，不会被工具反向锁死。

## 为什么做这个项目

现有一些开发环境工具喜欢把 Nix 封装在 JSON 或固定 schema 后面。它们在“装几个常见包”这件事上很顺手，但一旦你要做下面这些事情，体验就会迅速变差：

- 增加自定义环境变量
- 配置 `shellHook`
- 覆盖某个依赖版本
- 加入编译期 flag、系统库或 patch
- 让 AI Agent 安全地修改依赖而不是乱改配置

`NixNow` 的思路很直接：

- 不做 DSL，不发明新语法
- 不隐藏 Nix 结构
- 只自动化那些机械、重复、容易出错的步骤
- 尽量把每一步都做成对人类和 AI 都友好的 CLI

## 项目目标

`NixNow` 主要服务两类用户：

- 人类开发者：想尽快拥有一个可工作的 Nix 开发环境，但不想从零啃完整套 Nix 语法
- AI Agent：需要在用户项目里可靠地安装、移除、列出开发依赖，并且避免把 `flake.nix` 改坏

围绕这个目标，项目会提供一组清晰的命令：

- `nixnow setup`：初始化全局 `direnv` / `nix-direnv` 环境
- `nixnow init`：在当前项目生成标准 Nix 模板
- `nixnow search`：搜索 Nixpkgs 包
- `nixnow add`：安全地向项目中添加依赖
- `nixnow rm`：安全地从项目中移除依赖
- `nixnow list`：列出当前项目依赖

## 核心原则

- 零锁定：生成的是标准 Nix 文件，不依赖私有格式
- 全透明：工具做过什么，用户看得见、改得动
- AST 安全修改：依赖增删走语法树，而不是正则替换
- AI First：读取命令支持 `--json`，交互命令支持 `-y`
- 默认幂等：重复执行不应该把环境越搞越乱

## 当前状态

项目目前仍处于早期开发阶段，仓库正在搭建基础开发环境和产品规格。也就是说：

- 愿景、CLI 设计和实现路径已经比较明确
- Rust CLI 主体还在逐步落地
- README 中提到的部分命令目前是目标设计，而不是已经全部发布的稳定功能

如果你是第一次看到这个仓库，可以把它理解为一个正在建设中的、面向 Nix 开发环境自动化的工具项目。

## 计划中的使用体验

下面是 `NixNow` 未来希望提供的典型工作流：

```bash
# 全局只需做一次
nixnow setup -y

# 在项目目录初始化 Nix 开发环境
nixnow init

# 搜索你要的包
nixnow search nodejs --json

# 添加依赖
nixnow add nodejs
nixnow add python311

# 查看当前依赖
nixnow list --json

# 移除依赖
nixnow rm python311
```

这套流程的关键点在于：包的增删由工具安全处理，但生成出来的 Nix 文件仍然是你自己的、标准的、可直接维护的配置。

## 技术方案

项目使用 Rust 构建 CLI，原因主要有两点：

- 可以借助成熟的 Nix AST 解析库实现更安全的代码修改
- 可以编译成单一二进制，方便发布和分发

计划中的技术栈包括：

- `Rust`
- `clap`
- `serde`
- `serde_json`
- `rnix` / `rnix-parser`

## 本仓库的开发环境

当前仓库使用 `nix-direnv` + `shell.nix` 管理开发环境。开发本项目时，推荐使用下面的方式进入环境：

1. 安装 Nix
2. 安装 `direnv` 和 `nix-direnv`
3. 确保你的 shell 已注入 `direnv hook`
4. 在 `~/.config/direnv/direnvrc` 中加入：

```bash
source "$HOME/.nix-profile/share/nix-direnv/direnvrc"
```

5. 进入仓库后执行：

```bash
direnv allow
```

当前开发环境主要包含：

- `rustc`
- `cargo`
- `rust-analyzer`
- `rustfmt`
- `clippy`

## Roadmap

### Phase 1

完成一个最小可行原型：

- 能解析一个固定格式的 `flake.nix`
- 能读取依赖列表
- 能向依赖列表插入新包
- 能把修改安全写回文件

### Phase 2

补齐 CLI 骨架和初始化能力：

- 完成 `init`
- 完成 `setup`
- 支持基础错误处理

### Phase 3

补齐包查询与依赖读取：

- 完成 `search`
- 完成 `list`
- 优化输出格式

### Phase 4

补齐 AI 友好能力和工程质量：

- 为读取命令提供稳定 `--json`
- 为交互命令提供 `-y` / `--yes`
- 完善测试、错误处理和边界情况

## 适合谁参与

如果你对下面这些方向感兴趣，这个项目会很适合你：

- Nix / Nixpkgs
- Rust CLI 开发
- AST 解析与代码修改
- 开发工具链自动化
- 面向 AI Agent 的工具设计

欢迎提出 issue、讨论命令设计、补充边界情况，或者直接参与实现。

## 项目愿景的一句话总结

`NixNow` 不是要替代 Nix，而是要让更多人和更多 AI 能更稳、更快、更放心地用上原生 Nix。
