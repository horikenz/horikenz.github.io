---
layout: default
title: "🚗さらば I 工場"
permalink: /mcorp-and-k/1CWNWUr0/
author: 堀内 寛己
---

# 🚗さらば I 工場

## My way, with a Prince.

M 社 I 工場では、多くの社員が**バス通勤**をしていた。その中で K は、当時としてはまだ珍しかった**マイカー通勤**を貫いていた。愛車は――

***プリンス***。のちに日産に吸収された、知る人ぞ知る高性能車メーカーである。

---

*K は変わり者だ*

そんな声もあった。

だが K は、**結果を出し続けていた**。誰も、文句を言える隙はなかった。

背筋を伸ばして歩くその姿、プリンスを駆って出勤するその姿は、まさに――

***「肩で風を切る」エンジニアの生き様そのものだった。***

---

やがて K に**本社への異動辞令**が下る。I 工場を離れると知ったとき、**工場の誰もが別れを惜しんだ。**

ある部下がこう言った。

*プリンス、売っていただけませんか*

それに対して K は、こう応じた。

*廃車にするつもりだったから、タダで持っていけ*

一切の気負いもなく、手柄話にもせず――K は、そうして静かに、**I 工場を後にした。**

{% assign toc_page = site.pages | where: "url", "/mcorp-and-k/" | first %}
{% assign prev_ch = nil %}
{% assign next_ch = nil %}
{% for fname in toc_page.chapters %}
  {% assign ch_path = "_mcorp-and-k/" | append: fname %}
  {% assign ch = site.mcorp-and-k | where: "path", ch_path | first %}
  {% if ch and ch.url == page.url %}
    {% assign prev_index = forloop.index0 | minus: 1 %}
    {% assign next_index = forloop.index0 | plus: 1 %}
    {% if prev_index >= 0 %}
      {% assign prev_fname = toc_page.chapters[prev_index] %}
      {% assign prev_path = "_mcorp-and-k/" | append: prev_fname %}
      {% assign prev_ch = site.mcorp-and-k | where: "path", prev_path | first %}
    {% endif %}
    {% if next_index < toc_page.chapters.size %}
      {% assign next_fname = toc_page.chapters[next_index] %}
      {% assign next_path = "_mcorp-and-k/" | append: next_fname %}
      {% assign next_ch = site.mcorp-and-k | where: "path", next_path | first %}
    {% endif %}
  {% endif %}
{% endfor %}
<nav class="chapter-nav">
  <span>{% if prev_ch %}<a href="{{ prev_ch.url | relative_url }}">← {{ prev_ch.title }}</a>{% endif %}</span>
  <a href="{{ '/mcorp-and-k/' | relative_url }}">目次へ戻る</a>
  <span>{% if next_ch %}<a href="{{ next_ch.url | relative_url }}">{{ next_ch.title }} →</a>{% endif %}</span>
</nav>
