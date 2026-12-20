---
layout: post
title: 如何使用 EurekaAgent：九个动作，立刻上手 / How to Use EurekaAgent — Nine Actions to Get Started
date: 2026-12-19
news: true
related_posts: false
---

88 秒上手指南：跟着光标点一遍，就知道先点哪、再点哪。

An 88-second onboarding film: follow the cursor once and know what to click first and next.

{% if site.baseurl == '/eukaryon_project' %}

<figure class="news-video">
  <video controls preload="metadata" playsinline poster="{{ '/assets/img/news/eureka_quickstart_en_poster.jpg' | relative_url }}">
    <source src="{{ '/assets/video/eureka-quickstart-en.mp4' | relative_url }}" type="video/mp4">
    Your browser does not support video playback. <a href="{{ '/assets/video/eureka-quickstart-en.mp4' | relative_url }}">Download the film</a>.
  </video>
  <figcaption>Eureka Quick Start · 88 s · 1920×1080 · 30 fps</figcaption>
</figure>
{% else %}
<figure class="news-video">
  <video controls preload="metadata" playsinline poster="{{ '/assets/img/news/eureka_quickstart_zh_poster.jpg' | relative_url }}">
    <source src="{{ '/assets/video/eureka-quickstart-zh.mp4' | relative_url }}" type="video/mp4">
    你的浏览器不支持视频播放，<a href="{{ '/assets/video/eureka-quickstart-zh.mp4' | relative_url }}">点此下载观看</a>。
  </video>
  <figcaption>Eureka 上手指南 · 88 秒 · 1920×1080 · 30 fps</figcaption>
</figure>
{% endif %}

<p class="news-credit">本简介短片由 Eureka Agent 完整完成，由 Deepseek-v4.1-flash 总策划、Deepseek-v4.1-flash 主制作、多模型混合执行 · BGM《AC小曲四》由 Sammy Zeng 设计，Deepseek-v4.1-flash 制作<br>Completed end-to-end by Eureka Agent: planned by Deepseek-v4.1-flash, produced by Deepseek-v4.1-flash · Executed by mixed models · BGM "AC Tune No. 4" designed by Sammy Zeng, produced by Deepseek-v4.1-flash</p>

## 九个动作 / Nine actions

1. **启动 / Start** —— 点击左上角，完整启动 Eureka。Click top-left to launch full Eureka.
2. **规划模式 / Plan Mode** —— 左上角「规划模式」输入原始要求与参考；主动规划、持续请示对齐意图，批准后才执行。Top-left "Plan Mode": give your raw request and refs; it plans, asks to align intent, and acts only after approval.
3. **推进模式 / Advance Modes** —— 左下角切换：贤者＝原生能力；指挥＝追加子 Agent 集群式委派，仅关键点请示；疯狂＝关闭请示，直到目标彻底完成。Bottom-left: Sage (native), Command (sub-agent clusters; asks only at key checkpoints), Madness (no approval prompts until the goal is fully done).
4. **指挥·议会 / Commander·Council** —— 特殊指挥模式：按纪律调度多个子 Agent 讨论并得出结论。A special Command mode: multiple sub-agents debate under discipline to a conclusion.
5. **集群树 / Cluster Tree** —— 右上角：委派状态一目了然，任意节点可看、可管、可终止。Top-right: delegation status at a glance; open any node to watch, manage, or stop it anytime.
6. **锚点星轨 / Anchor Orbit** —— 右上角：看全局进程，点星座看支线，展开全局状态锚点。Top-right: global progress; click a constellation for a branch, unfold global state anchors.
7. **整理进展 / Tidy Progress** —— 左上角：随时保存进度、保持笔记干净，任务更顺。Top-left: save progress and keep notes clean; smoother tasks.
8. **多开 / Multi-window** —— 右上角：多开 GUI / TUI，多项目多任务并行。Top-right: extra GUI / TUI windows for multiple projects and tasks in parallel.
9. **blackbox** —— 右上角：运行完全透明，分辨卡死 / 任务不良 / 上游 API 不稳定。Top-right: transparent runtime — tell a frozen system, an unhealthy task, and an unstable upstream API apart.

<style>
.news-video { margin: 1.8rem auto; text-align: center; }
.news-video video { display: block; width: 100%; max-width: 100%; height: auto; margin: 0 auto; border-radius: 6px; background: #000; }
.news-video figcaption { margin-top: 0.6rem; font-size: 0.85rem; line-height: 1.5; opacity: 0.72; }
.news-credit { margin: -1.2rem auto 1.6rem; max-width: 46rem; text-align: center; font-size: 0.78rem; line-height: 1.55; opacity: 0.62; }
</style>
