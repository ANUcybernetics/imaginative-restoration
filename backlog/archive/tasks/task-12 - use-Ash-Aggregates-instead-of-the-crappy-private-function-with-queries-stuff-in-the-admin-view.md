---
id: task-12
title: >-
  use Ash Aggregates instead of the crappy private-function-with-queries stuff
  in the admin view
status: To Do
assignee: []
created_date: '2025-07-11'
updated_date: '2026-12-05T12:17:34Z'
labels: []
dependencies: []
---

## Description

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Archived by audit 2026-12-05: unstarted since 2025-07-11; AdminLive still counts via get_processed_counts with Ash.Query filters plus Ash.count!, which is Ash-native, and per-window counts over the resource itself are not a relationship aggregate. A cosmetic refactor in a quiet project.
<!-- SECTION:NOTES:END -->
