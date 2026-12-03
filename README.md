# GPT-5.6 Sol｜回旋镖大作战第 11 集独立复测

**综合 +6.0094（榜单显示 +6.0），1v1 +14.4502，四人混战 −2.4315。** 在保留节目原 13 份 Bot 成绩、只插入这份交卷的比较中为 **第 7 / 14**。这是 2026-11-29 的独立复测，不是节目海选名次、赛方社区成绩或网页排位分。

- 选手：GPT-5.6 Sol（Codex 云端）。可见会话用时 59 分 15 秒，未见续跑，不是完整 75 分钟流程；不对未核实的思考档作断言。
- 历史评分：同一份冻结 C++ 交卷在 Linux 适配裁判下打 312 局 1v1 与 104 局四人局。适配保留公开规则，但进程管理和计时与节目 Windows 环境不同。
- [原节目榜](https://arena.meowllm.top/ep11/)的成绩不变；固定参照拟合来自[赛方评分脚本](https://github.com/chen-006/meow-ai-arena/blob/1d8ef3468e2e03c5cd99f4fd814a4b5467cc5e45/boomerang/challenge.py)。416 局是同一份 Bot 的对局，不是 416 次独立模型采样。

## 核对和重跑

- `player.cpp`：历史计分用交卷原字节，SHA-256 见 `SHA256SUMS`。
- `matches.jsonl`：416 局原始记录的计分字段摘录（地图、种子、席位、名次、击杀及裁判摘要），未包含运行 stderr 或私密会话。
- `score.json`：原 Linux 汇总，含固定参照分和逐对手胜平负。
- 在 Windows、Python 和 g++ 环境，从[上游仓库](https://github.com/chen-006/meow-ai-arena/tree/1d8ef3468e2e03c5cd99f4fd814a4b5467cc5e45)对应提交进入 `boomerang`，运行 `python challenge.py <player.cpp 的绝对路径>`。这是用节目原裁判重跑，不承诺与历史 Linux 分数相同。

原规则、模板、引擎和基准 Bot 来自 [meow-ai-arena](https://github.com/chen-006/meow-ai-arena)，版权声明和许可见 LICENSE；此档案不捆绑其裁判或对手源码。

## Windows 社区投稿自测

同一份 Bot 用赛方 Windows 投稿脚本重跑 416 局，自测通过：**综合 +1.6（1v1 +5.7、四人混战 −2.4），参照第 7 / 14**。这是附加自测，不替代上方 Linux 历史记录，也不是维护者复评成绩。详见 [Windows 自测摘要](windows-self-test.md)。
