---
layout: post
title: "Windows 11 classic context menu"
author: 'Rémi Debord'
comments: true
tipue_search_active: true
---

Sometimes there are weird decisions, like the UI rework on Windows 11, where the context menu was `reworked`.
A sane mind would easily understand that things existing since decades should not change, expecially when you have billions of users with the same habits.
So lets replace this insane context menu by the classic one.

Open the command prompt and execute the following command.
```sh
reg add "HKCU\Software\Classes\CLSID\{86ca1aa0-34aa-4e8b-a509-50c905bae2a2}\InprocServer32" /ve /f & reg add "HKCU\Software\Classes\CLSID\{51668040-5e31-4023-bbe3-149163bd80f1}\InprocServer32" /ve /f
```

Restart Windows explorer.
```sh
taskkill /f /im explorer.exe & start explorer
```