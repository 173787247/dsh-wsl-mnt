# dsh-wsl-mnt

> **DSH 0.4.0-alpha.2：** 已适配 DeepSeek Harness `0.4.0-alpha.2`（`engines.dsh: ^0.4.0-alpha.2`）。

> **套件安装：** 见 [dsh-wsl-kit](https://github.com/173787247/dsh-wsl-kit)。

工具 **`mnt_doctor`**：判断工作区是否在慢速 `/mnt/c`（Desktop/Downloads、是否有 `.git`），并建议 `~/src/…`。

[English → README.md](./README.md)

## 在套件里的位置

标出工作区在 /mnt/c（git 慢、NTFS）。提示时应改用 Linux home。

```mermaid
flowchart LR
  agent["dsh agent"] --> tool["mnt_doctor"] --> mnt["/mnt/c 对比 Linux home"]
```

整套关系图和版本快照：[dsh-wsl-kit 中文说明](https://github.com/173787247/dsh-wsl-kit/blob/master/README.zh.md)。本插件是 **0.2.0**（full）。不要把那份总表抄进本 README。


## 兼容性

| 项 | 值 |
|----|----|
| **插件** | `dsh-wsl-mnt` **0.2.0** |
| **最低 dsh** | ≥ **0.4.0-alpha.2**（Windows 中继 `:3081` 一次性 `?token=`） |
| **最新验证** | 以 [dsh-wsl-kit 兼容性](https://github.com/173787247/dsh-wsl-kit#compatibility-2026-09) 为准（当前 **`0.4.0-alpha.2`**）— 套件唯一真源 |
| **套件档位** | `full` 或单独安装 |
| **云端 Flash** | settings / `llm-deepseek` 使用 **`deepseek-flash`**（V4.1 Flash）；本插件不配置模型 id |
| **Agent Teams** | dsh rc.2 由核心支持（具名子代理 + 共享任务板）；旧实验 profile 已退役。本插件不依赖 |

套件版本地板：[`check-plugin-versions.sh`](https://github.com/173787247/dsh-wsl-kit/blob/master/scripts/check-plugin-versions.sh)。故障树：[TROUBLESHOOTING.zh.md](https://github.com/173787247/dsh-wsl-kit/blob/master/docs/TROUBLESHOOTING.zh.md)。

```sh
dsh plugin --profile web add github:173787247/dsh-wsl-mnt
npm test
```

MIT
