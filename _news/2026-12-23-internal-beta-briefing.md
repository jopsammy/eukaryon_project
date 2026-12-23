---
layout: post
title: 幕上神迹灯一盏——Eureka Agent 内测说明会 / One Lamp Behind the Screen — The Eureka Agent Internal Beta Briefing
date: 2026-12-23
news: true
related_posts: false
---

2026 年 12 月 23 日，Eureka Agent 内测正式启动。启动当天举行的内测说明会题为「幕上神迹灯一盏（One lamp behind the screen works miracles）」，面向身边的朋友，朴素、纯粹地讲了三幕：过去、现在、未来。贯穿三幕的只有一句话：**实践，非演出**。

On December 23, 2026, the Eureka Agent internal beta officially begins. That day's briefing, titled "One lamp behind the screen works miracles", walked friends through three acts — past, present, and future — plainly and purely. One line runs through all three: **practice, not performance**.

内测版的下载与发布信息见 [Eureka Agent 1.0.0-o 内测版正式启动]({{ '/news/2026-12-23-internal-beta-launch/' | relative_url }})。

For download and release details, see [Eureka Agent 1.0.0-o Internal Beta Launch]({{ '/news/2026-12-23-internal-beta-launch/' | relative_url }}).

## 第一幕 · 过去：因果与工程 / Act I · Past: Causality and Engineering

动因很朴素：没有什么感人的故事，只是希望 AI 能帮忙干活。2025 年底，为取证去验当时 benchmark 的掌上明珠 HLE，于是造出最早的循环系统 v4（那时还没叫 AC 范式），并用古法统计学捅出了 HLE 题目有问题。当时的智能与工具水平，和今天根本不可同日而语。由此延伸出的实践命题是：如何解决 2000 道超高难度题——它的上层问题，就是后来很火的长程（long-horizon）。

The motivation is plain: no touching story, just the hope that AI can help get work done. In late 2025, to gather evidence, we verified HLE, then the crown-jewel benchmark — building the earliest loop system v4 for the purpose (before it was called the AC paradigm) — and classical statistics exposed flawed HLE questions. The intelligence and tools of that time were nowhere near today's. The practice question that followed: how to solve 2,000 extremely hard problems — whose upstream problem is long-horizon work.

长程一旦走通，下层的三个实践问题随之成为可能：**超复杂问题**（模型有能力，但问题太复杂）；**数手指与上下文窗口**（模型有能力，但物理有墙）；**集群化**（加资源不能有效提升质量与进度）。

Once long-horizon work is solved, three practical problems below it become tractable: **hyper-complex problems** (the model is capable, but the problem is too complex); **counting fingers and the context window** (the model is capable, but physics has walls); and **clustering** (more resources do not reliably raise quality or progress).

从这些实践，加上多年带团队、管项目的经验，抽象出了**长程实践理论**。这一理论的核心假设是：第 i+1 步的关键输入 K<sub>i+1</sub> 无法在第 i 步前由信息集 I<sub>i</sub> 静态折叠（Fold）出来。其上才有 **AC 范式**（锚点—契约）：锚点记录做到哪、边界与依据，契约冻结边界与接口。**AC 范式 v6** 是第一个直接从理论层面构筑的 AI 套件，已在本公司及多家公司实践可行，部分成为其内部核心运作底层架构，截至 7 月约 30 多个项目。它的核心缺陷是依赖 TRAE 平台——明知实践上有约束，表面工程却已到头。

From that practice, plus years of leading teams and projects, came **long-horizon practice theory**. Its core assumption: the key input K<sub>i+1</sub> of step i+1 cannot be statically folded (Fold) out of the information set I<sub>i</sub> before step i. On it stands the **AC paradigm** (anchor–contract): anchors record where we are, the boundaries, and the basis; contracts freeze boundaries and interfaces. **AC Paradigm v6** is the first AI suite built directly from theory. It has been practiced in our own company and several others — some adopted it as internal core architecture — reaching 30+ projects by July. Its core flaw: dependence on the TRAE platform; surface engineering had hit its limit.

