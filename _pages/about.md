---
layout: about
title: about
permalink: /

profile:
  enabled: false

selected_papers: false
social: false

announcements:
  enabled: false

latest_posts:
  enabled: false
---

<style>
/* ===== Eukaryon 首屏 hero（作用域样式，仅本页生效）===== */
.eu-hero {
  /* 突破 al-folio .container 宽度限制，铺满视口 */
  position: relative;
  left: 50%;
  right: 50%;
  margin-left: -50vw;
  margin-right: -50vw;
  width: 100vw;
  box-sizing: border-box;
  padding: 4.5rem 1.5rem 3.5rem;
  text-align: center;
}
.eu-hero__kicker {
  font-size: 0.95rem;
  letter-spacing: 0.28em;
  text-transform: uppercase;
  opacity: 0.55;
  margin-bottom: 1.1rem;
}
.eu-hero__title {
  font-size: clamp(2.1rem, 5.2vw, 3.6rem);
  line-height: 1.18;
  font-weight: 800;
  margin: 0 auto 1.4rem;
  max-width: 20em;
}
.eu-hero__lead {
  font-size: clamp(1.05rem, 2vw, 1.35rem);
  line-height: 1.7;
  opacity: 0.82;
  max-width: 30em;
  margin: 0 auto 2.6rem;
}
.eu-hero__lead b { font-weight: 700; opacity: 1; }
.eu-hero__fig {
  max-width: 760px;
  margin: 0 auto;
}
.eu-hero__fig img {
  width: 100%;
  height: auto;
  border-radius: 8px;
}
.eu-hero__cap {
  font-size: 0.9rem;
  opacity: 0.6;
  margin-top: 0.9rem;
  line-height: 1.6;
}
/* ===== 三入口 ===== */
.eu-paths {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 1rem;
  margin: 3rem 0 1rem;
}
.eu-path {
  display: block;
  padding: 1.4rem 1.5rem;
  border: 1px solid rgba(128,128,128,0.25);
  border-radius: 10px;
  text-decoration: none !important;
  transition: border-color 0.18s ease, transform 0.18s ease;
}
.eu-path:hover { border-color: var(--global-theme-color, #b509ac); transform: translateY(-2px); }
.eu-path__h { font-size: 1.15rem; font-weight: 700; margin-bottom: 0.35rem; }
.eu-path__d { font-size: 0.92rem; opacity: 0.7; line-height: 1.55; }
.eu-join { text-align: center; margin: 2.5rem 0 1rem; font-size: 1.05rem; }
/* ===== 内测版下载 ===== */
.eu-dl {
  margin: 0 auto 2.4rem;
  max-width: 36em;
}
.eu-dl__btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.7rem 2.1rem;
  border-radius: 999px;
  background: var(--global-theme-color, #b509ac);
  color: #fff !important;
  font-size: 1.05rem;
  font-weight: 700;
  letter-spacing: 0.04em;
  text-decoration: none !important;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.12);
  transition: transform 0.18s ease, box-shadow 0.18s ease;
}
.eu-dl__btn:hover {
  transform: translateY(-1px);
  box-shadow: 0 4px 14px rgba(0, 0, 0, 0.18);
}
.eu-dl__ver {
  font-size: 0.82rem;
  opacity: 0.62;
  margin-top: 0.55rem;
}
.eu-dl__note {
  font-size: 0.74rem;
  opacity: 0.5;
  margin-top: 0.2rem;
}
.eu-dl__repo {
  font-size: 0.82rem;
  opacity: 0.7;
  margin-top: 0.75rem;
}
.eu-dl__repo a { color: inherit; }
</style>

<div class="eu-hero">
  <div class="eu-hero__kicker">Eukaryon Project</div>
  <h1 class="eu-hero__title">我们想做世界上<br>最好用的 Agent</h1>
  <p class="eu-hero__lead">
    不是陪聊机器人，要的是<b>生产力</b>，是<b>同行者</b>
    <br>
    让智能真正干预现实、真正把事做成<br>
    我们相信 LLM 的潜力远未释放 —— <b>问题不在基座，在工程</b><br>
    为此，我们在做 <b>Eureka Agent</b><br>一个为真实长程实践而生的 agent 核
  </p>
  <div class="eu-dl">
    <a class="eu-dl__btn" href="https://home.eukaryonproject.space/downloads/Eureka-Agent-1.0.0-o-x64-setup.exe" download>点此下载</a>
    <div class="eu-dl__ver">Eureka Agent 1.0.0-o · 内测版 · Windows x64</div>
    <div class="eu-dl__note" data-eu-dl-stats data-src="https://home.eukaryonproject.space/download-stats.json">下载统计每日更新 · 非实时</div>
    <div class="eu-dl__repo">开源工程研究仓 · <a href="https://github.com/jopsammy/eureka_agent" target="_blank" rel="noopener">github.com/jopsammy/eureka_agent</a></div>
  </div>
  <div class="eu-hero__fig">
    <img src="{{ '/assets/img/figures/fig01-expect-vs-reality-zh.png' | relative_url }}" alt="预期路径 vs 真实长程执行路径" />
    <div class="eu-hero__cap">
      现实是：再强的基座，在真实长程任务里也会悄悄漂移到「假闭合」<br>
      我们要做的，就是补上那道缺口
    </div>
  </div>
</div>

<div class="eu-paths">
  <a class="eu-path" href="{{ '/research/' | relative_url }}">
    <div class="eu-path__h">research / 研究</div>
    <div class="eu-path__d">长程实践理论 · 本质</div>
  </a>
  <a class="eu-path" href="{{ '/projects/' | relative_url }}">
    <div class="eu-path__h">projects / 项目</div>
    <div class="eu-path__d">Eureka Agent · AC 范式 V6 （TRAE特调） · 从黑圣杯到令咒系统</div>
  </a>
  <a class="eu-path" href="{{ '/roadmap/' | relative_url }}">
    <div class="eu-path__h">roadmap / 路线</div>
    <div class="eu-path__d">核移植 → 解除封印 → 增强</div>
  </a>
</div>

<div class="eu-join">
  你也认同？欢迎联系 —— <a href="mailto:jop.sammy@163.com">jop.sammy@163.com</a>
</div>

<script>
  (function () {
    var nodes = document.querySelectorAll("[data-eu-dl-stats]");
    if (!nodes.length || typeof fetch !== "function") return;
    var url = nodes[0].getAttribute("data-src");
    fetch(url, { cache: "no-store" })
      .then(function (r) {
        return r.ok ? r.json() : null;
      })
      .then(function (d) {
        if (!d || typeof d.total !== "number") return;
        var txt =
          "累计下载 " +
          d.total +
          " 次（GitHub Releases + 双站）· 每日更新 · 非实时" +
          (d.updated_date ? " · 截至 " + d.updated_date : "");
        for (var i = 0; i < nodes.length; i++) nodes[i].textContent = txt;
      })
      .catch(function () {});
  })();
</script>
