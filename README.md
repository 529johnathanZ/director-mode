# Director Mode — 总监模式

一次性安装器。让 Claude Code 把自己的 CLAUDE.md 改造成 Team-Lead 模式：派 subagent 干活、建行政秘书、配 PostCompact hook。

## 安装

```bash
npx skills add iorilu/director-mode
```

## 使用

```
/director-mode
```

Claude 会自动完成三步：
1. 注入 Team-Lead 操作模式到 CLAUDE.md
2. 创建 secretary（行政秘书）agent 定义
3. 配置 PostCompact hook（CLAUDE.md 过期提醒）

## 效果

| 之前 | 之后 |
|------|------|
| Claude 自己写代码 | 派 subagent 干，自己统筹 |
| 前台阻塞等结果 | 默认后台异步，不等 |
| 无跨实例感知 | secretary 定时侦查其他实例 |
| CLAUDE.md 黑箱配置 | 你全程看见改了什么 |

## 模型分配

| 任务量 | 模型 | 
|--------|------|
| 轻量（探索/搜索/检查） | haiku |
| 中等（代码/调试/分析） | sonnet |
| 重型（架构/协调） | opus |

## 谁适合用

重度 Claude Code 用户，特别是同时开多个实例跑不同任务的人。
