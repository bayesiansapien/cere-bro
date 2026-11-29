---
source: farmer/rss
feed: simon-willison
farmed: 2026-11-29T15:40:50.062229+00:00
title: "datasette-charts-pie 0.1a0"
url: https://simonwillison.net/2026/Nov/28/datasette-charts-pie/
published: 2026-11-28
author: 
---

# datasette-charts-pie 0.1a0

<p><strong>Release:</strong> <a href="https://github.com/datasette/datasette-charts-pie/releases/tag/0.1a0">datasette-charts-pie 0.1a0</a></p>
        <p>I don't like pie charts or donut charts, so I left them out of <a href="https://charts.datasette.io">datasette-charts</a> - but then I needed to build a plugin to exercise the ability to add new chart types... and here we are!</p>
<div>
  <img alt="Pie chart" src="https://raw.githubusercontent.com/datasette/datasette-charts-pie/refs/heads/main/screenshots/pie.png" style="width: 100%; height: auto;" />
  <img alt="Donut chart" src="https://raw.githubusercontent.com/datasette/datasette-charts-pie/refs/heads/main/screenshots/donut.png" style="width: 100%; height: auto;" />
  <img alt="Sunburst chart" src="https://raw.githubusercontent.com/datasette/datasette-charts-pie/refs/heads/main/screenshots/sunburst.png" style="width: 100%; height: auto;" />
  <img alt="Rose chart" src="https://raw.githubusercontent.com/datasette/datasette-charts-pie/refs/heads/main/screenshots/rose.png" style="width: 100%; height: auto;" />
</div>

<p>Here are live demos (in Datasette Lite) of <a href="https://lite.datasette.io/?install=datasette-charts-pie#/content/pypi_packages#chart=%7B%22v%22%3A1%2C%22type%22%3A%22pie%22%2C%22encoding%22%3A%7B%22x%22%3A%7B%22column%22%3A%22license%22%2C%22limit%22%3A10%2C%22other%22%3Atrue%7D%2C%22y%22%3A%7B%22aggregate%22%3A%22count%22%7D%7D%2C%22options%22%3A%7B%22labels%22%3A%22percent%22%2C%22sweep%22%3A%22full%22%7D%7D">Pie</a>, <a href="https://lite.datasette.io/?install=datasette-charts-pie#/content/stats#chart=%7B%22v%22%3A1%2C%22type%22%3A%22donut%22%2C%22encoding%22%3A%7B%22x%22%3A%7B%22column%22%3A%22package%22%2C%22limit%22%3A6%2C%22other%22%3Atrue%7D%2C%22y%22%3A%7B%22column%22%3A%22downloads%22%2C%22aggregate%22%3A%22sum%22%7D%7D%2C%22options%22%3A%7B%22labels%22%3A%22percent%22%2C%22sweep%22%3A%22full%22%2C%22center%22%3A%22total%22%7D%7D">Donut</a>, <a href="https://lite.datasette.io/?install=datasette-charts-pie#/content/releases#chart=%7B%22v%22%3A1%2C%22type%22%3A%22sunburst%22%2C%22encoding%22%3A%7B%22x%22%3A%7B%22column%22%3A%22author%22%2C%22limit%22%3A6%7D%2C%22series%22%3A%7B%22column%22%3A%22repo%22%2C%22limit%22%3A5%7D%2C%22y%22%3A%7B%22aggregate%22%3A%22count%22%7D%7D%7D">Sunburst</a>, <a href="https://lite.datasette.io/?install=datasette-charts-pie#/content/releases#chart=%7B%22v%22%3A1%2C%22type%22%3A%22rose%22%2C%22encoding%22%3A%7B%22x%22%3A%7B%22column%22%3A%22published_at%22%7D%2C%22y%22%3A%7B%22aggregate%22%3A%22count%22%7D%7D%2C%22options%22%3A%7B%22cycle%22%3A%22hour%22%7D%7D">Rose</a>.</p>
    
    
        <p>Tags: <a href="https://simonwillison.net/tags/datasette-charts">datasette-charts</a>, <a href="https://simonwillison.net/tags/datasette">datasette</a>, <a href="https://simonwillison.net/tags/visualization">visualization</a></p>