于是有了 **Eukaryon Project**，有了今天的 **Eureka Agent**：它既是长程实践理论的工程化产品，也是验证这套理论能否解决几大智能实践问题的实验场。规模：全部 540 万行，自建核心 52 万行（Python 40 万 / TypeScript 8 万 / Rust 2 万及其他），19 个核心模块，617 个测试文件，7661 条静态测试用例，270 万机械活测工件（可理解为专项 ComputerUse）。整个工程过程：人类决策毛总数 4653 次，可追溯约 2775 次，成文决策 314 份，事后回溯关键决策 110 次。**12 月 5 日核心工程全部完成，12 月 23 日内测启动。**

Hence the **Eukaryon Project**, and today's **Eureka Agent** — at once the engineering product of long-horizon practice theory and a proving ground for whether the theory can solve the core practical problems of intelligence. Scale: 5.4 million lines in total; a 520k-line self-built core (Python 400k / TypeScript 80k / Rust 20k + other); 19 core modules; 617 test files; 7,661 static test cases; 2.7 million MDLT artifacts (a dedicated ComputerUse program). Across the project: 4,653 gross human decisions, ~2,775 traceable, 314 documented, 110 key decisions traced in hindsight. **Core engineering was completed on December 5; the internal beta starts on December 23.**

普通人以为 Agent 系统就是原核三步循环（调模型 → 用工具 → 再回注），其实三层核加核外世界才是完整的 Agent 系统。Eureka Agent 的抽象运行架构是：最外表现层投影 → Madoka 抽象（多个子系统）→ 原核层 Prokaryon（双核四平面：运行核 / 真相核；执行面、真相热面、真相冷面、读模型）。核心引擎从零重建（R1 到 R18 迭代）。速度体感确实在 3 倍以上；准确说，是专项优化后极致逼近 API 原生输出速度，而普通系统至少造成约 60% 的 TPS 损耗。

People assume an agent system is the three-step core loop (call model → use tools → feed back); in fact three layers of core plus the outside world make a whole agent system. Eureka Agent's abstract runtime: the outermost presentation projection wraps the Madoka abstraction (multiple subsystems), which wraps the Prokaryon core — two cores (runtime core and truth core) over four planes (execution, truth-hot, truth-cold, read model). The core engine was rebuilt from zero (R1 → R18 iterations). Felt speed is 3×+; precisely, targeted tuning pushes close to native API output speed, while ordinary systems lose at least ~60% of TPS.

<div class="news-figure-row">
  <figure>
    <img src="{{ '/assets/img/news/briefing/paper_fig3_cycle.png' | relative_url }}" alt="论文 Fig.3：原核三步循环">
    <figcaption>论文 Fig.3：调模型 → 用工具 → 再回注——原核三步循环<span class="en">Paper Fig.3: call model → use tools → feed back — the prokaryon three-step loop</span></figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/img/news/briefing/paper_fig1_cortex.png' | relative_url }}" alt="论文 Fig.1：三层核与核外世界">
    <figcaption>论文 Fig.1：Prokaryon–Eukaryon–Cortex 三层核与核外世界<span class="en">Paper Fig.1: three layers of core plus the outside world</span></figcaption>
  </figure>
</div>

<figure class="news-figure">
  <img src="{{ '/assets/img/news/briefing/arch_madoka.svg' | relative_url }}" alt="Eureka Agent 抽象运行架构">
  <figcaption>Eureka Agent 抽象运行架构：表现层投影 → Madoka 抽象（多子系统）→ 原核层（双核四平面）<span class="en">Abstract runtime architecture: presentation projection → Madoka abstraction (subsystems) → Prokaryon core (two cores, four planes)</span></figcaption>
</figure>

<figure class="news-figure">
  <img src="{{ '/assets/img/news/briefing/prokaryon_four_planes.svg' | relative_url }}" alt="双核四平面">
  <figcaption>双核四平面：运行核 / 真相核；执行面 · 真相热面 · 真相冷面 · 读模型<span class="en">Two cores, four planes: runtime / truth core; execution · truth-hot · truth-cold · read model</span></figcaption>
</figure>

<figure class="news-figure">
  <img src="{{ '/assets/img/news/briefing/r1_r18_iteration.svg' | relative_url }}" alt="核心引擎 R1 到 R18 迭代">
  <figcaption>核心引擎从零重建：R1 → R18 迭代（关键轮次 child-stop p50，ms）<span class="en">Core engine rebuilt from zero: R1 → R18 iterations (key child-stop p50 rounds, ms)</span></figcaption>
