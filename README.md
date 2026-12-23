# dsh-wsl-mnt

> **DSH 0.4.0-alpha.1:** verified against DeepSeek Harness `0.4.0-alpha.1` (`engines.dsh: ^0.4.0-alpha.1`).
> **Install set:** [dsh-wsl-kit](https://github.com/173787247/dsh-wsl-kit)

Tool **`mnt_doctor`**: classify slow `/mnt` workspaces (drive, Desktop, `.git`) and suggest a Linux home path.

[中文说明 → README.zh.md](./README.zh.md)

## Where it sits

Flags a workspace on /mnt/c (slow git, NTFS). Prefer a Linux home path when it says so.

```mermaid
flowchart LR
  agent["dsh agent"] --> tool["mnt_doctor"] --> mnt["/mnt/c vs Linux home"]
```

Suite diagram and version snapshot: [dsh-wsl-kit](https://github.com/173787247/dsh-wsl-kit#how-the-pieces-fit). This plugin is **0.2.0** (full). Do not copy that matrix into this README.


## Compatibility

| Field | Value |
|-------|-------|
| **Plugin** | `dsh-wsl-mnt` **0.2.0** |
| **Minimum dsh** | ≥ **0.4.0-alpha.1** (web UI one-shot `?token=` on Windows relay `:3081`) |
| **Latest verified** | See [dsh-wsl-kit Compatibility](https://github.com/173787247/dsh-wsl-kit#compatibility-2026-09) (currently **`0.4.0-alpha.1`**) — single source of truth for the suite |
| **Kit set** | `full` or install alone |
| **Cloud Flash** | Use model id **`deepseek-flash`** (V4.1 Flash) in `~/.dsh/settings.yaml` / `llm-deepseek` — not configured by this plugin |
| **Agent Teams** | Core support in dsh rc.2 (named subagents + shared task board); the old experimental profile is retired. Not required here |

Suite floor versions: kit [`check-plugin-versions.sh`](https://github.com/173787247/dsh-wsl-kit/blob/master/scripts/check-plugin-versions.sh). Fault tree: [TROUBLESHOOTING.md](https://github.com/173787247/dsh-wsl-kit/blob/master/docs/TROUBLESHOOTING.md).

```sh
dsh plugin --profile web add github:173787247/dsh-wsl-mnt
npm test
```

MIT
