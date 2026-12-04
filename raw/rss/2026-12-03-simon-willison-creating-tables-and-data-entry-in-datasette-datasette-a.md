---
source: farmer/rss
feed: simon-willison
farmed: 2026-12-04T05:05:33.145893+00:00
title: "Creating tables and data entry in Datasette (Datasette Advent Day 3)"
url: https://simonwillison.net/2026/Dec/3/creating-tables-and-data-entry/
published: 2026-12-03
author: 
---

# Creating tables and data entry in Datasette (Datasette Advent Day 3)

<p><strong><a href="https://www.youtube.com/watch?v=i3dfR7xm3iI">Creating tables and data entry in Datasette (Datasette Advent Day 3)</a></strong></p>
Today's video covers creating tables in Datasette, inserting and updating data, altering tables, and setting up foreign key and many-to-many relationships. It also features the new ability to set the "label column" for a table (<a href="https://docs.datasette.io/en/latest/changelog.html#label-templates-and-setting-a-table-s-label-column">added in Datasette 1.0a47</a>), so that when that table is included in a relationship Datasette knows which columns to use to summarize it.</p>
<p> </p>

<p>In this video I used this <code>uvx</code> command to launch Datasette without needing to first install it:</p>
<pre><code>uvx --pre datasette sightings.db --create --root
</code></pre>
<p>The <code>--pre</code> gets me the latest Datasette alpha, <code>--create</code> causes it to create that <code>sightings.db</code> database if it does not yet exist, and the <code>--root</code> option gives me a URL in my terminal I can use to sign in as root, ensuring I have the permissions needed to create and alter tables and insert data.


    <p>Tags: <a href="https://simonwillison.net/tags/youtube">youtube</a>, <a href="https://simonwillison.net/tags/datasette">datasette</a></p>
