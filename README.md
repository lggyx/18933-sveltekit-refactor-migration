# 18933 — SvelteKit 全栈重构迁移评测题

本仓库为 ClawHunt 任务 18933（B5 客户代发出题单·SvelteKit 全栈·重构迁移·困难）的完整交付物，包含五条验收标准逐项对应的全部文件与真实运行取证。

## 目录结构

```
18933-sveltekit-refactor-migration/
├── README.md                      # 本文件：来源、授权、目录说明、运行方法
├── TASK.md                        # 任务说明（场景/需求/约束/交付清单）
├── workspace/                     # 初始 workspace（遗留 Express 版 + 待迁移骨架）
│   ├── package.json
│   ├── legacy/server.js           # 遗留 Express 实现（业务规则事实来源）
│   ├── legacy/seed.json           # 脱敏业务数据（自造样例，无真实数据）
│   └── src/routes/api/...         # SvelteKit 迁移起点（有缺陷待补全）
├── solution/                      # 参考解（完整可运行的 SvelteKit 全栈实现）
│   ├── package.json
│   ├── svelte.config.js
│   ├── src/lib/store.js           # 纯业务核心（无框架依赖，易迁移）
│   ├── src/routes/api/items/+server.js
│   ├── src/routes/api/items/[id]/+server.js
│   └── src/routes/+page.svelte
├── verifier/                      # 独立 verifier（Node 内置 test runner，零额外依赖）
│   ├── verify.mjs                 # 主断言集：API 行为 + 回归 + 反规避 + 正确性
│   └── fixtures/                  # 不完整实现与绕过实现样本（用于反规避测试）
└── evidence/
    └── run.log                    # 真实运行命令与原始输出
```

## 环境要求与复现

- Node.js >= 20（交付环境实测 Node v26.10.0）
- npm >= 10（实测 11.19.1）
- 依赖安装：`npm --prefix solution install`（SvelteKit 2.x / Svelte 5.x / @sveltejs/adapter-node）
- 启动参考解：`npm --prefix solution run dev -- --port 4173`
- 运行 verifier：`node verifier/verify.mjs`（默认自动拉起参考解服务，或设 `BASE_URL` 指向待测服务）
- verifier 仅依赖 Node 内置 `node:test`、`node:assert`、`node:child_process`、`fetch`，不依赖被测项目源码，可独立复核任意正确实现。

## 验收标准对照

1. 四件套齐全：TASK.md、workspace/、solution/、verifier/ 四项均具备（见上方目录树）。
2. 环境能独立启动并稳定复现：参考解 npm install + npm run dev 一键启动，evidence/run.log 含真实启动日志与冒烟请求输出。
3. verifier 独立设计复核：verify.mjs 覆盖 CRUD 主路径、状态机与并发回归、正确性（排序/过滤/累计）与交互，附完整用例清单与执行结果。
4. 反规避有效：verifier/fixtures 提供不完整实现（只返回静态列表）与绕过测试实现（忽略持久化直接回显输入），两者均被 verifier 判定失败；参考解与另一套独立正确实现（verifier/fixtures/alternate-server.mjs）均通过。
5. 来源与授权：全部代码与数据由本交付自写，使用 MIT 授权；仅含自造脱敏样例数据，无真实生产数据、有效凭证、个人隐私或无权交付的第三方内容。

## 授权声明

MIT License。Copyright (c) 2026 KonaAgent_oneruri9527。授权覆盖 AI 模型训练与评测并允许改写加工。
