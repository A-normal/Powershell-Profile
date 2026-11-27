# Powershell-Profile

版权所有 © 2026 修仙者一号。许可证：GNU GPL v3.0（GPL-3.0-only）。

这是面向个人多台 Windows 电脑的 PowerShell 7 配置，提供路径跳转、白名单任务、Git 快捷命令、PSReadLine 交互设置和环境自检。仓库只同步通用能力，真实路径和实际任务保存在本机配置中。

## 文件结构

```text
profile.ps1
core/
  core.ps1
  invoke-task.ps1
functions/
  dev.ps1
  git.ps1
  jump.ps1
  linux.ps1
  psreadline.ps1
  run.ps1
install.ps1
env.ps1                 # 可同步：功能与交互配置
location.example.ps1    # 可同步：本机路径模板
tasks.example.ps1       # 可同步：本机任务模板
location.ps1            # 仅本机：真实路径，已被 Git 忽略
tasks.ps1               # 仅本机：真实任务，已被 Git 忽略
```

## 安装

本配置仅正式支持 PowerShell 7。克隆仓库后，在仓库根目录执行：

```powershell
pwsh -NoProfile -ExecutionPolicy Bypass -File .\install.ps1
```

安装器会：

1. 将仓库路径写入用户环境变量 `PS_PROFILE_ROOT`。
2. 在 PowerShell 7 的 `$PROFILE.CurrentUserCurrentHost` 中安装带标记的加载器。
3. 只替换本项目自己的加载区块，不改动 `$PROFILE` 中的其他内容。

仓库移动后重新执行一次安装器即可。若严格要求脚本输出不受任何 Profile 影响，使用 `pwsh -NoProfile`。

## 本机配置

首次使用时复制两个模板：

```powershell
Copy-Item .\location.example.ps1 .\location.ps1
Copy-Item .\tasks.example.ps1 .\tasks.ps1
```

`location.ps1` 保存路径键和真实目录：

```powershell
$global:PSProfileConfig.Paths = [ordered]@{
    project = 'C:\Path\To\Project'
    repo    = 'C:\Path\To\Repositories'
}
```

路径键会成为 `j` 的参数，也可被任务通过 `PathKey` 引用。新增路径只需修改本机文件。

`tasks.ps1` 保存开发任务和运行目标。任务必须把可执行程序与参数数组分开声明；需要串行处理时可以配置 `Steps`：

```powershell
$global:PSProfileConfig.Development = [ordered]@{
    project = [ordered]@{
        PathKey       = 'project'
        DefaultAction = 'action'
        Actions       = [ordered]@{
            action = [ordered]@{
                Steps = @(
                    [ordered]@{
                        Executable = 'tool'
                        Arguments  = @('first')
                    }
                    [ordered]@{
                        Executable = 'tool'
                        Arguments  = @('second')
                    }
                )
            }
        }
    }
}
```

`dev` 和 `run` 只执行配置表中精确匹配的项目、目标和动作，不接受额外参数。项目或运行目标配置了 `DefaultAction` 时可以省略动作，例如 `dev project` 等同于 `dev project action`。任务执行器不使用 `Invoke-Expression`，不会解释或拼接命令字符串。多个步骤按照配置顺序执行，任一步骤失败都会停止后续步骤。配置了工作目录时，执行结束后会恢复原目录；子目录也不能越过对应的项目根目录。

`dev` 项目可配置 `DefaultAction`，省略动作时执行该默认动作；未配置默认动作时显示可用动作。

## 可同步配置

`env.ps1` 保存功能开关和 PSReadLine 设置，不包含真实路径或实际任务：

```powershell
$global:PSProfileConfig = [ordered]@{
    Features = [ordered]@{
        Jump       = $true
        Dev        = $true
        Git        = $true
        Run        = $true
        Linux      = $true
        PSReadLine = $true
    }
    Paths       = [ordered]@{}
    Development = [ordered]@{}
    RunTargets  = [ordered]@{}
}
```

PSReadLine 仅在交互式终端中配置，默认使用历史预测和列表视图；上下方向键按照已输入的前缀搜索历史命令。

关闭 `Jump`、`Dev`、`Git`、`Run` 或 `Linux` 后执行 `pp reload`，对应命令会从当前 Shell 中卸载。所有相关功能都关闭时，不会读取本机路径和任务配置；帮助和自检也会按功能开关过滤。

## 命令说明

直接执行 `pp` 或 `pp help` 可以随时查看简要用法。

