---
source: farmer/rss
feed: simon-willison
farmed: 2026-12-17T05:05:08.738570+00:00
title: "datasette-enrichments 0.7a0"
url: https://simonwillison.net/2026/Dec/16/datasette-enrichments/
published: 2026-12-16
author: 
---

# datasette-enrichments 0.7a0

<p><strong>Release:</strong> <a href="https://github.com/datasette/datasette-enrichments/releases/tag/0.7a0">datasette-enrichments 0.7a0</a></p>
        <p>Datasette Enrichments provides a platform for enriching tables in Datasette - by performing actions that work against every row in a table or filtered table, such as geocoding.</p>
<p>This new release of the base plugin upgrades enrichments for Datasette's new design, in particular by moving the enrichments interface into a modal dialog similar to how insert/update and alter table work in Datasette core.</p>
<p><img alt="A modal dialog that says Enrich data in places - 50 rows selected, OpenCage geocoded, Geocode to latitude/longitude points using OpenCage - a Geocode input field holds {{ address}} and there is an Enrich data button at the bottom." src="https://static.simonwillison.net/static/2026/enrich-ui.webp" /></p>
<p>Enrichments also now integrate with <a href="https://agent.datasette.io/">Datasette Agent</a>. You can ask your agent to help modify a table and, if there's an appropriate enrichment, it will pre-populate the form for you so you can hit "Enrich data" to apply the transformation yourself.</p>
<p>See <a href="https://simonwillison.net/2026/Dec/16/datasette-enrichments/">today's advent calendar video</a> for a demo of enrichments in action.</p>
    
    
        <p>Tags: <a href="https://simonwillison.net/tags/datasette">datasette</a>, <a href="https://simonwillison.net/tags/enrichments">enrichments</a></p>
