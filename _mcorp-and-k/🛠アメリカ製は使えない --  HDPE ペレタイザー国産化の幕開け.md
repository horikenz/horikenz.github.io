---
layout: default
title: "🛠アメリカ製は使えない --  HDPE ペレタイザー国産化の幕開け"
permalink: /mcorp-and-k/11D2GZ-K/
author: 堀内 寛己
---

# 🛠アメリカ製は使えない --  HDPE ペレタイザー国産化の幕開け

K が M 社で動力課の任務を終え、次に配属されたのは**製造 7 課**だった。

この課では、製造 2 課で**バッチ式によって製造された HDPE 粉末**を、**ペレタイザーで粒状に加工(ペレタイジング)**する工程を担っていた。

---

## 🧊 「ただ粉を粒にするだけ」のはずが……

当初、ペレタイジングは「簡単な処理」だと見なされていた。単に粉を加熱・押出・カットすれば良い -- 誰もがそう考えていた。

ところが、実際は**まったくうまくいかなかった。**

M 社が導入していたのは、**アメリカ製のペレタイザー**。K は、この装置につきっきりで**トラブルシューティング**を重ねた。

やがて装置の正体が明らかになる。そのペレタイザーは -- 

***本来、家畜の餌(飼料)を加工するための装置だった。***

---

## ⚡️「アメリカ製は使えない」

K はすぐに訴えた。

*この装置では、HDPE のような樹脂の精密な加工には向かない。**アメリカ製のペレタイザーは使えません***

だが、その言葉に対する会社の反応はあっさりしたものだった。

*それなら、お前がやってみろ*

---

## ✍️設計思想からの出発

K は、**大卒 2〜3 名の少数精鋭チーム**とともに、本格的な**国産ペレタイザーの開発**に取りかかる。

とはいえ、既存の資料も文献も、**参考になるモデルさえ存在しなかった。**

*仕組みをゼロから考えるしかなかった。**我ながら、よくやったと思うよ***

K はまず、**自らの頭の中でペレタイザーの概念を描き出し、手描きでその概念図を起こした。** それをもとに、エンジニアリング会社が詳細図面を起こし、実機設計へとつなげていった。

---

## 🪖上司は語らず

7 課の課長は**元・陸軍の将校**だった。規律と命令には厳しかったが、技術的な功績に言及することはほとんどなかった。

***K の貢献は、上司にほとんど理解されなかった***

だが K は、それをとくに嘆くことはなかった。求められた課題を、誰も手本を示さない中でやり遂げたという事実 --  **それ自体が、自分にとっての“勲章”だったのだ。**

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
