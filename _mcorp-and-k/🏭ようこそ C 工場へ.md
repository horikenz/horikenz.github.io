---
layout: default
title: "🏭ようこそ C 工場へ"
permalink: /mcorp-and-k/1AU18sKt/
author: 堀内 寛己
---

# 🏭ようこそ C 工場へ

東京本社勤務時代、K は郊外にマイホームを構えていた。だが、心のどこかで**現場の匂いが恋しく**なりつつあった。鉄と油の匂い、機械の振動、若い仲間たちの声。それこそが、自らをエンジニアとして育ててくれた原点だった。

そんな折、K に **C 工場転勤の辞令**が下る。まるで彼の胸の奥の思いを知っていたかのように。

---

## 🚆単身赴任の日々

家族はマイホームに残り、K は**単身赴任**を決意する。週末になると、K は **電車で片道二時間半**をかけて家へ戻った。重い鞄を抱え、疲れた身体を揺らしながらも、家族の待つ玄関に足を踏み入れる瞬間が、何よりの支えだった。

---

## 📦製造 4 課と現場の空気

C 工場には、M 社が誇る **ポリプロピレン (PP) のコマーシャルプラント**があった。その運転を担うのが**製造 4 課**であり、K は**課長**としてその指揮を任された。

着任早々、K は現場の高卒オペレーターたちと酒を酌み交わし、時には芸者をあげて大騒ぎし、笑い合った。肩書きや立場を超えて、**同じ現場に立つ仲間**として溶け込んでいったのである。

*K さんは、人心掌握にも長けていた*

M 社内では、そう語られるようになった。K 自身もこう述懐する。

*あの頃、会社は俺を一回り大きく評価してくれたんじゃないかな*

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
