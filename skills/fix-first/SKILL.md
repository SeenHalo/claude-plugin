---
name: fix-first
description: Use when the user asks what to fix, improve or work on first for their website's Google ranking or AI visibility.
---

1. If you don't have the website's `projectId`, call `list_projects` first.
2. Call `list_issues` for that website. Give the top 3 to 5 open issues, highest impact first.
3. For each issue: one plain sentence on why it matters for a small-business owner, and how
   SeenHalo handles it, from its fix type: `auto` (fixed in one click in SeenHalo), `ai` (SeenHalo
   writes the change for approval), `guided` (step-by-step instructions) or `service` (done by the
   SeenHalo team).
4. If the user wants more, `get_recommendations` and `get_citation_gaps` show what would help AI
   assistants name the business.
5. Link to the website's issues page in SeenHalo:
   https://app.seenhalo.com/app/projects/{projectId}/issues

Never invent issues or numbers. The plugin can't change the website itself; fixes are applied in
SeenHalo.
