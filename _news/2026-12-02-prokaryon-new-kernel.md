---
layout: post
title: Eureka Prokaryon 完成定形：性能约为传统内核的 10 倍 / Eureka Prokaryon Takes Shape — About 10× the Performance
date: 2026-12-02
news: true
related_posts: false
---

EurekaAgent 的执行内核 Eureka Prokaryon 完成建设与测量，整体性能约为传统内核的 10 倍。

The execution kernel of EurekaAgent, Eureka Prokaryon, has completed construction and measurement; its overall performance is about 10× that of the traditional kernel.

在深度调研与实践中，我们发现执行内核有五类问题会直接影响模型能力的兑现：停止要等同步任务回收，端到端时延被拉长；会话在重启后丢失，多会话之间互相污染；规则与技能没有真正进入模型请求，多轮历史也无法回放；工具面缺少搜索、文件与联网能力，工具参数在界面上不可见；工程仓与核没有打通，切换项目后规则和技能不跟随。这些问题不解决，模型再强，最终表现也会被链路吃掉。

In deep research and practice, we identified five classes of execution-kernel problems that directly limit how much model capability can be realized: stop waits for synchronous task reclamation, stretching end-to-end latency; sessions are lost after restart and contaminate one another; rules and skills never truly enter the model request, and multi-turn history cannot be replayed; the tool surface lacks search, file, and web capabilities, while tool inputs are invisible in the UI; and the project workspace is not connected to the kernel, so rules and skills do not follow when the project changes. Without fixing these, even a strong model has its final performance consumed by the pipeline.

我们因此自建了执行内核。它的性能远胜于传统内核。

We therefore built our own execution kernel. Its performance is far ahead of the traditional kernel.

<figure class="news-figure">
  <img src="{{ '/assets/img/news/r18_childstop_r1_r18.png' | relative_url }}" alt="端到端终止性能的 R1–R18 迭代全过程">
  <figcaption>以端到端终止性能为例的迭代全过程：R1–R18 每一轮一个测量点，性能持续优化并最终稳定。</figcaption>
</figure>

<style>
.news-figure { margin: 1.8rem auto; text-align: center; }
.news-figure img { display: block; width: 100%; max-width: 100%; height: auto; margin: 0 auto; }
.news-figure figcaption { margin-top: 0.6rem; font-size: 0.85rem; line-height: 1.5; opacity: 0.72; }
</style>
