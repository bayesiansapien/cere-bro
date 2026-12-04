---
source: farmer/rss
feed: simon-willison
farmed: 2026-12-04T05:05:33.145893+00:00
title: "datasette-graphql 3.1a0"
url: https://simonwillison.net/2026/Dec/3/datasette-graphql/
published: 2026-12-03
author: 
---

# datasette-graphql 3.1a0

<p><strong>Release:</strong> <a href="https://github.com/simonw/datasette-graphql/releases/tag/3.1a0">datasette-graphql 3.1a0</a></p>
        <p>The most notable features in this release for the Datasette GraphQL API endpoint plugin:</p>
<ul>
<li>GraphQL queries now run as the signed-in actor, so they work on instances and tables that require authentication - whether the actor signed in with a cookie or an API token. <a href="https://github.com/simonw/datasette-graphql/issues/97">#97</a></li>
<li>Upgraded the bundled GraphiQL from 1.5.1 to 4.1.2. <a href="https://github.com/simonw/datasette-graphql/pull/106">#106</a></li>
<li>GraphiQL now sends queries to the correct endpoint when Datasette is running with a <code>base_url</code>, including in <a href="https://lite.datasette.io/">Datasette Lite</a>. <a href="https://github.com/simonw/datasette-graphql/pull/106">#106</a></li>
<li>Now requires Datasette 1.0a47 or later.</li>
</ul>
<p>Getting GraphiQL working with Datasette Lite was worthwhile because it means I can now link to live demos of different queries without needing to run a dedicated server. The README has <a href="">links to those</a> in a bunch of places now, for example <a href="https://lite.datasette.io/?install=datasette-graphql&amp;url=https://gist.githubusercontent.com/simonw/77d1a7cdb8df33e32b5f7fcd9c31405d/raw/github.db#/graphql/github?query=%0A%7B%0A%20%20issues%20%7B%0A%20%20%20%20nodes%20%7B%0A%20%20%20%20%20%20number%0A%20%20%20%20%20%20title%0A%20%20%20%20%20%20user%20%7B%0A%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20login%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A">this one</a>.</p>
<p>I had to bump to <a href="https://github.com/graphql/graphiql/blob/main/packages/graphiql/CHANGELOG.md#412">GraphiQL 4.1.2</a> but no later because GraphiQL versions 5 and 6 switch CodeMirror out for Monaco, and Monaco still doesn't have a good story for running on a mobile phone.</p>
    
    
        <p>Tags: <a href="https://simonwillison.net/tags/datasette">datasette</a>, <a href="https://simonwillison.net/tags/graphql">graphql</a></p>
