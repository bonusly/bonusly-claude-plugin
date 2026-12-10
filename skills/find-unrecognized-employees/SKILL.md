---
name: find-unrecognized-employees
description: Use when a manager or admin wants to find employees who haven't received recognition recently, identify participation gaps, or see who's been left out across a team, department, or the whole company.
---
This skill helps surface recognition blind spots — the people who keep doing good work but aren't hearing about it.

Start by asking what scope the user wants:
* **My direct reports** — just the people they manage
* **A specific department** — everyone in one org unit
* **A manager's team** — the people under one manager, when the user is that manager or an admin asking about that team
* **Company-wide** — a high-level participation view

**For direct reports:** call `me` then `getDirectReports` to get the team's IDs. Then call `adminUsersLastRecognized` with those IDs to get the last recognition date for each person.

**For a department:** call `listUsersInDepartment` to get all user IDs in that department. Then call `adminUsersLastRecognized` — if the department is large, paginate in batches of up to 20 IDs and aggregate the results.

**For company-wide or department-level summary rates:** call `adminParticipationReport` with `view: 'giving_and_receiving'` and the relevant date range. This gives participation percentages by group without enumerating every individual.

Present the people as a plain list in alphabetical order, not ranked by how long they've waited, and don't score, rank, or compare individuals or managers. Use the last-recognized date only to decide who belongs on the list (no recognition in the chosen window); leave out per-person day counts. A team-level total is fine: "6 of the 14 people in Support haven't been recognized in the last 30 days."

After surfacing the list, offer to take action: "Would you like to recognize any of these people now?" and transition into the `give-recognition` or `recognize-my-team` workflow.

**Access note:** `adminUsersLastRecognized` requires admin or manager-level access. If the call fails with a permissions error, explain what access is needed. `adminParticipationReport` requires admin or reports admin access.

**Date range:** if the user doesn't specify a time window, default to the last 30 days and tell them what range you used.
