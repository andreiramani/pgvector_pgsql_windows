# [pgvector](https://github.com/pgvector/pgvector) binary compile, Microsoft Windows x64, PostgreSQL

<!-- 
<br>[![oosmetrics](https://api.oosmetrics.com/api/v1/badge/achievement/440ad839-a8d7-4eb7-ad42-b5497ce3ef3d.svg)](https://oosmetrics.com/repo/andreiramani/pgvector_pgsql_windows)
-->
<hr>
<b>***** Unofficial release *****</b>

<hr>
See <a href="https://github.com/andreiramani/pgvector_pgsql_windows/releases#release-0.8.7">latest releases</a> for available version and read the <a href="https://github.com/andreiramani/pgvector_pgsql_windows/wiki">wiki</a>
<br><br><p></p>
<b>How to's v0.8.x</b>:
<br>
1. Check readme.txt (inside archive)<br>
<br>
<b>Upgrading</b>:
<br>
Extract the latest version (check readme.txt inside zip release). Then in each database you want to upgrade, run:<br>
<code>ALTER EXTENSION vector UPDATE;</code><br>
You can check the version in the current database with:<br>
<code>SELECT extversion FROM pg_extension WHERE extname = 'vector';</code><br>
<br>
<b>How to's v0.7.3, v0.7.4</b>:
<br>
1. Extracted zip file to "[pg_installed folder]\share\extension\"<br>
2. Activate extension with <code>create extension vector</code>
<br>
<a href="https://www.navicat.com/en/products/navicat-premium">
    <img src="img/01-create_extension.jpg" alt="Screenshot made with Navicat Premium">
</a><br><br>
3. Run this query to check if the extension is enable (t) <br> <code>SELECT extname,extrelocatable,extversion FROM pg_extension where extname='vector'</code>
<br>
<a href="https://www.navicat.com/en/products/navicat-premium">
    <img src="img/02-check_extension.jpg" alt="Screenshot made with Navicat Premium">
</a>

<p></p>
<hr>
Contributor compiler: <a href="https://github.com/vjivandro">vjivandro</a> (v0.7.3, v0.7.4), <a href="https://github.com/andreiramani">andreiramani</a> (v0.8.0 - v0.8.7)
<p></p>

<!-- 
[![oosmetrics](https://api.oosmetrics.com/api/v1/badge/achievement/440ad839-a8d7-4eb7-ad42-b5497ce3ef3d.svg)](https://oosmetrics.com/repo/andreiramani/pgvector_pgsql_windows)

[![Star History Chart](https://api.star-history.com/svg?repos=andreiramani/pgvector_pgsql_windows&type=Date)](https://star-history.com/#andreiramani/pgvector_pgsql_windows&Date)
-->

[![Star History Chart](https://api.star-history.com/chart?repos=andreiramani/pgvector_pgsql_windows&type=date&legend=bottom-right)](https://www.star-history.com/?repos=andreiramani%2Fpgvector_pgsql_windows&type=date&legend=bottom-right)
