---
source: farmer/rss
feed: simon-willison
farmed: 2026-12-19T05:08:40.569463+00:00
title: "ijson-pyodide 3.6.0.post1"
url: https://simonwillison.net/2026/Dec/18/ijson-pyodide/
published: 2026-12-18
author: 
---

# ijson-pyodide 3.6.0.post1

<p><strong>Release:</strong> <a href="https://github.com/simonw/ijson-pyodide/releases/tag/3.6.0.post1">ijson-pyodide 3.6.0.post1</a></p>
        <p>See alse <a href="https://simonwillison.net/2026/Dec/17/re2-pyodide/">re2-pyodide</a> the other day - the <a href="https://github.com/ICRAR/ijson">ijson</a> Python streaming JSON parser library doesn't yet have a WebAssembly/Pyodide wheel on PyPI, so I've published this one as a stop-gap until they have their own.</p>
<p>You can use it in <code>pyproject.toml</code> like this:</p>
<pre><code>dependencies = [
    "ijson; sys_platform != 'emscripten'",
    "ijson-pyodide; sys_platform == 'emscripten'",
]
</code></pre>
<p>Now that Datasette plugins <a href="https://simonwillison.net/2026/Nov/17/datasette-lite/">work in Datasette Lite</a> I keep finding dependencies like this that need a Pyodide wheel.</p>
    
    
        <p>Tags: <a href="https://simonwillison.net/tags/pyodide">pyodide</a>, <a href="https://simonwillison.net/tags/webassembly">webassembly</a>, <a href="https://simonwillison.net/tags/python">python</a>, <a href="https://simonwillison.net/tags/projects">projects</a>, <a href="https://simonwillison.net/tags/json">json</a>, <a href="https://simonwillison.net/tags/datasette-lite">datasette-lite</a></p>
