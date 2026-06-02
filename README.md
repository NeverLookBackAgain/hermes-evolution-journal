# hermes-evolution-journal

> 关于 **Hermes Agent** 的学习与进化记录 — by lucas
> A learning & evolution journal of **Hermes Agent** — by lucas

记录 Hermes Agent 在实际使用中：
- 🧪 各类实验、调优、踩坑
- 🛠 工具链、skill、profile 的演化
- 💡 关键决策的"为什么"和后续验证
- 📈 性能、上下文、路由、备份等基础设施迭代

Documenting Hermes Agent in real-world use:
- 🧪 Experiments, tuning sessions, pitfalls encountered
- 🛠 Evolution of toolchain, skills, profiles
- 💡 The "why" behind key decisions and later verification
- 📈 Infrastructure iterations: performance, context, routing, backups

不是产品代码仓库 — 是**「Hermes 怎么变强」的成长日志**。
Not a product codebase — a **growth journal of how Hermes gets stronger**.

---

## 目录约定 / Directory Convention

```
hermes-evolution-journal/
├── README.md                ← 本文件 / this file
├── .gitignore
├── experiments/             ← 单点实验记录（含失败的）/ Single-point experiment records (incl. failures)
│   └── YYYY-MM-DD-<topic>.md
├── decisions/               ← 关键架构/配置决策（含 why + trade-off）/ Key architectural / config decisions
├── skill-iterations/        ← skill 的 v1 → v2 → ... 演进 / Skill evolution v1 → v2 → ...
├── infrastructure/          ← 备份、SSH、Cloudflare、Hindsight 等 / Backups, SSH, Cloudflare, Hindsight, etc.
├── retrospectives/          ← 阶段性回顾、季度复盘 / Periodic retrospectives & quarterly reviews
└── raw/                    ← 日志、dump、原始数据（按需）/ Logs, dumps, raw data (as needed)
```

## 约定 / Conventions

- 每篇 `experiments/YYYY-MM-DD-<topic>.md` 开头三段：**目标 / 做法 / 结论**
- 失败的实验也要写 — 写明失败原因比只记录成功更有价值
- commit message 风格：`<type>(scope): subject`，例如 `exp(cloudflare): try Tunnel vs reverse-proxy`

For every `experiments/YYYY-MM-DD-<topic>.md`, start with three sections: **Goal / Approach / Conclusion**.
Failures get written up too — recording why something failed is more valuable than only logging successes.
Commit message style: `<type>(scope): subject`, e.g. `exp(cloudflare): try Tunnel vs reverse-proxy`.

---

_由 lucas 私人维护。Maintained privately by lucas._

<!-- Hello from PR preview! 🧪 This line was added via PR workflow test. -->