</figure>

治理三族：**GN-004**（review 核心，性能投影保障，升级自 AC v6）、**Homura**（专注锚点）、**Geass**（专注契约）；后两者依托自建机械化系统才得以造出。推进以 Agent 有效集群式推进为前提，集群树 UI 可随时了解进度、可控、可终止。三种核心模式：**贤者**（满血 Eureka）、**指挥**（主线程作为指挥官）、**疯狂**（预授权，不再与人类交互，推进至任务彻底闭合）；多模型讨论用的指挥·议会模式已正式产品化。纪律约束：**G0-lelouch**（主指挥）、**M4-tenstoneheartslaw**（主协调）、**M4-ringofamphoreus**（主研讨）——调度与演进完全由模型与 Agent 系统自适应演化。

Three governance families: **GN-004** (review core, performance-projection guard, upgraded from AC v6), **Homura** (anchors), and **Geass** (contracts) — the latter two enabled by a self-built mechanized system. Advancement is cluster-style, with a cluster tree UI to see progress anytime, control, and terminate. Three core modes: **Sage** (full-power Eureka), **Commander** (main thread as commander), and **Madness** (pre-authorized, no human interaction, charging to full closure); Commander·Council for multi-model deliberation is now productized. Discipline constraints: **G0-lelouch** (command), **M4-tenstoneheartslaw** (coordination), **M4-ringofamphoreus** (deliberation) — scheduling and evolution emerge adaptively from models and the agent system.

<figure class="news-figure">
  <img src="{{ '/assets/img/news/briefing/cluster_tree.png' | relative_url }}" alt="集群树 UI">
  <figcaption>集群树 UI：随时了解 Agent 集群运行情况，可控、可终止<span class="en">Cluster tree UI: see the agent cluster's progress anytime — controllable, terminable</span></figcaption>
</figure>

专有规划套件 **kongming-eureka-spec** 要与系统挂钩才能满血发挥，与市面普通规划 skill 显著不同：不够复杂的任务，建议直接 oneshot。当任务足够复杂、且超出 kongming 之上（超多线程、超多支线并发、复杂正交相关），须**显式调度 zhongda 规划增强**：AI 只要给钱就能一直干，但人的注意力带宽有上限（高强度运行下最多约 5 条巨支线、每天最多约 10 小时）；zhongda 把已完成的全局规划**二次切分**为人类可直接指挥的控制面，否则人类或工程会裂开。

The dedicated planning suite **kongming-eureka-spec** reaches full power only when wired into the system, and differs markedly from ordinary planning skills: for tasks not complex enough, go straight to oneshot. When a task is complex enough and still overflows kongming (many concurrent branches, orthogonal links), explicitly invoke **zhongda enhancement**: paid AI keeps going, but human attention has a ceiling (at most ~5 giant branches in flight under high intensity, ~10 hours a day); zhongda re-splits a finished global plan into human-directable surfaces, or the human — or the project — cracks.

<figure class="news-figure">
  <img src="{{ '/assets/img/news/briefing/zhongda_scale.png' | relative_url }}" alt="zhongda 复杂规模">
  <figcaption>zhongda 复杂规模：多支线并发与复杂正交相关——人的注意力带宽有上限<span class="en">zhongda complex scale: concurrent branches with orthogonal links — human attention has a ceiling</span></figcaption>
</figure>

长任务还要用到**锚点星座**与**锚点净化**：前者看全局，也看任意支线的现状与计划；后者定期存档、整理工作台。集群推进最怕两件事：状态交接混乱（在 Madoka 抽象下工程化梳理）与节点「呆了」（上游 API 呆、系统不明状态呆、subagent 自杀或死锁 loop）——后者由 **anyaforger-system** 防呆系统以硬 + 软两套手段解决「不进展」。搜索也做了面向长程与集群化的专项优化，避免无界搜索的硬盘超负荷、时间过长与智能损耗。

