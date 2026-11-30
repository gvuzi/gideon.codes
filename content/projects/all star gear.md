---
title: all-star-gear
date: 2026-11-04
tags:
  - project
  - python
  - flask
  - sqlite
---
team project built with three classmates for [[ut san antonio|ut san antonio]] cs 3773 (software engineering)

[github](https://github.com/gvuzi/all-star-gear)

a complete mock ecommerce store for athletic gear and apparel built entirely from scratch without using shopify, stripe, or pre-built storefront frameworks.

a user can browse items categorized by sport or brand, filter by size and stock, add items to an isolated session-based cart, apply checkout coupon codes (`SAVE10`, `SAVE20`), and complete an order. when an order clears, live sqlite inventory counts decrement atomically to prevent overselling, and the user's active cart flushes clean.
