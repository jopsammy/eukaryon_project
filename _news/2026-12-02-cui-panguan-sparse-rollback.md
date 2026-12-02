---
layout: post
title: cui-panguan：稀疏投机回滚防灾系统 / cui-panguan — Sparse Speculative Rollback for Disaster Prevention
date: 2026-12-02
news: true
related_posts: false
---

Agent 在长程任务里会写文件、跑命令、改环境。一次错误动作可能造成不可逆的破坏，而每一步都打检查点又把成本推得过高。cui-panguan（稀疏投机回滚防灾系统）给出的答案是：不追求每步打点，而是学会在最可能出事的位置打点。

Agents write files, run commands, and mutate environments during long-horizon work. One wrong action can cause irreversible damage, while checkpointing every step is too expensive. cui-panguan, a sparse speculative rollback system for disaster prevention, answers with a different approach: do not checkpoint every step — learn where a checkpoint is most likely to be needed.

## 为什么不用 git

git 是为人的提交与分支协作设计的，不是为 Agent 的持续防灾设计的。它每次要围绕提交和整棵树工作，无法把每一次写事件当作 WAL 逐条记录，也无法在 O(1) 内发布一个检查点。更危险的是，git 的破坏性命令可以覆盖或删除未提交内容，hooks、filters 和别名可以执行任意代码，`git restore` 会直接写工作区并绕过治理审计，`git log` 也看不到按动作建立的检查点链。另一个方向同样不可行：如果为了「任意时刻时间旅行」而保留每个中间态，存储会随密度趋近于零而爆炸。

Git is designed for human commits and branch collaboration, not for continuous agent disaster prevention. It works around commits and the whole tree, cannot record every write event as a WAL, and cannot publish a checkpoint in O(1). More dangerously, destructive git commands can overwrite or delete uncommitted work, hooks, filters, and aliases can execute arbitrary code, `git restore` writes the worktree directly and bypasses governance audit, and `git log` cannot show a per-action checkpoint chain. The opposite direction is equally unviable: keeping every intermediate state for "time travel at any moment" makes storage explode as density approaches zero.

## 稀疏投机回滚

cui-panguan 把工具事件流当作预写日志，只在治理边界与风险点放置检查点。它观察事件流，用递归 Hawkes 过程刻画风险的自激发——每步只做 O(1) 状态滚动——再用剪枝与有界预测把候选控制在可计算范围内。最优策略下约 98% 的步骤无需打点（检查点密度约 2%），远低于逐步打点；一旦学习进程不可用，系统立即回退到安全策略。

cui-panguan treats the tool-event stream as a write-ahead log and places checkpoints only at governance boundaries and risk points. It models risk self-excitation with a recursive Hawkes process — each step performs only an O(1) state roll — then applies pruning and bounded prediction to keep candidates computable. Under the best policy, about 98% of steps need no checkpoint (checkpoint density about 2%), far below step-by-step checkpointing; if the learner becomes unavailable, the system immediately falls back to a safe policy.

捕获只记「写」和脏集，不扫全树；存储用逆向补丁、CAS 去重与分层压缩；恢复只回滚受影响路径，采用守卫式逐路径逆向，不抹掉其他人的写入。

Capture records only writes and dirty sets, never scanning the whole tree; storage uses reverse patches, CAS deduplication, and layered compression; recovery rolls back only affected paths with guarded per-path reversal, leaving other writers' work untouched.

## 性能

**覆盖。** 在真实窗口对照中，覆盖达到 oracle 上界的约 84%；在结构化对照中，相对均匀打点提升 51.4% / 62.0%。

**Coverage.** In real-window comparisons, coverage reaches about 84% of the oracle upper bound; in structured comparisons, it improves over uniform checkpointing by 51.4% / 62.0%.

**稀疏度。** 最优策略下约 98% 的步骤无需打点（检查点密度约 2%）。

**Sparsity.** Under the best policy, about 98% of steps need no checkpoint (checkpoint density about 2%).

<figure class="news-figure">
  <img src="{{ '/assets/img/news/cui_panguan_sparsity_coverage.png' | relative_url }}" alt="cui-panguan 的检查点密度与覆盖提升">
  <figcaption>左：实测检查点密度约 2%，约 98% 的步骤无需打点；右：相对均匀打点的覆盖率提升随决策规模增长。</figcaption>
</figure>

<style>
.news-figure { margin: 1.8rem auto; text-align: center; }
.news-figure img { display: block; width: 100%; max-width: 100%; height: auto; margin: 0 auto; }
.news-figure figcaption { margin-top: 0.6rem; font-size: 0.85rem; line-height: 1.5; opacity: 0.72; }
</style>

**收敛速度。** 冷启动即带稀疏先验，不需要从零学起；对结块型风险，约 10^2–10^3 个决策步即可稳定；对散点型风险不强行学习，直接回退安全策略。

**Convergence.** Cold start carries a sparse prior, so learning does not begin from zero; for clustered risk, the policy stabilizes in roughly 10^2–10^3 decision steps; for scattered risk it does not force learning and falls back to the safe policy.

**性能代价。** 每个核步的决策开销 p50 12.10µs、p99 30.20µs、p999 77.90µs，吞吐 68,493 步/秒；合并后 p99 仅为原生路径的 1.11 倍。39.8 分钟、9 个独立进程块的长稳运行没有泄漏、没有重启、没有孤儿进程。

**Cost.** Per-kernel-step decision overhead is p50 12.10 µs, p99 30.20 µs, p999 77.90 µs, with 68,493 steps/s throughput; merged p99 is only 1.11× the native path. A 39.8-minute soak across nine independent process blocks showed no leaks, no restarts, and no orphan processes.
