---
layout: page
title: 友链
permalink: /friends/
---

<style>
.friend-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(230px, 1fr)); gap: 14px; margin: 2em 0; }
.friend-card { display: flex; gap: 12px; align-items: center; padding: 14px 16px; border: 1px solid #e8e8e8; border-radius: 10px; text-decoration: none; color: inherit; }
.friend-card:hover { border-color: #ccc; background: #fafaf8; }
.friend-avatar { width: 44px; height: 44px; flex: 0 0 44px; border-radius: 50%; overflow: hidden; background: #f2f2f0; display: flex; align-items: center; justify-content: center; font-size: 1.1em; color: #999; }
.friend-avatar img { width: 100%; height: 100%; object-fit: cover; display: block; }
.friend-info { min-width: 0; }
.friend-name { font-weight: 600; font-size: .95em; margin-bottom: 2px; }
.friend-desc { font-size: .82em; color: #999; line-height: 1.4; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
</style>

{% if site.data.friends %}
<div class="friend-grid">
{% for friend in site.data.friends %}
  <a class="friend-card" href="{{ friend.url }}" target="_blank" rel="noopener">
    <div class="friend-avatar">
      {% if friend.avatar %}<img src="{{ friend.avatar }}" alt="{{ friend.name }}" loading="lazy">{% else %}{{ friend.name | slice: 0 }}{% endif %}
    </div>
    <div class="friend-info">
      <div class="friend-name">{{ friend.name }}</div>
      <div class="friend-desc">{{ friend.desc }}</div>
    </div>
  </a>
{% endfor %}
</div>
{% else %}
<p>还没有友链，欢迎来交换。</p>
{% endif %}

## 交换友链

欢迎交换友链！

我的信息：

- 名称：凉的博客
- 网址：https://486487.xyz
- 邮箱：2330963270@qq.com
