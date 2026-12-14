---
permalink: /
title: "About Me"
author_profile: true
redirect_from:
  - /about/
  - /about.html
stylesheets:
  - /assets/css/pages/about.css
---

<div class="intro-container" markdown="1">
Hi! My name is **Hui Li (李珲)**. I am a Ph.D. student in the [Department of Computer Science and Engineering](https://www.cse.cuhk.edu.hk/) at [The Chinese University of Hong Kong (CUHK)](https://www.cuhk.edu.hk/), supervised by [Prof. James Cheng](https://www.cse.cuhk.edu.hk/~jcheng).

My research interests include **vector databases** and **LLM infrastructure**.

I welcome collaborations on vector quantization, KV cache systems, and related topics. Feel free to [contact me](mailto:{{ site.author.email }}).
</div>

{% comment %}
## 🔥 News
{: #news }
{% endcomment %}

{% include_relative home/education.html %}

{% include_relative home/work.html %}

{% comment %}
## 🚀 Projects
{: #projects }
{% endcomment %}

{% include_relative home/research.html %}

{% include_relative home/competitions.html %}

{% include_relative home/honors.html %}
