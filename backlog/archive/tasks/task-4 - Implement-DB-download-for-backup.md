---
id: task-4
title: Implement DB download for backup
status: To Do
assignee: []
created_date: '2025-07-08'
updated_date: '2026-12-05T12:17:34Z'
labels: []
dependencies: []
priority: medium
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
For backup purposes I'd like to be able to download the full sqlite db file
(while the app is running). I'm not sure how best to do this:

- somehow through the web app
- via a script (through a `fly console ssh` or something similar) that shells
  into the fly vm directly
<!-- SECTION:DESCRIPTION:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Archived by audit 2026-12-05: unstarted since 2025-07-08 with no download route or backup script in the code; Fly volume snapshots (used in TASK-16's runbook) cover backup, and the project has gone quiet (Fly Deploy workflow disabled).
<!-- SECTION:NOTES:END -->
