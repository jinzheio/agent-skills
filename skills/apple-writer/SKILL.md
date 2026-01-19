---
name: apple-writer
description: "Monitor Apple-related news sources and draft WeChat Official Account articles based on events from the last 24 hours. Use when user asks to: (1) Gather latest Apple news from Twitter/X, Weibo, or websites, (2) Draft WeChat articles about Apple, (3) Create content based on recent Apple developments, or (4) Monitor specific Apple topics (MacBook, Vision Pro, etc.)."
---

# Apple Writer

Gather the latest Apple information and draft articles for WeChat Official Account.

## Configuration

Read `sources.json` to identify targets:
- **Twitter Accounts**: Key opinion leaders and officials to monitor
- **Weibo Keywords**: Topics to search on Weibo
- **Websites**: Major Apple news portals to scrape
- **Topics**: Specific areas of interest (MacBook, Vision Pro, etc.)

## Workflow

### 1. Gather News (Last 24 Hours Only)

Use Playwright via `mcp_next-devtools_browser_eval` for efficient scraping.

**For detailed scraping steps and code examples**, see [references/scraping-guide.md](references/scraping-guide.md)

Quick workflow:
- Start browser and navigate to each website in sources.json
- Extract article titles, timestamps, URLs, and authors
- Filter to keep only articles from the last 24 hours
- Read full content of top 3-5 most relevant articles
- Cross-reference findings with web search
- Close browser when complete

**Validation**: Confirm timestamps are within 24 hours and note source credibility (official announcements > Gurman/Kuo reports > other leaks)

### 2. Analyze and Synthesize

- Classify information by configured topics (Hardware, Software, Corporate/Stocks)
- Filter out low-credibility rumors unless from major sources
- Identify the top 3-5 most significant stories

### 3. Draft Articles

Draft 3-5 independent articles based on the most significant stories.

**For complete article format specifications, templates, and examples**, see [references/article-formats.md](references/article-formats.md)

Key requirements:
- Title: Catchy but accurate (max 20 chars preferred)
- Summary: 1-2 sentence overview
- Source citation: `📌 来源：[Website] | [Author] | [Time]` with credibility indicator (✅/⚠️)
- Body: Introduction, details, analysis, conclusion
- Tags: Relevant hashtags

**Quality standards**:
- MUST: Include exact publication time in every article
- MUST: Distinguish confirmed news (✅) from rumors (⚠️)
- AVOID: Articles citing news older than 24 hours
- AVOID: Mixing old predictions with new developments

**Tone**: Professional yet accessible, objective but enthusiastic about technology

### 4. Output

Present drafts in clear Markdown format, separated by horizontal rules (`---`).
