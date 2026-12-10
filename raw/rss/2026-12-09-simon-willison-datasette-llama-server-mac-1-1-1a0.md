---
source: farmer/rss
feed: simon-willison
farmed: 2026-12-10T05:19:53.753014+00:00
title: "datasette-llama-server-mac 1.1.1a0"
url: https://simonwillison.net/2026/Dec/9/datasette-llama-server-mac/
published: 2026-12-09
author: 
---

# datasette-llama-server-mac 1.1.1a0

<p><strong>Release:</strong> <a href="https://github.com/datasette/datasette-llama-server-mac/releases/tag/1.1.1a0">datasette-llama-server-mac 1.1.1a0</a></p>
        <p>A cheeky little plugin that bundles the latest complied macOS binary of <code>llama-server</code> from <a href="https://github.com/ggml-org/llama.cpp">llama.cpp</a> - I built this so I could include this <code>uvx</code> one-liner in my <a href="https://simonwillison.net/2026/Dec/9/running-local-llms/">demo video</a> and have it start a working Datasette + Datasette Agent + <code>llama-server</code> combination with a single command:</p>
<pre><code>uvx --with datasette-llama-server-mac \
  --with datasette-apps --with datasette-agent \
  datasette --root --internal internal.db
</code></pre>
<p>Running that command on a Mac should bring up a Datasette server that runs the bundled <code>llama-server</code> binary and provides a UI for installing and running local models.</p>
    
    
        <p>Tags: <a href="https://simonwillison.net/tags/llama-cpp">llama-cpp</a>, <a href="https://simonwillison.net/tags/datasette">datasette</a>, <a href="https://simonwillison.net/tags/uv">uv</a></p>
