<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=bbc-scraper"><img src="images/banner.png" alt="BBC Scraper API by Piloterr – scrape BBC data as JSON" width="100%"></a>
</p>

# BBC Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=bbc-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr BBC Scraper API** lets you extract public data from BBC as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **BBC Article API** — Get the headline, authors, dates, section, topics, image and full text of a BBC article from its URL, for media monitoring or text analysis.
- **BBC Search API** — List BBC stories matching a keyword, or shown on a section page or the News front, with titles, URLs and dates, to discover and track coverage.

Use it for media monitoring, news aggregation, sentiment analysis, market intelligence or grounding LLM answers with fresh articles.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [BBC Article API](#bbc-article-api) | `/v2/bbc/article` | 100 | Get the headline, authors, dates, section, topics, image and full text of a BBC article from its URL, for media monitoring or text analysis. |
| [BBC Search API](#bbc-search-api) | `/v2/bbc/search` | 100 | List BBC stories matching a keyword, or shown on a section page or the News front, with titles, URLs and dates, to discover and track coverage. |

## Table of contents

- [How it works](#how-it-works)
- [BBC Article API](#bbc-article-api)
- [BBC Search API](#bbc-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=bbc-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## BBC Article API

Get the headline, authors, dates, section, topics, image and full text of a BBC article from its URL, for media monitoring or text analysis.

`GET | POST https://api.piloterr.com/v2/bbc/article` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Full URL of a story on bbc.com or bbc.co.uk, or a path starting with a slash, such as a url value returned by BBC Search. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/bbc/article",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.bbc.com/news/articles/c6wyy9080x2mo",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type BbcArticle = {
  id?: string;
  url?: string;
  title?: string;
  topics?: {
    url?: string;
    title?: string;
  }[];
  authors?: string[];
  section?: string;
  image_url?: string;
  paragraphs?: string[];
  updated_at?: string;
  word_count?: number;
  description?: string;
  published_at?: string;
};

const params = new URLSearchParams({
  "query": "https://www.bbc.com/news/articles/c6wyy9080x2mo",
});

const response = await fetch(`https://api.piloterr.com/v2/bbc/article?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as BbcArticle;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/bbc/article
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.bbc.com/news/articles/c6wyy9080x2mo"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": "urn:bbc:optimo:asset:c6wyy9080x2mo",
  "url": "https://www.bbc.com/news/articles/c6wyy9080x2mo",
  "title": "Megaspeed: Singapore becomes first country to charge firm in Nvidia scandal",
  "topics": [
    {
      "url": "https://www.bbc.com/news/topics/c4nrdv135zet",
      "title": "International Business"
    },
    {
      "url": "https://www.bbc.com/news/topics/c302m85qe3yt",
      "title": "Singapore"
    }
  ],
  "authors": [
    "example"
  ],
  "section": "Business",
  "image_url": "https://ichef.bbci.co.uk/news/480/cpsprodpb/85d9/live/ed059a40-ff2b-11f1-98a3-c1a7b2fcc972.jpg",
  "paragraphs": [
    "Singapore has brought criminal charges against Megaspeed, the technology firm at the centre of Nvidia's unfolding scandal.",
    "Megaspeed was a little-known firm based in Singapore until October, when it emerged that Nvidia's chief executive Jensen Huang had an aff…"
  ],
  "updated_at": "2026-12-28T03:37:58Z",
  "word_count": 621,
  "description": "The firm is under scrutiny over alleged chip smuggling and an ex-executive's affair with Jensen Huang.",
  "published_at": "2026-12-28T02:47:31Z"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | string | BBC identifier of the story. |
| `url` | string | URL of the story, without query string. |
| `title` | string | Headline of the story. |
| `topics[]` | object[] | Topics tagged on the story, each with a title and the url of the topic page. |
| `topics[].url` | string |  |
| `topics[].title` | string |  |
| `authors` | string[] | Byline as printed by the page; one entry can hold several names. |
| `section` | string | Section of the site, such as Business, when the page names one. |
| `image_url` | string | URL of the main image. |
| `paragraphs` | string[] | Body text in reading order, one string per paragraph. |
| `updated_at` | string | Date and time of the last update in UTC, ISO 8601. |
| `word_count` | integer | Number of words reported by the page. |
| `description` | string | Short summary published with the story. |
| `published_at` | string | First publication date and time in UTC, ISO 8601. |

## BBC Search API

List BBC stories matching a keyword, or shown on a section page or the News front, with titles, URLs and dates, to discover and track coverage.

`GET | POST https://api.piloterr.com/v2/bbc/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | — | A keyword, or the URL of a page on bbc.com or bbc.co.uk. Empty reads the BBC News front page. |
| `page` | number | — | Page number for a keyword search, starting at 1. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/bbc/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "climate",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type BbcSearch = {
  results?: {
    id?: string;
    url?: string;
    title?: string;
    is_live?: boolean;
    section?: string;
    image_url?: string;
    updated_at?: string;
    description?: string;
    content_type?: string;
  }[];
  pagination?: {
    next?: string;
    page?: number;
    per_page?: number;
    total_pages?: unknown;
    total_results?: unknown;
  };
};

const params = new URLSearchParams({
  "query": "climate",
});

const response = await fetch(`https://api.piloterr.com/v2/bbc/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as BbcSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/bbc/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "climate"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": "w3ct99jl",
      "url": "https://www.bbc.com/audio/play/w3ct99jl",
      "title": "The Climate Question explains: Renewable energy",
      "is_live": false,
      "section": "Factual",
      "image_url": "https://ichef.bbci.co.uk/images/ic/{recipe}/p0psbcxj.jpg",
      "updated_at": "2026-12-13T00:00:00Z",
      "description": "Ten of the most popular questions on the technology set to power our future",
      "content_type": "audio"
    },
    {
      "id": "urn:pubpipe:wwverticals:article:future/article/20261218-10-quiet-climate-and-nature-wins-in-2026",
      "url": "https://www.bbc.com/future/article/20261218-10-quiet-climate-and-nature-wins-in-2026",
      "title": "10 quiet climate and nature wins in 2026",
      "is_live": false,
      "section": "Future",
      "image_url": "https://ichef.bbci.co.uk/images/ic/1920xn/p0pv0h8b.jpg",
      "updated_at": "2026-12-21T10:00:00Z",
      "description": "The impacts of climate change have been stark this year – but there have also been positive breakthroughs that may have slipped under you…",
      "content_type": "article"
    }
  ],
  "pagination": {
    "next": "https://www.bbc.com/search?q=climate&page=2",
    "page": 1,
    "per_page": 9,
    "total_pages": null,
    "total_results": null
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Entries of the page. Each has title and url, and when available id, description, image_url, section, content_type, is_live and updated_at. |
| `results[].id` | string |  |
| `results[].url` | string |  |
| `results[].title` | string |  |
| `results[].is_live` | boolean |  |
| `results[].section` | string |  |
| `results[].image_url` | string |  |
| `results[].updated_at` | string |  |
| `results[].description` | string |  |
| `results[].content_type` | string |  |
| `pagination` | object | page, per_page (number of results returned), total_results and total_pages (null), and next, the BBC URL of the following search page or null. |
| `pagination.next` | string |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | null |  |
| `pagination.total_results` | null |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Article | Search |
|---|---|---|
| cURL (Bash) | [`article`](examples/curl/article.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`article`](examples/php/article.php) | [`search`](examples/php/search.php) |
| C# | [`article`](examples/csharp/Article.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`article`](examples/go/article.go) | [`search`](examples/go/search.go) |
| Java | [`article`](examples/java/ArticleExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`article`](examples/ruby/article.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`article`](examples/nodejs/article.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Media monitoring** — Track mentions of your brand, competitors or topics as soon as stories are published.
- **News aggregation** — Build feeds and digests from front pages, sections and keyword searches.
- **NLP & sentiment analysis** — Run classification, entity extraction or sentiment models on clean article text.
- **Market intelligence** — Follow sector news for research, alerts and reports.
- **LLM grounding** — Feed AI agents and RAG pipelines with fresh, structured articles.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — BBC plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=bbc-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape BBC?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice. Article text is usually protected by copyright: monitoring headlines and links is common, but republishing full articles generally requires the publisher's permission.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/bbc/article` **100**, `/v2/bbc/search` **100**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=bbc-scraper) for plans.

### What data does the BBC API return?

Each endpoint returns structured JSON: **BBC Article** — `id`, `url`, `title`, `topics[]`, `topics[].url`, `topics[].title`; **BBC Search** — `results[]`, `results[].id`, `results[].url`, `results[].title`, `results[].is_live`, `results[].section`.

### How do I paginate BBC results?

Use the `page` parameter and keep requesting while the response indicates more results.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [20 Minutes Scraper API](https://github.com/piloterr/20minutes-scraper)
- [ABC News Australia Scraper API](https://github.com/piloterr/abcnetau-scraper)
- [Actu-Environnement Scraper API](https://github.com/piloterr/actuenvironnement-scraper)
- [Al Jazeera Scraper API](https://github.com/piloterr/aljazeera-scraper)
- [Al-Monitor Scraper API](https://github.com/piloterr/almonitor-scraper)
- [Ars Technica Scraper API](https://github.com/piloterr/arstechnica-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=bbc-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=bbc-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=bbc-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=bbc-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>BBC is a trademark of its respective owner. This repository is not affiliated with or endorsed by BBC. Examples are released under the MIT license.</sub>
