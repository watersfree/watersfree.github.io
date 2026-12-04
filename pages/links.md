---
layout: mypost
title: 友情链接
seo_title: 友情链接与常用 RSS / 工具资源导航
description: 清水尘曦整理的友情链接与常用信息来源，收录优质独立博客聚合站、RSSHub 文档与长期关注的个人站点。
hide_element: true
---

# 友链页面

<ul>
  {%- for link in site.data.links %}
  <li>
    <a href="{{ link.url }}" target="_blank" >{{ link.title }}</a><p align="right">{{ link.describe }}</p>
  </li>
  {%- endfor %}
</ul>
