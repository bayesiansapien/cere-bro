---
source: farmer/rss
feed: simon-willison
farmed: 2026-12-11T08:00:12+00:00
title: "sqlite-utils 4.3"
url: https://simonwillison.net/2026/Dec/10/sqlite-utils/
published: 2026-12-10
author: ""
---

# sqlite-utils 4.3

<p><strong>Release:</strong> <a href="https://github.com/simonw/sqlite-utils/releases/tag/4.3">sqlite-utils 4.3</a></p>
        <p>As is increasingly the case this month, recording <a href="https://simonwillison.net/2026/Dec/10/sqlite-utils-migrations/">an advent calendar video</a> about migrations in <code>sqlite-utils</code> inspired me to add a new feature: you can now create and update migration files <a href="https://sqlite-utils.datasette.io/en/latest/migrations.html#creating-migrations-from-the-cli">using the CLI</a>. Here's an example:</p>
<pre><code>sqlite-utils create-table creatures.db \
  creatures id integer name text --pk id -R
sqlite-utils add-column creatures.db \
  creatures weight float --record
</code></pre>
<p><code>-R</code> is short for <code>--record</code> - in both cases it means that instead of applying the specified change to the database that change should instead be written to a <code>migrations.py</code> file.</p>
<p>Having constructed that file, you can apply those migrations to a database like this:</p>
<pre><code>sqlite-utils migrate creatures.db
</code></pre>
    
    
        <p>Tags: <a href="https://simonwillison.net/tags/sqlite-utils">sqlite-utils</a>, <a href="https://simonwillison.net/tags/schema-migrations">schema-migrations</a>, <a href="https://simonwillison.net/tags/sqlite">sqlite</a></p>
