---
source: farmer/rss
feed: simon-willison
farmed: 2026-12-10T05:19:53.753187+00:00
title: "datasette 1.0a48"
url: https://simonwillison.net/2026/Dec/9/datasette/
published: 2026-12-09
author: 
---

# datasette 1.0a48

<p><strong>Release:</strong> <a href="https://github.com/simonw/datasette/releases/tag/1.0a48">datasette 1.0a48</a></p>
        <p>Another substantial feature release for the Datasette alpha series:</p>
<ul>
<li>A new table filter form, which now includes autocomplete search against foreign keys and common values. There's a video demo <a href="https://github.com/simonw/datasette/pull/3174">in the PR</a>.</li>
<li>A much improved UI for creating restricted API tokens. I <a href="https://www.youtube.com/watch?v=bCYrY5N1Rzo&amp;t=157s">demonstrated that one</a> in yesterday's advent calendar video.</li>
<li>Users with the <code>trust-query</code> permission can now created <a href="https://docs.datasette.io/en/latest/sql_queries.html#trusted-stored-queries">trusted stored queries</a> through the web UI. Previously these could only be created in a static configuration file. Trusted queries are queries that anyone can execute even if they don't have permission to interact with the underlying tables.</li>
<li>Users can now drag and drop one or more CSV/TSV/JSON files directly onto the database page to kick off a data import, or drop a single file onto a table in order to insert more data. <a href="https://github.com/simonw/datasette/pull/3184">Video in PR</a>.</li>
<li>You can now configure Datasette to <a href="https://docs.datasette.io/en/latest/configuration.html#configuration-reference-cors">allow CORS requests</a> from a specific list of domains.</li>
</ul>
    
    
        <p>Tags: <a href="https://simonwillison.net/tags/cors">cors</a>, <a href="https://simonwillison.net/tags/datasette">datasette</a>, <a href="https://simonwillison.net/tags/annotated-release-notes">annotated-release-notes</a></p>
