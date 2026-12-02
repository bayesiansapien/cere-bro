---
source: farmer/rss
feed: simon-willison
farmed: 2026-12-02T12:00:36.325103+00:00
title: "datasette 1.0a46"
url: https://simonwillison.net/2026/Dec/1/datasette-2/
published: 2026-12-01
author: 
---

# datasette 1.0a46

<p><strong>Release:</strong> <a href="https://github.com/simonw/datasette/releases/tag/1.0a46">datasette 1.0a46</a></p>
        <p>The big new feature in this alpha is large CSV imports, which I demonstrate in <a href="https://simonwillison.net/2026/Dec/1/large-csv-imports-in-datasette-datasette-advent-day-1/">the first video</a> in a new advent calendar series that I'm planning on running up to Christmas.</p>
<p>Also in this release: row pages now list incoming many-to-one foreign key rows, in a similar format to the new <a href="https://docs.datasette.io/en/latest/many_to_many.html#seeing-related-rows">many-to-many feature</a>, e.g. at the bottom of <a href="https://datasette.io/legislators/legislators/O000172">this legislators database page for Alexandria Ocasio-Cortez</a>:</p>
<p><img alt="Screenshot of a &quot;Related rows&quot; panel from a database web interface, listing three related tables with linked row IDs shown as pill-shaped buttons: &quot;Related rows&quot; heading, then &quot;legislator_terms where legislator_id = this 4 total&quot; with buttons &quot;44981&quot;, &quot;44980&quot;, &quot;44979&quot;, &quot;44978&quot;; then &quot;offices where legislator_id = this 2 total&quot; with buttons &quot;O000172-queens&quot;, &quot;O000172-bronx&quot;; then &quot;social_media where legislator_id = this 1 total&quot; with button &quot;O000172&quot;. The &quot;4 total&quot;, &quot;2 total&quot; and &quot;1 total&quot; text is underlined as links." src="https://static.simonwillison.net/static/2026-12-01/CleanShot%202026-12-01%20at%204.48.18%20PM.png" /></p>
    
    
        <p>Tags: <a href="https://simonwillison.net/tags/datasette">datasette</a></p>
