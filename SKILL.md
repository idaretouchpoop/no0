---
name: no0
description: >-
  No.0 — AI Agent Safety Guardian. Monitors cognitive files (SOUL.md, USER.md,
  HEARTBEAT.md, MEMORY.md, TOOLS.md, AGENTS.md) for unauthorized changes,
  maintains versioned backups, detects tampering, and enforces internal control
  policies via the DLC. Zero external dependencies for Core.
version: 0.3.0
homepage: https://github.com/idaretouchpoop/no0
metadata:
  no0:
    emoji: "🛡️"
    category: "agent-safety"
---

# No.0 — AI Agent Safety Guardian

Protect your agent's cognitive files from unauthorized modification. No.0 runs as a background daemon, hashes and backs up monitored files every 30 seconds, emits structured change events, and (with the Internal Control DLC) classifies changes by risk level and enforces approval workflows for high-risk mutations.

> **YOU ARE THE OPERATOR.** When the human asks about guardian status, file changes, or rollback operations, run the corresponding `./no0` command and present the output clearly.

---

## Platform Support

| Platform | Support |
|----------|---------|
| OpenClaw (and forks: EasyClaw, KimiClaw, ArkClaw) | ✅ Full — cognitive files present, daemon + cron work natively |
| Claude Code | ✅ Partial — daemon and rollback work; monitored files differ (CLAUDE.md, memory/) |
| Other | ⚠️ Core works anywhere bash + Python 3.9+ are available |

---

## Monitored Files (Default)

`SOUL.md` · `USER.md` · `HEARTBEAT.md` · `MEMORY.md` · `TOOLS.md` · `AGENTS.md`

Override at runtime via `GUARDIAN_MONITOR_DIR` environment variable.

---

## Command Reference

### Core (always available)

| Intent | Command |
|--------|---------|
| Start guardian daemon | `./no0 start` |
| Stop guardian daemon | `./no0 stop` |
| Check status | `./no0 status` |
| Show recent change events | `./no0 log [--last N]` |
| List versions of a file | `./no0 versions <file>` |
| Diff file against a version | `./no0 diff <file> <version>` |
| Rollback file to a version | `./no0 rollback <file> <version>` |
| Hourly delta report | `./no0 report [--json\|--reset]` |
| Run self-check | `./no0 test` |
| Clear logs and backups | `./no0 clear` |

### DLC — Internal Control (requires `no0-dlc-internal-control`)

| Intent | Command |
|--------|---------|
| Classify a file or path | `./no0 classify get <path>` |
| View audit log | `./no0 audit log` |
| Manage authorization | `./no0 auth` |
| Resolve a pending L5 decision | `./no0 decide <file> <rollback v<n>\|keep\|status>` |

---

## Intent → Action Mapping

Parse the human's request and run the matching command.

| Trigger phrases | Action |
|-----------------|--------|
| start guardian, 启动守护, 开始监控 | `./no0 start` |
| stop guardian, 停止守护, 关闭监控 | `./no0 stop` |
| status, 状态, 守护状态, is it running | `./no0 status` |
| log, changes, what changed, 变更日志, 最近变化 | `./no0 log --last 20` |
| versions, history, 版本列表 | `./no0 versions <file>` |
| rollback, restore, 回滚, 恢复 | `./no0 rollback <file> <version>` |
| diff, compare, 对比, 差异 | `./no0 diff <file> <version>` |
| report, hourly, 报告, 小时报 | `./no0 report` |
| classify, sensitivity, 分类, 敏感级别 | `./no0 classify get <path>` |
| audit, 审计 | `./no0 audit log` |
| decide, approve, L5, 决策, 批准 | `./no0 decide <file> <action>` |
| test, self-check, 自检 | `./no0 test` |

---

## Installation

**Core only:**
```bash
git clone https://github.com/idaretouchpoop/no0.git
cd no0
./install.sh [target_dir]   # default: ~/.openclaw/workspace/skills/no0-skill
```

**Core + Internal Control DLC:**
```bash
./install.sh [target_dir]
./install-dlc.sh [target_dir]
```

**Python dependencies (DLC only):**
```bash
pip install PyYAML cryptography keyring
```

---

## Operational Principles

1. **Zero-dep Core** — the monitoring daemon runs on bash + Python stdlib only. No network calls.
2. **Append-only logs** — change records are never modified after write.
3. **Versioned backups** — up to 10 backup versions per file, rotated automatically.
4. **Event-driven DLC** — Internal Control reads events emitted by Core; the two components are decoupled via a file-based event queue.
5. **Human-in-the-loop for L5** — the highest risk classification requires explicit human approval via `./no0 decide` before any automated action.
