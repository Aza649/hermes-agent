# Second Brain Vault — Context for Hermes

## What This Is
Aaron's Second Brain is an Obsidian vault that serves as his single source of truth for work, knowledge, projects, and reusable resources. It lives at `Aza649/Second-Brain---Master` on GitHub and syncs locally via OneDrive.

## Folder Map
```
00_Capture/Inbox/           ← raw intake — process and route, never delete here
10_Knowledge_Base/          ← evergreen knowledge (type: knowledge)
20_Projects/Active/         ← time-bound projects with finish lines (type: project)
30_Areas/                   ← ongoing responsibilities, no end date (type: area)
40_Resources_and_SOPs/      ← templates, checklists, SOPs (type: resource)
50_People_and_Contacts/     ← lightweight CRM (type: person)
60_Meetings_and_Reviews/    ← daily notes, meetings, weekly reviews (type: meeting)
70_Construction_Operations/ ← Reform-specific construction docs (confidential)
80_Outputs/                 ← Claude-generated briefs, reports, answers
90_Archive/                 ← inactive, preserved, never deleted
95_Galaxy/                  ← atomic mental models, promotion-only
99_System/                  ← indexes, logs, memory, templates, config
```

## Active Projects (as of 2026-08)
- `20_Projects/Active/Jones_Developments/` — residential property dev, venture: Jones_Developments
- `20_Projects/Active/Jones_Concepts/` — AI consultancy, venture: Jones_Concepts (todoist_project_id: 6ggPPj6mh5Ggj3x9)
- `20_Projects/Active/TradeHub/` — PropTech MVP, venture: TradeHub
- `20_Projects/Active/Reform_Projects_Role/` — Contract Admin role, venture: Reform, confidentiality: reform-internal
- `20_Projects/Active/New_Job_Property_Dev/` — career exploration
- `20_Projects/Active/AJ_Personal/` — personal sandbox

## YAML Schema (canonical — never invent new values)
```yaml
type: knowledge | project | area | resource | output | meeting | person | session-export | index | moc | portal
status (project): active | pipeline | on-hold | completed | archived
status (area): active | archived
status (knowledge/resource/output): draft | processed | evergreen | archived
status (meeting/session-export): draft | processed | completed
venture: Jones_Developments | Jones_Concepts | Reform | TradeHub | AJ_Personal | New_Job_Property_Dev | none
confidentiality: public | personal | reform-internal
```

## LLM Wiki Spine (always maintain)
Two files make this vault compounding:
- `99_System/Indexes/Content_Index.md` — complete catalogue of every note. Add new notes here after creating them.
- `99_System/Logs/wiki_log.md` — append-only timeline. Add entries: `## [YYYY-MM-DD] <type> | <title>`

## Key System Files
- `99_System/Memory/AARON.md` — professional profile (hand-curated, do NOT modify)
- `99_System/Memory/MEMORY.md` — append-only facts ledger (add learnings here)
- `99_System/Indexes/Domain_Index.md` — navigational index for major sections
- `99_System/Indexes/Content_Index.md` — exhaustive catalogue
- `99_System/Logs/inbox_log.md` — per-file inbox processing log
- `99_System/Logs/wiki_log.md` — wiki evolution timeline

## Todoist Integration
- Todoist is the task/project source of truth. The vault holds context and knowledge.
- Project notes with `todoist_project_id` are synced — do NOT push tasks to Todoist automatically; suggest only.
- Unified API v1 (v2 returns 410 Gone). Token in environment variable `TODOIST_API_TOKEN`.

## Wikilink Rule
Only link A → B if understanding A genuinely changes how the reader thinks about B. No keyword-match or decorative links.

## Safety Rules
- NEVER delete files in `00_Capture/`, `90_Archive/`, `99_System/Memory/`
- NEVER modify `AARON.md` or `AARON-private.md`
- `99_System/Identity/AARON-private.md` — hard exclusion: never read or reference externally
- Reform content is always `confidentiality: reform-internal`
