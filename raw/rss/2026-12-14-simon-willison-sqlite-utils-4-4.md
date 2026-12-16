---
source: farmer/rss
feed: simon-willison
farmed: 2026-12-16T05:05:30.591548+00:00
title: "sqlite-utils 4.4"
url: https://simonwillison.net/2026/Dec/14/sqlite-utils/
published: 2026-12-14
author: 
---

# sqlite-utils 4.4

<p><strong>Release:</strong> <a href="https://github.com/simonw/sqlite-utils/releases/tag/4.4">sqlite-utils 4.4</a></p>
        <blockquote>
<p><code>table.transform()</code> and <code>table.extract()</code> now accept a <code>before_swap=</code> callback. You can use this to <a href="https://sqlite-utils.datasette.io/en/latest/python-api.html#python-api-before-swap">inspect or modify the replacement table</a> after the rows have been copied but before it takes the place of the original. (<a href="https://github.com/simonw/sqlite-utils/pull/1064">#1064</a>)</p>
</blockquote>
<p>That feature was suggested by GPT-6.3 Astra to help resolve an edge case in the implementation of <a href="https://simonwillison.net/2026/Dec/14/refactoring-tables/">column extraction for Datasette</a>.</p>
    
    
        <p>Tags: <a href="https://simonwillison.net/tags/sqlite-utils">sqlite-utils</a>, <a href="https://simonwillison.net/tags/annotated-release-notes">annotated-release-notes</a></p>
