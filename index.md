---
layout: default
---
欢迎来到我的个人博客。

[✎ 写文章]({{ '/blog-editor.html' | relative_url }})

## 文章

<ul class="article-list">
{% for post in site.posts %}
  <li>
    <a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a>
    <small class="article-dates">
      <span>加入时间 <time datetime="{{ post.date | date: '%Y-%m-%d' }}">{{ post.date | date: '%Y-%m-%d' }}</time></span>
      <span>修改时间 <a data-history-path="{{ post.path | escape }}" href="https://github.com/JianPzF/kirisama.github.io/commits/main/{{ post.path | uri_escape | escape }}">查看提交记录</a></span>
    </small>
  </li>
{% endfor %}
</ul>

<script>
(async () => {
  const formatter = new Intl.DateTimeFormat('zh-CN', {
    timeZone: 'Asia/Shanghai', year: 'numeric', month: '2-digit',
    day: '2-digit', hour: '2-digit', minute: '2-digit', hourCycle: 'h23'
  });
  const endpoint = 'https://api.github.com/repos/JianPzF/kirisama.github.io/commits';
  for (const link of document.querySelectorAll('[data-history-path]')) {
    const query = new URLSearchParams({ sha: 'main', path: link.dataset.historyPath, per_page: '2' });
    try {
      const response = await fetch(endpoint + '?' + query);
      if (response.status === 403 || response.status === 429) break;
      if (!response.ok) continue;
      const commits = await response.json();
      if (commits.length === 1) {
        link.replaceWith('尚未修改');
      } else if (commits.length > 1) {
        const date = new Date(commits[0].commit.committer.date);
        link.textContent = formatter.format(date);
      }
    } catch {
      break;
    }
  }
})();
</script>
