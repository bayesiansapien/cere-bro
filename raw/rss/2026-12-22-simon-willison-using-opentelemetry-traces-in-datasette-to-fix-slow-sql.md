---
source: farmer/rss
feed: simon-willison
farmed: 2026-12-23T07:09:23.580998+00:00
title: "Using OpenTelemetry Traces in Datasette to fix slow SQL (Datasette Advent Day 22)"
url: https://simonwillison.net/2026/Dec/22/opentelemetry-traces/
published: 2026-12-22
author: 
---

# Using OpenTelemetry Traces in Datasette to fix slow SQL (Datasette Advent Day 22)

<p><strong><a href="https://datasette.io/videos/day-22-opentelemetry-traces">Using OpenTelemetry Traces in Datasette to fix slow SQL (Datasette Advent Day 22)</a></strong></p>
Alex Garcia added <a href="https://docs.datasette.io/en/latest/internals.html#opentelemetry">OpenTelemetry support to Datasette</a> earlier this year. In <a href="https://www.youtube.com/watch?v=37mhB09h6E4">today's Datasette Advent video</a> he uses it to track down a slow SQL query in a dashboard built on 7 million flights, then fixes it with indexes.</p>
<p>The video features these plugins, all created by Alex:</p>
<ul>
<li><a href="https://github.com/datasette/datasette-otel-viewer">datasette-otel-viewer</a> for debugging traces locally</li>
<li><a href="https://github.com/datasette/datasette-otel-otlp-exporter">datasette-otel-otlp-exporter</a> for sending them to OTLP endpoints</li>
<li><a href="https://github.com/datasette/datasette-otel-file-exporter">datasette-otel-file-exporter</a> for exporting traces to JSON or Parquet, locally or in S3</li>
</ul>
<p> 


    <p>Tags: <a href="https://simonwillison.net/tags/youtube">youtube</a>, <a href="https://simonwillison.net/tags/datasette">datasette</a>, <a href="https://simonwillison.net/tags/alex-garcia">alex-garcia</a>, <a href="https://simonwillison.net/tags/opentelemetry">opentelemetry</a></p>
