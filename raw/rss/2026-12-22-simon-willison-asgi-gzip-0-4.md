---
source: farmer/rss
feed: simon-willison
farmed: 2026-12-23T07:09:23.580998+00:00
title: "asgi-gzip 0.4"
url: https://simonwillison.net/2026/Dec/22/asgi-gzip/
published: 2026-12-22
author: 
---

# asgi-gzip 0.4

<p><strong>Release:</strong> <a href="https://github.com/simonw/asgi-gzip/releases/tag/0.4">asgi-gzip 0.4</a></p>
        <p>My <a href="https://github.com/simonw/asgi-gzip">asgi-gzip</a> library imitates gzip compression support from Starlette using <a href="https://simonwillison.net/2022/Apr/28/issue-on-changes/">a scraping technique</a> to alert me to changes in that library.</p>
<p>This release catches up to <a href="https://github.com/simonw/asgi-gzip/issues/9">Starlette's most recent implementation</a>, including running compression tasks for large responses in a thread (except for in Pyodide, since that platform doesn't support additional threads).</p>
    
    
        <p>Tags: <a href="https://simonwillison.net/tags/starlette">starlette</a>, <a href="https://simonwillison.net/tags/gzip">gzip</a>, <a href="https://simonwillison.net/tags/asgi">asgi</a>, <a href="https://simonwillison.net/tags/pyodide">pyodide</a></p>