Long tasks also rely on the **anchor constellation** and **anchor purification**: the former shows the whole and any branch's status and plan; the latter periodically saves and tidies the workbench. Clustered advancement fears two things: chaotic handoffs (structured under Madoka) and a node going "dumb" (upstream API hang, unknown system state, subagent self-kill or deadlock loop) — the latter resolved by **anyaforger-system**, a hard-plus-soft guardrail against "no progress". Search received purpose-built tuning for long-horizon clustered work, avoiding disk overload, long delays, and intelligence loss from unbounded search.

<figure class="news-figure">
  <img src="{{ '/assets/img/news/briefing/anchor_constellation.png' | relative_url }}" alt="锚点星轨 UI">
  <figcaption>锚点星轨：随时了解全局与任意支线的现状与计划<span class="en">Anchor constellation: global progress and any branch's status and plan at a glance</span></figcaption>
</figure>

规模足够大时，**灾难是必然的**——硬（硬件）与软（Agent / LLM）两种灾难都会发生。普通系统陷于两个极端：每步回滚（性能损失且损耗硬件），或放弃抗灾（AI 乱搞拖死工程）。Eureka 完全放弃 git，从理论层面推导出**稀疏投机防灾**，工程化为 **cui-panguan**：基于自回归霍克斯过程，自动运行守护，以极稀疏的投机成本在足够短的步长内学到足够的抗灾效果（写稀疏 1.09% · 回滚 0.0024%）。以及「**波普尔之剑**」：对复杂系统的核心问题不是测试技巧，而是先观测不可观测、不可直接信任的对端，再作判断。

At sufficient scale, **disaster is inevitable** — both hard (hardware) and soft (agent / LLM). Ordinary systems swing to two extremes: rolling back every step (performance loss plus hardware wear), or abandoning resilience (agent chaos stalls the project). Eureka gives up git entirely and derives **sparse speculative resilience** from theory, engineered as **cui-panguan**: built on an autoregressive Hawkes process, always-on, it learns enough resilience within short step horizons at an ultra-sparse speculative cost (write sparsity 1.09% · rollback 0.0024%). And "**Popper's Sword**": for complex systems this is not a testing trick — first observe the unobservable, untrusted counterpart, then judge.

<div class="news-figure-row">
  <figure>
    <img src="{{ '/assets/img/news/briefing/disaster_incident.png' | relative_url }}" alt="真实事故记录：锚点文件被截断为 0B">
    <figcaption>真实事故记录：脚本直写致锚点文件归零，已按快照恢复<span class="en">Real incident: a script overwrite zeroed anchor files; restored from snapshot</span></figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/img/news/briefing/sparse_bars.svg' | relative_url }}" alt="稀疏保留对比">
    <figcaption>稀疏保留对比：全部 15.88% → N90 1.622%（−89.8%）<span class="en">Sparse retention: all 15.88% → N90 1.622% (−89.8%)</span></figcaption>
  </figure>
</div>

## 第二幕 · 现在：本次内测的期望 / Act II · Present: What This Beta Asks

说明会先放了一张 Anthropic 演讲的截图。大厂把工程过程包装成模型能力，叙事抽象为「神化」的唯一智能——多智能体调度、记忆、做梦。这不是批评，正相反：2026 年 4 月上下已完整体验过工程化带来的智能涌现，Anthropic 宣传的每个类人概念在 Eureka 里都能找到对应物，并与长程实践理论完美对齐。皮影戏幕布上的天神，说穿了后面只是一盏灯。即便做到这样，以手感看仍与 Claude Code、Codex 至少差半代——Agent 工程上的差距非常巨大，仍有很大迭代空间。

The briefing opened with a slide from an Anthropic talk. Big firms package engineering as model capability, abstracting it into a single mythic intelligence — multi-agent orchestration, memory, dreaming. This is not a critique; quite the opposite. By April 2026 we had already experienced engineering-driven emergence end to end, and every human-like concept Anthropic advertises finds its counterpart in Eureka, perfectly aligned with long-horizon practice theory. The god on the shadow-play screen is, at bottom, one lamp. Even so, by feel we are still at least half a generation behind Claude Code and Codex — the gap in agent engineering is enormous, with much room to iterate.

<figure class="news-figure">
  <img src="{{ '/assets/img/news/briefing/anthropic_talk.png' | relative_url }}" alt="Anthropic 演讲截图">
  <figcaption>Anthropic 演讲截图：多智能体调度、记忆、做梦等「类人」叙事<span class="en">Anthropic talk screenshot: the human-like narrative — multi-agent orchestration, memory, dreaming</span></figcaption>
