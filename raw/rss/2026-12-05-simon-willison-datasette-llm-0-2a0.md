---
source: farmer/rss
feed: simon-willison
farmed: 2026-12-06T05:04:55.463653+00:00
title: datasette-llm 0.2a0
url: https://simonwillison.net/2026/Dec/5/datasette-llm/
published: 2026-12-05
author: 
---

# datasette-llm 0.2a0

<p><strong>Release:</strong> <a href="https://github.com/datasette/datasette-llm/releases/tag/0.2a0">datasette-llm 0.2a0</a></p>
        <p>Installing Datasette Agent always pulls in the <code>datasette-llm</code> dependency, which itself pulls in <a href="https://llm.datasette.io/">LLM</a>.</p>
<p><code>datasette-llm</code> now adds a <code>datasette llm</code> sub-command to Datasette which makes all of the standard LLM commands available. This means that you can configure an API key like this:</p>
<pre><code>datasette llm keys set openai
# Paste key here
</code></pre>
<p>Previously you needed to use LLM directly, but if you had installed Datasette using Homebrew or <code>uv tool install datasette</code> followed by the plugin then LLM would not be on your <code>$PATH</code>.</p>
    
    
        <p>Tags: <a href="https://simonwillison.net/tags/llm">llm</a>, <a href="https://simonwillison.net/tags/datasette">datasette</a>, <a href="https://simonwillison.net/tags/generative-ai">generative-ai</a>, <a href="https://simonwillison.net/tags/datasette-agent">datasette-agent</a>, <a href="https://simonwillison.net/tags/ai">ai</a>, <a href="https://simonwillison.net/tags/llms">llms</a></p>
