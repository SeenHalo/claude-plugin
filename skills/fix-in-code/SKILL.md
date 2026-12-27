---
name: fix-in-code
description: Use when the user wants to fix SeenHalo issues (SEO, AEO or GEO) directly in the website code in this repository, such as titles, meta descriptions, canonical tags, structured data (schema), llms.txt, robots.txt, sitemaps, headings or alt text.
---

Fix SeenHalo issues in the code of the website open in this repository.

1. If you don't have the website's `projectId`, call `list_projects` and match the domain to this
   repository (check its config, `package.json`, deploy settings or README). If it isn't clear,
   ask which website this repository builds.
2. Call `list_issues` for that website. Show the top open issues, highest impact first, and ask
   which to fix. Default to the ones that are changes in code: titles, meta descriptions,
   canonicals, `robots.txt`, sitemaps, `llms.txt`, structured data, headings, alt text, internal
   links.
3. For each chosen issue, find where the affected page is rendered in this repository (layouts,
   page templates, head or metadata helpers, static files) and make the smallest change that
   fixes it, in the project's own style and framework conventions.
4. Facts go only from what the code or SeenHalo already says: business name, address, prices,
   services. Never invent facts for schema, `llms.txt` or page copy. When a value is unknown,
   write `[PLACEHOLDER: what is needed]` and list it for the user.
5. Run the project's own build, lint or tests if it has them. Show the diff and a one-line reason
   per change.
6. Don't commit, push or deploy unless the user asks. After it is deployed, offer `start_scan`
   (only when the user agrees) so SeenHalo can confirm the fix, then `get_scan_status`.

Issues that need work outside the code (Google Business Profile, directory listings, reviews,
other sites mentioning the brand) are not code changes. Explain them briefly and link to
https://app.seenhalo.com/app/projects/{projectId}/issues.
