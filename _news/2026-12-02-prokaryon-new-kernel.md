---
layout: post
title: Eureka Prokaryon 完成定形：性能约为传统内核的 10 倍 / Eureka Prokaryon Takes Shape — About 10× the Performance
date: 2026-12-02
news: true
related_posts: false
---

EurekaAgent 的执行内核 Eureka Prokaryon 完成建设与测量，整体性能约为传统内核的 10 倍。

The execution kernel of EurekaAgent, Eureka Prokaryon, has completed construction and measurement; its overall performance is about 10× that of the traditional kernel.

在深度调研与实践中，我们逐渐看清一件事：agent 层的原核循环，直接决定上层能力能长到什么程度。它影响真核层的能力构建，影响皮层能力——也就是 LLM 智能潜力的激发，也影响整个 agent 系统工程的推进性能。原核循环的效率，是后面所有能力的地基。

In deep research and practice, we came to see one thing clearly: the prokaryon loop at the agent layer directly determines how far the layers above it can grow. It shapes capability construction at the eukaryotic layer, shapes cortex capability — the activation of an LLM's intelligence potential — and shapes how fast the entire agent system engineering can advance. The efficiency of the prokaryon loop is the foundation for everything built on top of it.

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