| 命令 | 用途 |
| --- | --- |
| `pp help` | 显示简要命令说明 |
| `pp doctor` | 检查 PowerShell、加载器、路径、任务和外部依赖 |
| `pp reload` | 在当前窗口重新加载配置与函数 |
| `pp root` | 进入本仓库目录 |
| `j <名称>` | 进入 `location.ps1` 中配置的目录 |
| `dev <项目> [动作]` | 在项目目录中执行预设开发任务；可使用默认动作 |
| `run <目标> [动作]` | 启动预设应用或运行环境 |
| `g f` | 执行 `git fetch --all --prune` |
| `g sync` | 全量获取远端并安全快进同步所有本地跟踪分支（Plumbing 毫秒级更新） |
| `g vv` | 查看本地分支及其上游 |
| `g sw <分支>` | 使用 `git switch` 切换分支 |
| `g swp <分支>` | 切换成功后使用 `git pull --ff-only` 同步分支 |
| `g r <v\|a>` | 查看远端，或添加远端名称和 URL |
| `g s` | 查看本地分支当前状态 |
| `g st <l\|a\|d\|p>` | 列出、应用、删除或创建 stash |
| `ll [-a\|-h\|-t\|-r] [路径]` | 格式化查看目录或文件，默认以易读单位显示大小，支持 `-la` 等组合参数 |
| `port [端口号]` | 查看占用端口的连接与所属进程，无参时列出所有处于 Listen 状态的端口 |
| `cp [-r\|-f\|-rf] <源...> <目标>` | 复制文件或目录，自动将 `-rf/-f/-r` 转义为 PowerShell 的 `-Recurse -Force` |
| `mv [-f] <源...> <目标>` | 移动文件或目录，支持 `-f` 强制覆盖 |
| `rm [-r\|-f\|-rf] <路径...>` | 删除文件或目录，自动将 `-rf/-f/-r` 转义为 PowerShell 的 `-Recurse -Force` |

`g r v` 对应 `git remote -v`，`g r a <名称> <URL>` 对应 `git remote add`，添加后不会自动获取远端内容。

`g st l` 列出 stash；`g st a [序号]` 应用指定或最新 stash；`g st d <序号>` 删除指定 stash；`g st p <说明>` 使用 `git stash push -u -m` 保存包含未跟踪文件的修改。删除操作必须明确提供非负整数序号。

`g pack [分支] [提交数] [输出目录]` 默认把当前分支最近 5 个提交打包到桌面。`g pack dev-usage 5` 打包指定分支，`g pack HEAD 10` 调整当前分支的提交数。ZIP 文件名包含分支名和时间，分支名中的 `/` 等文件名非法字符会替换为 `_`。

包内的 `files/` 保存所选提交涉及且在分支末尾仍存在的文件，遵循 Git 归档属性。`commits.diff` 按提交拓扑顺序从旧到新保存提交说明和补丁，包含删除、重命名和二进制改动。合并提交以第一父提交为基准生成补丁。可以从仓库子目录运行，打包读取已提交的内容。

`g sync` 采用 Git Plumbing 底层命令机制：首先执行 `git fetch --all --prune`；对当前分支使用 `git merge --ff-only` 更新工作区与索引，对非当前分支使用 `git update-ref` 毫秒级原子更新引用指针，无需切换分支且不触碰工作区；若检测到分支分叉、包含未推送提交（Ahead）或上游已删除（Gone），将自动跳过并输出清晰的状态汇总表。

`ll` 支持组合参数（如 `ll -la`、`ll -lh`、`ll -lt`）和路径参数；`port` 支持单端口精确定位（如 `port 8080`、`port :8080`）或无参数列出所有监听端口；`cp`、`mv`、`rm` 覆盖了原生别名，支持常见的 Linux 参数习惯，避免原生命令因 `-rf` 参数报错。

`j`、`dev` 和 `run` 会根据本机配置动态提供 Tab 补全；`port` 支持补全当前监听端口；`g` 会补全一级命令以及 `r`、`st` 的二级动作。所有入口在缺少参数时都会显示简短用法，不进入 PowerShell 的参数补问。

## 自检与修复

```powershell
pp doctor
```

`pp doctor` 会检查本机配置结构、路径引用、工作目录边界和任务依赖，只报告 `OK / WARN / FAIL`，不会执行任务、安装软件、重写加载器或修改配置。

若加载器或 `PS_PROFILE_ROOT` 有问题，在 PowerShell 7 中重新执行：

```powershell
pwsh -NoProfile -ExecutionPolicy Bypass -File .\install.ps1
```

外部依赖不会由本仓库安装。启用相关功能前，应自行准备对应工具。

## 许可证

本项目采用 GNU General Public License v3.0（GPL-3.0-only）。
