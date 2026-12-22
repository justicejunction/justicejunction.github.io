---
layout: default
title: "Justice Junction — True Crime Blog"
---
{% assign latest = site.posts.first %}{% include post-article.html post=latest %}{% if site.posts.size > 1 %}<section style="background:#ffffff;color:#1a1a1a;padding:22px;border-radius:14px;margin:26px 0"><h2 style="margin-top:0;color:#7a0c1d">Previous posts</h2><ul>{% for post in site.posts offset:1 %}<li><a href="{{ post.url | relative_url }}">{{ post.title }}</a> · {{ post.date | date: "%B %-d, %Y" }}</li>{% endfor %}</ul></section>{% endif %}
