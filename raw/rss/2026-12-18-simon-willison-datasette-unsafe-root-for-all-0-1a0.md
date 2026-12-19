---
source: farmer/rss
feed: simon-willison
farmed: 2026-12-19T05:08:40.569463+00:00
title: "datasette-unsafe-root-for-all 0.1a0"
url: https://simonwillison.net/2026/Dec/18/datasette-unsafe-root-for-all/
published: 2026-12-18
author: 
---

# datasette-unsafe-root-for-all 0.1a0

<p><strong>Release:</strong> <a href="https://github.com/datasette/datasette-unsafe-root-for-all/releases/tag/0.1a0">datasette-unsafe-root-for-all 0.1a0</a></p>
        <p>A really simple Datasette plugin - here's the full implementation:</p>
<pre><span class="pl-k">from</span> <span class="pl-s1">datasette</span> <span class="pl-k">import</span> <span class="pl-s1">hookimpl</span>

<span class="pl-en">@<span class="pl-en">hookimpl</span></span>
<span class="pl-k">def</span> <span class="pl-en">actor_from_request</span>():
    <span class="pl-k">return</span> {<span class="pl-s">"id"</span>: <span class="pl-s">"root"</span>}</pre>

<p>I found myself wanting this for my local development servers - running this to get a root session for all requests is useful for testing new plugins:</p>
<pre><code>uvx --with datasette-unsafe-root-for-all datasette
</code></pre>
    
    
        <p>Tags: <a href="https://simonwillison.net/tags/datasette">datasette</a>, <a href="https://simonwillison.net/tags/uv">uv</a></p>
