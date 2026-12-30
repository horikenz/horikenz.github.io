---
layout: default
title: "🧱 M 社を救った越権行為 -- 中国との交渉"
permalink: /mcorp-and-k/17AxRLDp/
author: 堀内 寛己
---

# 🧱 M 社を救った越権行為 -- 中国との交渉

中国とのライセンス交渉の際、先発隊として現地入りしていたのは社員の U だった。U は技術に疎い政治屋だった。

相手は、さすが交渉の老獪な中国。**値切りに値切って**きた。

U は早計に、**安価ではあるが実績のない技術**で契約をまとめようとした。

それを知った K は、**即座に危機を察知**する。そして、**設計会議の場で異議を唱えた。**

*差額は M 社が負担してもいい。だが、使うのは**実績ある技術**でなければならない*

この一言で、流れが変わった。K は、**エンジニアとしての責任と確信だけを頼りに、契約の方向を強引に修正**したのだ。

K 自身、こう振り返っている:

*あの時は、**死ぬ思いで食い止めた。** 上層部? 全く頼りにならなかったよ。俺は経理も人事も知らない。**エンジニアの血だけで動いた。** 完全な越権行為だった*

現場にいたある社員も、後にこう語っている:

***あの時は、K さんが全社を仕切っていた***。あれは忘れられない光景だった

K の一手は、M 社を国際的な失策から救った。**現場を知り、未来を見たエンジニアの覚悟が、組織を越えて歴史を動かした**瞬間だった。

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
