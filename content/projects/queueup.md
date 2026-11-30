---
title: queueup
description: synced youtube playback across shared android listening rooms.
tags:
  - project
  - android
  - kotlin
  - firebase
---
real-time collaborative music app for android that syncs youtube playback across virtual rooms, with live voting, chat, and a dj who can hand off control.

[github](https://github.com/gvuzi/queueup)

built the real-time state layer on firebase realtime database, modeling room membership, dj identity, chat, and a vote-ranked song queue under a unified room tree with persistent snapshot listeners, per-user vote deduplication, and drift-thresholded playback sync across clients.

integrated youtube data api v3 search on background coroutines alongside google sign-in via androidx credential manager. built the room interface to reconfigure controls dynamically as roles change and transfer dj ownership automatically if the host disconnects.
