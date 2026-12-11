---
source: farmer/rss
feed: simon-willison
farmed: 2026-12-11T11:13:27+00:00
title: "Unpatched critical vulnerabilities in orjson"
url: https://simonwillison.net/2026/Dec/11/unpatched-critical-vulnerabilities-in-orjson/
published: 2026-12-11
author: ""
---

# Unpatched critical vulnerabilities in orjson

<p><strong><a href="https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/">Unpatched critical vulnerabilities in orjson</a></strong></p>
Trail of Bits found critical vulnerabilities in the <code>orjson</code> Python/C JSON parsing library, and were unable to get the maintainer to release a patched version. </p>
<p>If you use it to handle JSON from untrusted sources (a very common use case for that library) you should act now. Removing it entirely or switching to the new <a href="https://github.com/trailofbits/meteorjson">meteorjson</a> fork are two good options.</p>
<p>You should also check that none of the software or libraries you use depend on <code>orjson</code>. <a href="https://gitranks.com/package/pypi/orjson">According to gitranks</a> it's the 155th most popular package on PyPI, with 227 million monthly downloads. Dependents include vLLM, AutoGPT, Streamlit, DSPy and many more.


    <p>Tags: <a href="https://simonwillison.net/tags/json">json</a>, <a href="https://simonwillison.net/tags/python">python</a>, <a href="https://simonwillison.net/tags/security">security</a></p>
