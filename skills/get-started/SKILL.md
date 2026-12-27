---
name: get-started
description: Use when someone first connects SeenHalo or asks what it can do, how they are doing, or where to start with SEO, AEO or GEO for their website.
---

SeenHalo checks a website for SEO (ranking in Google), AEO (being the direct answer in snippets,
AI Overviews and voice) and GEO (being named and cited by AI chat engines such as ChatGPT, Gemini,
Claude and Perplexity). Its Visibility Score (0-100) is 0.40 x SEO + 0.25 x AEO + 0.35 x GEO.

When the user starts:

1. Call `list_projects` to see their websites. If there is more than one, ask which one.
2. Call `get_visibility_score` for that website and report the score, its SEO, AEO and GEO parts
   and the 30-day change, in two or three short sentences.
3. Offer the next step in plain words: "Want to see what to fix first?" (`list_issues`) or
   "Want to see which AI assistants mention you?" (`get_ai_mentions`).

If there are no websites yet, or no finished scan, say so and send them to
https://app.seenhalo.com to add their website. For any public website, `free_public_check` gives a
link to SeenHalo's free check.

Rules:

- Never invent scores, rankings or AI mentions. If data is missing, say what would fill it (a scan,
  choosing questions to track, connecting Search Console).
- Always say how AI-visibility numbers were measured, using the `method` the tools return.
- Only call `start_scan` when the user asks for a scan.
- Keep answers short and practical, in the user's language.
