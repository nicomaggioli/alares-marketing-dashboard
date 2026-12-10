# Alares Marketing Dashboard

Internal working dashboard for Alares marketing. Static pages that read a Google Sheet.
To change what it shows, edit the sheet linked from the "Edit in Google Sheets" button.

## Updates on Dec 10, 2026
- **Content calendar fills itself in.** Planned titles come from the post builder (design/posting-calendar.html). Published posts (title, link, Blog status) come from the site's RSS feed at alaresengineering.com/blog/feed.xml. The Posts tab only needs the social statuses and Drive folders.
- **SEO page** (seo.html) reads data/seo.json: weekly and monthly numbers from Google Analytics and Search Console, top searches, indexing, PageSpeed, the AI search checklist, a to-do list and a work log. The Friday report adds a row to `weekly` each week.
- **Post builder** updated from the Claude Design export on Dec 10: 41 posts through Dec 10, the current image placements (including the six uploaded photos), and images resized to a 1600px long edge.
