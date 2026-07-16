# claude-skill-job-search-api

A [Claude and agent skill](https://agentskills.io/specification) that turns Google Jobs into a job search API for apps, agents, and alert pipelines, powered by the [Google Jobs Scraper](https://apify.com/johnvc/Google-Jobs-Scraper?fpr=9n7kx3&fp_sid=skillrepo) on Apify. Installs in Claude Code, Cursor, and other skills-compatible agents.

## What it does

One call takes a role and location and returns fresh, structured listings with direct apply links, ready to dedupe by job_id and serve as a feed. Bounded per-poll cost, freshness filtering on posted_at, and a scheduling pattern for recurring feeds.

## Install

```bash
npx skills add johnisanerd/claude-skill-job-search-api
```

The skill lives in the `apify-job-search-api/` folder. You can also copy that folder straight into your agent's skills directory.

## Powered by

- Actor: [Google Jobs Scraper](https://apify.com/johnvc/Google-Jobs-Scraper?fpr=9n7kx3&fp_sid=skillrepo) (pay per page, MCP-ready)
- Companion skill: [claude-skill-scrape-google-jobs](https://github.com/johnisanerd/claude-skill-scrape-google-jobs)
