---
permalink: /blog/
layout: null
title: "Blog — Jie Feng"
author_profile: false
---
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Blog — Jie Feng</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap">
  <link rel="stylesheet" href="/assets/css/home.css">
</head>
<body>
  <div class="content">
    <div class="post-header">
      <a class="post-back" href="/">&larr; Jie Feng</a>
      <h1>Blog</h1>
    </div>
    {% if site.posts and site.posts.size > 0 %}
    <ul class="blog-list">
      {% for post in site.posts %}
      <li class="blog-item">
        <span class="blog-date">{{ post.date | date: "%b %-d, %Y" }}</span>
        <a class="blog-title" href="{{ post.url }}">{{ post.title }}</a>
      </li>
      {% endfor %}
    </ul>
    {% else %}
    <div class="blog-empty">Posts coming soon.</div>
    {% endif %}
    <footer class="footer">
      <span>&copy; 2026 Jie Feng</span>
      <span><a href="/">Home</a></span>
    </footer>
  </div>
</body>
</html>
