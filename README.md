<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Global News Search via GDELT & NewsAPI in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-news/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-news/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-news/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-news?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/news/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-news</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

Search global news coverage from SQL. A [VGI](https://github.com/Query-farm/vgi-python)
worker that exposes a `news_search(...)` table function over a **pluggable
provider** surface — **GDELT** (free, no key) by default, **NewsAPI** behind a
key — normalising every provider to one unified schema.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/news/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'news' AS news (
  TYPE vgi,
  LOCATION 'uvx --from git+https://github.com/Query-farm/vgi-news@v0.5.0 vgi-news-worker'
);

-- List the available providers and their key requirements.
SELECT provider, requires_key
FROM news.main.news_providers
ORDER BY provider;

-- Fetch the 10 most recent headlines mentioning 'climate summit'.
SELECT title, url, domain, seendate
FROM news.main.news_search('climate summit', count := 10);

-- Rank domains by how many 'elections' articles they ran in the last two
-- days.
SELECT domain, count(*) AS articles
FROM news.main.news_search('elections', timespan := '2d', count := 50)
GROUP BY domain
ORDER BY articles DESC;
```

## Documentation

- **[Orchard: Global News Search via GDELT & NewsAPI](https://query.farm/products/orchard/connectors/news/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/news/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## License

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