</figure>

本次内测的期望有四条：

Four asks for this beta:

1. **在真实实践甚至生产中用它，并给出反馈**：暴露尚未闭环的使用问题，让最基本的功能达到自洽。**Use it for real — in real practice, even production — and tell us what breaks**: expose unclosed usage issues so the most basic functions become self-consistent.
2. **反馈真实、有强烈对比度的案例**：能让普通人一眼看出显著差异的定性对照实验。手头不少案例或只是过程区别，或是私密内部案例，或只有 Eureka 做得出而其他 Agent 根本做不下去——缺少可对照的案例，希望朋友建言或分享惊艳案例。**Bring real, high-contrast cases**: a qualitative controlled comparison anyone can read at a glance. Many existing cases differ only in process, are private/internal, or have no counterpart at all (only Eureka finishes; other agents cannot proceed) — so contrasts are lacking; advice and striking cases are welcome.
3. **构造某种「跑分」**：现有跑分多测基座 / LLM，很少针对 Agent 系统；内测期间这是一项要命的任务，将专项开会推进，欢迎专精此域的朋友分享想法。**Build a benchmark for agent systems**: most benchmarks test the base model; few test the agent system. A critical task for the beta, with a dedicated meeting to follow; specialists are welcome to share ideas.
4. **把工程过程与知识结构化固定下来**：一份技术报告 + 一套高阶使用技巧视频，让工程经验与实践经验固化下来，字面意义上更好地使用 Eureka Agent。**Codify process and knowledge**: a technical report plus a series of advanced usage videos, fixing engineering and hands-on experience in place so everyone can use Eureka Agent better — literally.

另外，当前仅 Windows 版可用；正式版将发行 Windows / macOS / Linux 三平台版本。

Also: only the Windows build is available today; the official release will ship three platform editions — Windows, macOS, and Linux.

## 第三幕 · 未来：已知的工程增强方向 / Act III · Future: Known Enhancements

正式版之后可进一步增强的、明确已知且非假设性的工程部分——既是与前沿 Agent（Claude Code、Codex）的差距，也有超越之处：

Known, non-hypothetical enhancements after the official release — where the gaps to frontier agents (Claude Code, Codex) lie, and where we already exceed them:

