---
title: "Raw Asset Index"
full_name: "原始資料索引"
type: overview
tags: [index, raw]
created: "2026-04-07"
updated: "2026-04-14"
source: ""
confidence: high
---

## 概述

此索引追蹤 raw/ 目錄中所有原始資料檔案，並映射到對應的 wiki 來源頁面。每次消化完畢後，原始檔案從子目錄移除，但目錄結構保留供下次使用。

## Inbox Folders

| Folder | Drop files here when… |
|---|---|
| `raw/docs/` | Official documentation, guides, READMEs |
| `raw/articles/` | Web-clipped articles, blog posts |
| `raw/courses/` | University course materials (lectures, slides, readings, HW) |
| `raw/papers/` | Academic papers (PDFs): journal articles, conference papers, preprints |
| `raw/assets/` | Images referenced by source pages |

## Workflow

1. Drop new files into the appropriate subfolder above.
2. Run `/ingest` (single source) or `/batch-ingest` (3+ sources) to digest into `wiki/`.
3. After digestion is confirmed, delete the source files — the folder structure stays.
