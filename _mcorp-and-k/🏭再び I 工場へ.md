---
layout: default
title: "🏭再び I 工場へ"
permalink: /mcorp-and-k/1hnIdGMA/
author: 堀内 寛己
---

# 🏭再び I 工場へ

マイホームを建ててから、すでに六年。C 工場での実績を経て、「現場の男」としての地位を確かなものにした K を待っていたのは――**I 工場への転勤**だった。

---

## 🚆遠い現場と家族の距離

新たな赴任期間はおそらく 4 年ほど。C 工場時代と合わせると、**10 年にわたり家庭を留守にする**ことになる。

しかも I 工場は遠方にあり、今度は**月に一度しか家に帰れない生活**が始まった。

家族にとっては寂しさもあっただろう。だが K は迷わなかった。

*現場で働く。それが俺の道だ*

そう心に刻み、**覚悟**をもって再び現場に立った。

---

## 🏢技術部長という重責

今度の役職は、**I 工場の技術部長**。M 社では、工場ごとに独自の技術部長が置かれており、各工場の要として重要な責任を担っていた。

K はその職に就き、再び**現場の最前線**に立つことになった。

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
