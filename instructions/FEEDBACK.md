## PURPOSE

Search the internet for feedback on Agama - SLES/openSUSE web-based installer
and create a monthly report for it.

## Instructions

- PRE-REQUISITE: Before starting, always delete any existing files in the `instructions/` directory beside this file (e.g. scratchpad or temporary files).
- Search for feedback on Agama or SLES/Leap/openSUSE/Slowroll/SUSE web-based installer in the timeframe from the end date of the last report in the `reports/` directory to the present moment.
- Analyze it and identify positives, negatives, and suggestions for improvements.
- Recognize what version is used:
  - Leap 16.0 and SLES 16.0 share the same version (Agama 22).
  - Leap 16.1 and SLES 16.1 share version 24.
  - Tumbleweed and Slowroll use the latest version (Agama Latest, e.g., Agama 25, 26).
- Generate a report that summarizes all positives, negatives, and suggestions for improvement for each code stream.
  The report must include resolved final links to the sources of such feedback so they can later be checked.
  Save the generated report as a Markdown file named `YYYY-MM.md` where `YYYY` is the current year and `MM` is the current month in the `reports/` directory.
- Prioritize searching high-signal community hubs such as `forums.opensuse.org`, the `r/openSUSE` subreddit, and official SUSE/openSUSE mailing lists (`lists.opensuse.org`).
- ALWAYS perform a broader generic web search (e.g., using negative search operators `-site:...`) to capture feedback, reviews, and news from independent blogs, tech websites, and other external sources. Do not limit the search solely to the community hubs.
- INCLUDE GENERIC DISTRIBUTION REVIEWS: Search not only for Agama-specific keywords, but also for generic reviews, hands-on impressions, and evaluations of openSUSE Leap 16/16.1, SLES 16/16.1, Tumbleweed, and Slowroll. General distribution reviews frequently dedicate sections to the installation experience and contain valuable feedback on the installer.
- EXCLUDE official documentation sites and official project blogs (e.g., `documentation.suse.com`, `susedoc.github.io`, `yast.opensuse.org`, `news.opensuse.org`) as primary feedback sources, as they represent official project resources. However, DO include community discussions, forum threads, and Reddit reactions sparked by official announcements.
- If a YouTube video is used as a source, verify that the URL actually exists (e.g., via `https://www.youtube.com/oembed?url=<url>`). Keep the link in the sources list but ALWAYS append a transcription or detailed summary of the important parts of the video to the end of the report.
- Calculate the exact date range from the end date of the last report in the `reports/` directory up to today's current date (the now moment) and restrict your search queries to that timeframe. Write the timeframe to the report header.
- MANDATORY DATE VERIFICATION: You MUST explicitly verify the exact publication or last-modified date (year, month, and day) of every candidate source before including it. Search tools and aggregators frequently return top-ranking articles, videos, or forum threads from previous years (e.g., 2024 or 2025) that match the month/topic. Reject and exclude any source whose date is outside the calculated timeframe.

## Report Structure Template

All generated reports must follow this standard Markdown structure:

```markdown
# Agama Web Installer - Community Feedback Report
*Timeframe Analyzed:* [Start Date, Year] - [End Date, Year]

## Overview
[Executive summary of major milestones, distributions released/updated, and community sentiment during this period.]

---

## Positives

*   **[Descriptive Title]:** [Detailed explanation of positive feedback, features praised, and context.]
    *   *Codestream:* [Target distribution and Agama version, e.g., openSUSE Tumbleweed (Agama Latest)]
    *   *Sources:* [Source Title](URL), [Source Title](URL)

---

## Negatives

*   **[Descriptive Title]:** [Detailed explanation of bugs, friction, regressions, or complaints.]
    *   *Codestream:* [Target distribution and Agama version]
    *   *Sources:* [Source Title](URL)

---

## Suggestions for Improvement

*   **[Descriptive Title]:** [Actionable suggestion addressing specific community pain points.]
    *   *Codestream:* [Target distribution and Agama version]
    *   *Sources:* [Source Title](URL)

---

## Video Transcriptions and Detailed Summaries (Optional)
[Include only if one or more verified YouTube videos are cited as sources.]
```

## Known Edge Cases

- Users sometimes refer to Agama simply as "the new YaST" or confuse the two. Ensure the feedback specifically references the new web-based installer/Agama.
- Users rarely mention exact Agama version numbers (like Agama 22 or Agama 24). Infer the version based on the OS mentioned:
  - Tumbleweed / Slowroll = Agama Latest
  - Leap 16.0 / SLES 16.0 = Agama 22
  - Leap 16.1 / SLES 16.1 = Agama 24
- Search tools may return obfuscated grounding links (e.g., `vertexaisearch.cloud.google.com`). Resolve these to their final destination URLs (e.g., using `curl -sI "<url>" | grep -i location`) before writing them to the report.
- Distribution reviews often do not feature "Agama" in their title (e.g., titled "openSUSE Leap 16.1 Hands-on" or "Testing SLES 16"). Always inspect the installation and setup sections of these general distro reviews to extract notes, praises, or complaints regarding the installer.
- Search engines and aggregators often surface discussions, videos, and articles from previous years that share the same month (e.g., September 2024 instead of September 2026). Do not trust search snippet dates or month/day matches alone; always inspect the full timestamp (including the year) from the source metadata, API, or page headers to ensure it strictly falls within the calculated timeframe.
- **Discourse JSON API on `forums.opensuse.org`:** `forums.opensuse.org` runs Discourse, which provides public JSON endpoints that make date and content verification exact and fast without scraping dynamic HTML:
  - Topic details: `https://forums.opensuse.org/t/<topic-id>.json`
  - Forum search: `https://forums.opensuse.org/search.json?q=<query>`
- **Anti-Bot & Network Challenges on Reddit and Mailing Lists:**
  - `reddit.com` may return HTTP 403 blocks to requests from cloud container IP addresses. Rely on search engine grounding/snippets for Reddit content, but always resolve and include the final `https://www.reddit.com/r/openSUSE/comments/...` destination URLs.
  - `lists.opensuse.org` may serve a JavaScript Proof-of-Work challenge page. Use search snippets to inspect email threads or supply a standard browser User-Agent with curl where possible.
- **Synthetic/Hallucinated Video Links:** Search aggregators sometimes produce plausible but non-existent YouTube video URLs. Always verify that candidate YouTube videos return HTTP 200 (e.g., via `https://www.youtube.com/oembed?url=<url>` or curl) before using them as sources.

## Validation

- Report must list positives, negatives, and suggestions for improvements.
- Each entry must have links to one or more sources used (resolved to their final destination URL).
- Each entry must specify the Agama version or codestream (e.g., Tumbleweed, Leap 16.0, Leap 16.1).
- Every cited source MUST be verified to have been published or actively updated within the calculated timeframe (matching the target year, month, and day range).
- If YouTube videos are cited, full transcriptions or detailed summaries of key segments must be appended to the report.
