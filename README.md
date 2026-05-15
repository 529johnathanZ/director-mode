# Director Mode — 总监模式

让 Claude Code 从"一线码农"升级为"技术总监"：默认派 subagent 干活、配行政秘书、安 PostCompact hook。

---

## 这是什么

一个 Claude Code 的一次性安装器 skill。运行 `/director-mode` 后，Claude 会自动修改三个本地文件：

| 文件 | 改动 |
|------|------|
| `CLAUDE.md` | 注入 Team-Lead 操作模式（你不是干活的人，你是派活的人） |
| `~/.claude/agents/secretary.md` | 创建行政秘书 agent（跨实例侦查 + 任务追踪 + 巡检） |
| `~/.claude/settings.json` | 配 PostCompact hook（compaction 后提醒 CLAUDE.md 可能过期） |

改完即焚 — 这个 skill 只运行一次，用完可以删。

---

## 为什么需要

### 问题

Claude Code 默认是一次一个任务的"单线程员工"：
- 你让它写代码，它闷头写到阻塞
- 你让它搜东西，它逐行扫目录
- 派了 subagent 就卡住等你下一个指令
- 不知道自己有几个兄弟实例在跑什么

### 解决

| 之前 | 之后 |
|------|------|
| Claude 自己写代码，你等着 | 派 subagent 干，Claude 只统筹 |
| subagent 前台阻塞，你不能说话 | 默认后台异步 (`run_in_background: true`) |
| 不知道自己有几条命（其他实例） | secretary 定时侦查本机所有 Claude 实例 |
| CLAUDE.md 悄悄改，Claude 行为变化用户无感知 | skill 全程可见：打开什么文件、改了什么、为什么 |

### 核心理念：去黑箱化

传统做法是把行为规则塞进 CLAUDE.md，用户久了就忘了里面有什么。这个 skill 是**一次性安装器** — 用户调用它，看着它一步步改文件，知道每条规则的来源。

---

## 安装

```bash
npx skills add 529johnathanZ/director-mode
```

或者直接 clone：

```bash
git clone https://github.com/529johnathanZ/director-mode.git \
  ~/.claude/skills/director-mode
```

## 使用

```
/director-mode
```

Claude 自动完成三步，每步汇报：

```
Step 1 → 读 CLAUDE.md → 注入 Team-Lead 操作模式 → ✓
Step 2 → 建 secretary agent 定义文件 → ✓  
Step 3 → 配 PostCompact hook → JSON 验证 → ✓

总监模式已激活。下次新开会话生效。
```

## 效果演示

### 安装前

```
用户: 帮我查一下所有 JS 文件里有没有 SQL 注入
Claude: [开始逐文件 Grep...]  // 阻塞中，不能说话
Claude: [10分钟后] 查完了，结果如下...
```

### 安装后

```
用户: 帮我查一下所有 JS 文件里有没有 SQL 注入
Claude: 🟡 派 Explore agent 去扫了，马上回来。
         // 不阻塞，你可以接着说别的
Claude: Explore 结果回来了：3 处可疑，分别在...
```

### 秘书巡检

```
用户: 让秘书看看其他 Claude 在干啥
Claude: 🟡 秘书已派出（后台）
Claude: 秘书报告：
        | PID 11256 | idle | AI 群聊模拟器（跑了 17h，建议关）|
        | PID 25288 | busy | 新开的 init 探索 |
        | ... |
```

## 铁律清单

安装后 CLAUDE.md 会包含以下铁律：

1. 任何非平凡任务（>3 步或 >1 文件）→ **必须 spawn subagent**
2. **默认 `run_in_background: true`** — 不阻塞，保持响应
3. haiku → 轻量探索 · sonnet → 代码修改/调试 · opus → 架构协调
4. agent 完成后 → **汇总向用户汇报**
5. secretary 负责巡检、侦查、追踪

## 兼容性

| 操作系统 | 支持 |
|----------|------|
| Windows | ✅（PowerShell） |
| macOS | ✅（bash/zsh） |
| Linux | ✅（bash） |

路径全部用 `<HOME>` 占位，安装时 Claude 自动替换为实际路径。

## 安全

- 纯本地操作，不联网
- 不改代码，只改 Claude 自己的配置文件
- PostCompact hook 是只读提醒，不做任何自动操作
- 跨实例侦查：只读（`Get-Content` / `claude logs`），绝不 SendMessage

## FAQ

**Q: 用完后可以删吗？**
A: 可以。skill 是一次性的，改完本地文件后不再需要。

**Q: 怎么关闭总监模式？**
A: 删掉 CLAUDE.md 里的 `OPERATING MODE: TEAM-LEAD` 区段即可。

**Q: 秘书会一直跑吗？**
A: 不会。秘书按需 spawn，每次跑完自动退出。除非你定时 `/loop` 它。

**Q: 多台机器需要每台都装吗？**
A: 对。在每台机器的 Claude Code 里各跑一次 `/director-mode`。

## License

MIT
