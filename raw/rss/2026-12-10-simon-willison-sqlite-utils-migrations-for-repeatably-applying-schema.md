---
source: farmer/rss
feed: simon-willison
farmed: 2026-12-11T08:00:12+00:00
title: "sqlite-utils migrations, for repeatably applying schema changes to a SQLite database (Advent Day 10)"
url: https://simonwillison.net/2026/Dec/10/sqlite-utils-migrations/
published: 2026-12-10
author: ""
---

# sqlite-utils migrations, for repeatably applying schema changes to a SQLite database (Advent Day 10)

<p><strong><a href="https://www.youtube.com/watch?v=cHWTj4e5B2Q">sqlite-utils migrations, for repeatably applying schema changes to a SQLite database (Advent Day 10)</a></strong></p>
I added database migrations to <a href="https://sqlite-utils.datasette.io/en/stable/changelog.html#v4-0">sqlite-utils in version 4</a> in July, then today I extended them to add CLI commands for creating new migrations in <a href="https://sqlite-utils.datasette.io/en/stable/changelog.html#v4-3">version 4.3</a>. Today's video shows how you can use the CLI tool to create and modify tables, recording those changes in a <code>migrations.py</code> file that can then be applied to other copies of the same database. Here's <a href="https://sqlite-utils.datasette.io/en/stable/migrations.html#migrations-record">the relevant documentation</a>.</p>
<p> 


    <p>Tags: <a href="https://simonwillison.net/tags/schema-migrations">schema-migrations</a>, <a href="https://simonwillison.net/tags/sqlite">sqlite</a>, <a href="https://simonwillison.net/tags/sqlite-utils">sqlite-utils</a></p>
