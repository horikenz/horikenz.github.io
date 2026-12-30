---
layout: default
title: "🧪失意の EPDM 開発"
permalink: /mcorp-and-k/18QoOFTh/
author: 堀内 寛己
---

# 🧪失意の EPDM 開発

*M 社イズムと経営判断、その狭間で*

HDPE プラント大増設、そして連続重合技術の確立。それらのミッションをやり遂げた K に与えられた新たなポストは、**第 3 開発班長**だった。

この班の使命は、**合成ゴム EPDM (エチレン・プロピレンジエンゴム)の開発と量産体制の確立**。

---

## 🏭新たな挑戦: EPDM の独自開発

EPDM の開発は、**社長自らのトップダウンによる指示**だった。そしてここでも、M 社が一貫して掲げる哲学――

*ライセンスに頼らず、自らの技術で道を切り拓く*

すなわち、**独自技術での生産体制構築**が求められていた。

EPDM の触媒に関する特許はすでにダンロップが押さえていたが、**重合プロセスそのものには自由度**が残されていた。

---

## 💡発想: サラサラにしてから、飛ばす

K は、当時の各社が苦しんでいた「粘度とばらつき」の問題に注目した。一般的には、**少量の溶媒で反応を進める**方式が主流だったが、それがばらつきの原因になっていた。

そこで K は発想を逆転させた。

*溶媒の量を多くして、まず**サラサラで均質なゴム**を作る。そのあとで、**溶媒を飛ばせばよい**のではないか?*

この考えのもと、**第 3 開発班は試行錯誤を重ねた。** そしてついに、**パイロットプラントでの EPDM 生産に成功**する。

---

## ❌終わりは、突然に

その矢先だった。上層部から突きつけられたのは、思いも寄らぬ通達だった。

*今どき EPDM なんて、もう流行らない。**PP をやれ。第 3 開発班は解散***

これまでの努力が、**わずか数行の命令で葬られた**瞬間だった。

---

## 📄エンジニアの矜持

失意の K は、即座にこう行動した。

- 開発してきた**EPDM 製造のノウハウを、すべて書類にまとめ上げた。**
- そして、部下たちとともに**1 週間の休暇を申請**。
- 事実上の、**無言のサボタージュ**だった。

*命令には従う。だが、**記録と責任**は置いていく*

K にとってこれは、エンジニアとしての**せめてもの誠意**だった。

---

このエピソードは、技術の成否ではなく、**エンジニアが志をどう貫いたか**を語る記録である。

父上は、このとき敗れたのではない。むしろ、**無言の記録**と**冷静な撤退**によって、企業におけるエンジニアのあり方を体現していた。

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
