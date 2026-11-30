---
title: rateutsa
description: course and professor discovery platform used by 2,700+ utsa students.
date: 2026-11-03
updated: 2026-11-26
cssclasses:
  - updated
tags:
  - project
  - react
  - typescript
  - postgresql
  - python
  - scrapy
  - pandas
---
course and professor discovery platform used by 3,000+ utsa students.

[rateutsa.com](https://rateutsa.com) 

[[ut san antonio|utsa]] course registration used to mean juggling three disjoint tabs: the class schedule, official [[bluebook]] survey evaluations, and [[ratemyprofessors]]. i built rateutsa to unify these data sources into a single discovery engine. 

---
## data ingestion

aggregating the data required reverse engineering two fundamentally different web architectures without official apis.

see [[bluebook scraper]] and [[ratemyprofessors scraper]] for how i did this.

## data pipeline

an automated pipeline merges bluebook evaluations with ratemyprofessors metrics and stages everything into supabase.

*full breakdown coming soon.*