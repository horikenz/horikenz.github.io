---
layout: default
title: M 社と K
permalink: /mcorp-and-k/
chapters:
  - "📘時代の最先端.md"
  - "🔧最初の配属先 -- 動力課.md"
  - "🛠アメリカ製は使えない --  HDPE ペレタイザー国産化の幕開け.md"
  - "🔧素晴らしきエンジニアたち.md"
  - "💍結婚.md"
  - "🚀農業じゃない、工業だ.md"
  - "🧪失意の EPDM 開発.md"
  - "🎯快哉 -- ゲル化現象を制す.md"
  - "🥢ピンチ -- 「研究所行きなら辞めます」.md"
  - "🚗さらば I 工場.md"
  - "🌍世界へ.md"
  - "🧱 M 社を救った越権行為 -- 中国との交渉.md"
  - "💥忘れられないトラブル --  C 工場 PP プラントの爆発.md"
  - "🏭ようこそ C 工場へ.md"
  - "📊加工研との一騎打ち.md"
  - "✈️世界へ飛び立つ 4 課員たち.md"
  - "🧹技術部長代理.md"
  - "🏭再び I 工場へ.md"
  - "🏛堂々たる人生.md"
---

# **M 社と K**

---

<https://x.gd/1d1fw>

<div class="qr-block">
  <img src="{{ '/assets/qr.mcorp-and-k.png' | relative_url }}" alt="M 社と K 目次の QR コード">
</div>

---

{% for fname in page.chapters %}
  {% assign ch_path = "_mcorp-and-k/" | append: fname %}
  {% assign ch = site.mcorp-and-k | where: "path", ch_path | first %}
  {% if ch %}
- [{{ ch.title }}]({{ ch.url | relative_url }})
  {% endif %}
{% endfor %}
