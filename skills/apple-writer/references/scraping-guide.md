# Web Scraping Guide for Apple News

This guide provides detailed instructions for scraping Apple-related news from websites using Playwright via `mcp_next-devtools_browser_eval`.

## Workflow

### Step 1: Start Browser

```javascript
mcp_next-devtools_browser_eval(action="start", headless=true, browser="chrome")
```

### Step 2: Scrape Each Website

For each website in `sources.json`:

#### A. Navigate to Website

```
mcp_next-devtools_browser_eval(
  action="navigate",
  url="https://www.macrumors.com/"
)
```

#### B. Extract Article List

Execute JavaScript to extract:
- Article titles
- Publication timestamps
- Article URLs
- Author names

**General Extraction Script:**
```javascript
const articles = [];
document.querySelectorAll('article, .post, .entry').forEach((el, idx) => {
  if (idx > 15) return; // Limit to top 15
  const title = el.querySelector('h2, h3, .title')?.textContent?.trim();
  const time = el.querySelector('time, .date, .timestamp')?.textContent?.trim();
  const link = el.querySelector('a')?.href;
  const author = el.querySelector('.author, .byline')?.textContent?.trim();
  if (title && link) {
    articles.push({ title, time, link, author: author || 'Unknown' });
  }
});
return articles;
```

#### C. Filter by Time

Keep only articles from the last 24 hours based on timestamps.

#### D. Read Full Articles

For top 3-5 most relevant articles:

```
mcp_next-devtools_browser_eval(action="navigate", url="[article_url]")
mcp_next-devtools_browser_eval(action="evaluate", script="document.body.innerText")
```

### Step 3: Cross-reference with Web Search

Validate findings using web search:
- Search key people: `"Mark Gurman" Apple news today`
- Search breaking news: `Apple announcement January 19 2026`

### Step 4: Close Browser

```
mcp_next-devtools_browser_eval(action="close")
```

## Validation Requirements

- **Timestamp Check**: Confirm each news item is from the last 24 hours
- **Source Verification**: Note original source (website, author, publication time)
- **Credibility Filter**: Prioritize official announcements > Gurman/Kuo reports > other leaks
