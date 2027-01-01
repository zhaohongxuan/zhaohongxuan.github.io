---
active_menu: workouts
title: ''
date: 2026-08-23 12:00:00
breadcrumb: false
rightbar:
  enabled: false
inject:
  head_end: |
    <style>
    /* 全屏嵌入页：回收右侧栏空间，主内容铺满可用宽度 */
    body:has(#workout-dashboard) .site-workspace {
      grid-template-columns: var(--leftbar-width) minmax(0, 1fr);
    }
    body:has(#workout-dashboard) .site-main {
      width: 100%;
      max-width: none;
      margin-inline: 0;
    }
    body:has(#workout-dashboard) .md-text.content {
      padding: 0;
    }
    body:has(#workout-dashboard) .page-footer {
      display: none;
    }
    </style>
---

<iframe
  id="workout-dashboard"
  title="Workout Dashboard"
  src="https://zhaohongxuan.github.io/workouts"
  style="width:100%;height:calc(100vh - var(--gap-page) * 2);border:0;border-radius:8px;background:#fff;display:block"
  loading="lazy"
></iframe>
