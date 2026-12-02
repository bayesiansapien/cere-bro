---
source: farmer/rss
feed: simon-willison
farmed: 2026-12-02T12:00:36.325103+00:00
title: "Large CSV imports in Datasette (Datasette Advent Day 1)"
url: https://simonwillison.net/2026/Dec/1/large-csv-imports-in-datasette-datasette-advent-day-1/
published: 2026-12-01
author: 
---

# Large CSV imports in Datasette (Datasette Advent Day 1)

<p><strong><a href="https://www.youtube.com/watch?v=_M0VqicJWqA">Large CSV imports in Datasette (Datasette Advent Day 1)</a></strong></p>
My open source project Datasette has accumulated a <em>lot</em> of new features this year that I haven't done a great job in explaining. I've decided to fix that this December through an advent calendar format: every day up to Christmas I'll be publishing a short video demonstrating a new feature of Datasette or the wider Datasette plugin ecosystem.</p>
<p> </p>

<p>Today's covers a feature that I just landed in <a href="https://docs.datasette.io/en/latest/changelog.html#a46-2026-12-01">Datasette 1.0a46</a> a few hours ago: large CSV imports. You can now import CSV or TSV files of any size into a Datasette table using the browser upload tool - the files are streamed and parsed in your browser and sent to the Datasette insert API in batches.</p>
<p>In the video I import 26,000 rows of <a href="https://www.inaturalist.org/home">iNaturalist</a> observation data in just a few seconds. I then go on to show faceting to analyze data, plus a new UI for selecting and reordering the columns in a table.


    <p>Tags: <a href="https://simonwillison.net/tags/csv">csv</a>, <a href="https://simonwillison.net/tags/youtube">youtube</a>, <a href="https://simonwillison.net/tags/datasette">datasette</a>, <a href="https://simonwillison.net/tags/inaturalist">inaturalist</a></p>
