---
layout: default
title: "💥忘れられないトラブル: C 工場 PP プラントの爆発"
permalink: /mcorp-and-k/1qtEfrRu/
author: 堀内 寛己
---

# 💥忘れられないトラブル -- C 工場 PP プラントの爆発事故

K が技術輸出でポーランドに出張していたある日、M 社の C 工場で**ヘキサンタンクが爆発**する事故が起きた。**1 名が命を落とす**という痛ましい事態となった。

事故があったのは、エース級のエンジニアが揃う部署だった。それだけに、M 社の信頼は**国際的に揺らぎかねない深刻な局面**に陥った。

だが、ここで動いたのが I 工場の研究所だった。彼らはすぐに現地入りし、**迅速かつ緻密な原因調査**を開始。原因を特定し、**再発防止策を早急に講じた**。

その結果、ライセンス先の各国には、

*「深刻な事故ではなかった」と**事実に基づいた冷静な報告**を行うことができた。*

この事故から約 2 年後、K は C 工場に異動となる。まるで、あの爆発の傷痕と正面から向き合うようなタイミングだった。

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
