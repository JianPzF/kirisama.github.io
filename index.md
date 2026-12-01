---
layout: home
---
欢迎来到我的个人博客。

[✎ 写文章]({{ '/blog-editor.html' | relative_url }})

## 文章

<ul>
{% for post in site.posts %}
  <li>
    <a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a><br>
    <small>加入时间 {{ post.date | date: "%Y-%m-%d" }} · 修改时间 {% if post.last_modified_at %}{{ post.last_modified_at | date: "%Y-%m-%d %H:%M" }}{% else %}暂无修改记录{% endif %}</small>
  </li>
{% endfor %}
</ul>