- **cui-panguan 下一代**：当前只是第一代可用系统，是可行解而非最优解，但已远好于稠密防灾；全面优化系统与算法是下一步值得研究的课题。**cui-panguan next generation**: today's is a first-generation, usable, feasible solution — not optimal, yet far better than dense prevention; full optimization of system and algorithm is a research topic worth pursuing.
- **压缩系统**：现有压缩是硬暴力 summary，可用但非最优；Claude Code 的五重摘要本质上就是内部 Homura-S-Gun（HSG）系统的成熟工程版子功能；长固定模式线管自压缩已埋好结构，仍待调优。**Compression**: current compression is brute-force summary — usable, not optimal; Claude Code's five-layer summary is essentially a mature production sub-feature of our internal Homura-S-Gun (HSG); long fixed-mode pipeline self-compression is wired but not yet tuned.
- **Eureka Prokaryon 核心**：已有极好性能，但迭代中已知的优化结构仍然存在；单机进入百位数级开发量级时，这部分优化会进一步放大。**Eureka Prokaryon core**: performance is already strong, yet development iterations revealed known structures that can still be optimized; at hundred-scale single-machine development these gains are amplified further.
- **Izsha 系统适配**：专精研究域的 Agent 套件，已在 SpaceX 分析、DeepSeek 私有部署经济分析等公开案例及少量科技公司科研部得到验证；缺陷同样在于依赖 TRAE 平台，短期内即可完成向其他 Agent 系统的适配。**Izsha adaptation**: a research-domain suite validated in SpaceX analysis, DeepSeek private-deployment economics, and corporate research teams; its flaw is TRAE dependence, and adaptation to other agent systems can be completed in the short term.
- **山鲁佐德系统**：专精 Design 域。裸 API 下即使 SOTA 也无法复现常规设计域案例；给予充分工程配套后，Eureka Agent 已涌现出极强的设计域产品交付能力；尚未完全验证，也未构思好一般化系统结构，需要额外推导 Design 域的长程实践经验。**Scheherazade**: a design-domain suite. With a raw API, a bare agent cannot reproduce standard design cases even at SOTA; with full engineering support, Eureka Agent shows strong design-domain delivery. Not yet fully validated, with no general structure yet conceived — design-domain long-horizon practice remains to be derived.
- **多机联动操作系统**：单机开发受 CPU、GPU、内存、硬盘共同约束；理想方案是在足够复杂任务下通过多物理机联动，使 Agent 系统超越单体硬件。工程期间已有可行尝试但不具一般性；一般化产品化后，旧手机、旧电脑、任何有算力的设备都可被整体调度。**Multi-machine OS**: single-machine development is bound by CPU, GPU, memory, and disk; ideally, linked machines let the agent system exceed single-hardware limits. Feasible trials exist but are not yet general; once productized, old phones, old PCs, any device with compute can be scheduled together.
- **ComputerUse**：完全是工程性能力。270 万 MDLT 工件、每天过万次真实测试，就是 Eureka Agent 的专项 ComputerUse；通过工程建设，Agent 系统可以获得强劲且一般的 ComputerUse 能力。**ComputerUse**: purely engineering. 2.7 million MDLT artifacts and 10k+ real tests per day form a dedicated ComputerUse program for Eureka Agent; engineering can give an agent strong, general ComputerUse capability.
- **Hermes 系记忆系统**：对工作域非常专而窄的实践者极有意义；因底层架构不同且原生存在硬伤，不能直接移植，但它是非常好的专项思路。**Hermes-style memory**: highly meaningful for practitioners in very narrow, specialized domains; not directly portable (different architecture, native flaws), yet a very good specialized idea.
- **移动端**：分步推进，三条路径——直接接 API；移动端经 P2P 联动本地机，在长程实践中解放人类认知带宽；移动端接云端。**Mobile**: developed in stages along three paths — direct API; P2P linkage from phone to a local machine, freeing human cognitive bandwidth for long-horizon work; and cloud.

## 结语：灯一盏 / Closing: One Lamp

整个 2026 年，我很难向身边的朋友说清某些基座的真正能力去到哪、哪些是演出、前沿实验室真实情况如何——世界像一座巨大的舞台，大厂搭起皮影戏台，宣称幕布之后是真神。唯一能做的，是把这出皮影戏重新做出来，然后告诉大家皮影戏应该怎么玩、怎么演。我们距离 Claude Code 和 Codex 仍然有巨大距离，这不可否认；但至少，我们可以一起玩皮影戏，而不是只能跪下来求一张皮影戏入场券。

Through 2026, it has been hard to tell friends how far base model capability truly goes, what is staged, and what frontier labs are actually like — the world looks like a giant stage where big firms build a shadow-play theatre and claim a god behind the screen. The one thing to do is rebuild that shadow play, and show everyone how to play and stage it. We remain far behind Claude Code and Codex — undeniable — but at least we can play the shadow play together, rather than kneeling for a ticket.

**实践，非演出。** **Practice, not performance.**

<style>
.news-figure { margin: 1.6rem auto; text-align: center; }
.news-figure img { display: block; width: 100%; max-width: 100%; height: auto; margin: 0 auto; border-radius: 4px; }
.news-figure figcaption { margin-top: 0.55rem; font-size: 0.85rem; line-height: 1.5; opacity: 0.72; }
.news-figure figcaption .en { display: block; margin-top: 0.15rem; font-size: 0.92em; }
.news-figure-row { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 1.2rem; align-items: center; margin: 1.6rem auto; }
.news-figure-row figure { margin: 0; text-align: center; }
.news-figure-row img { display: block; width: 100%; max-width: 100%; height: auto; margin: 0 auto; border-radius: 4px; }
.news-figure-row figcaption { margin-top: 0.5rem; font-size: 0.82rem; line-height: 1.48; opacity: 0.72; }
.news-figure-row figcaption .en { display: block; margin-top: 0.15rem; font-size: 0.92em; }
@media (max-width: 720px) {
  .news-figure-row { grid-template-columns: 1fr; }
}
</style>
