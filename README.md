<p align="center">
  <a href="https://www.piloterr.com"><img src="images/banner.png" alt="BBC Scraper API by Piloterr – scrape BBC data as JSON" width="100%"></a>
</p>

# BBC Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr BBC Scraper API** lets you extract public data from BBC as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **BBC Article API** — Read one BBC story: headline, byline, timestamps, topics, and paragraphs.
- **BBC Search API** — List BBC News stories from the front page, a section URL, or a keyword search.

Use it for media monitoring, news aggregation, sentiment analysis, market intelligence or grounding LLM answers with fresh articles.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [BBC Article API](#bbc-article-api) | `/v2/bbc/article` | 100 | Read one BBC story |
| [BBC Search API](#bbc-search-api) | `/v2/bbc/search` | 100 | List BBC News stories from the front page, a section URL, or a keyword search. |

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

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## BBC Article API

Read one BBC story: headline, byline, timestamps, topics, and paragraphs.

`GET | POST https://api.piloterr.com/v2/bbc/article` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | BBC article URL from search, for example https://www.bbc.com/news/articles/cmkgk17zkgqeo. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/bbc/article",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.bbc.com/news/articles/cmkgk17zkgqeo",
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
  "query": "https://www.bbc.com/news/articles/cmkgk17zkgqeo",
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

{"query": "https://www.bbc.com/news/articles/cmkgk17zkgqeo"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": "urn:bbc:optimo:asset:cmkgk17zkgqeo",
  "url": "https://www.bbc.com/news/articles/cmkgk17zkgqeo",
  "title": "Hamas military chief killed in overnight Gaza strike",
  "topics": [
    {
      "url": "https://www.bbc.com/news/topics/cnx753jen5zt",
      "title": "Hamas"
    }
  ],
  "authors": [
    "example"
  ],
  "section": "Middle East",
  "image_url": "https://ichef.bbci.co.uk/news/480/cpsprodpb/464a/live/ddbe78a0-f0cf-11f1-a094-5fdc692f3e33.jpg",
  "paragraphs": [
    "Israel killed the leader of Hamas's military wing in Gaza City in an overnight strike, the Israel Defense Forces (IDF) said on Sunday.",
    "Prime Minister Benjamin Netanyahu and Defence Minister Israel Katz said Nafez Sabih was targeted in a joint operation by the IDF and Shin…"
  ],
  "updated_at": "2026-12-06T12:17:02Z",
  "word_count": 447,
  "description": "The IDF says Nafez Sabih, the head of Hamas's military wing, was killed \"to remove the threat he posed\".",
  "published_at": "2026-12-06T07:26:23Z"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | string |  |
| `url` | string |  |
| `title` | string |  |
| `topics[]` | object[] |  |
| `topics[].url` | string |  |
| `topics[].title` | string |  |
| `authors` | string[] |  |
| `section` | string |  |
| `image_url` | string |  |
| `paragraphs` | string[] |  |
| `updated_at` | string |  |
| `word_count` | integer |  |
| `description` | string |  |
| `published_at` | string |  |

## BBC Search API

List BBC News stories from the front page, a section URL, or a keyword search.

`GET | POST https://api.piloterr.com/v2/bbc/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | — | Keyword, a BBC section URL, or empty for the BBC News front. |
| `page` | number | — | Page number for a keyword search. Starts at 1. Example: 2. |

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
    next?: unknown;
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
      "id": "urn:bbc:optimo:asset:cmy0e526n42jo",
      "url": "https://www.bbc.com/news/articles/cmy0e526n42jo",
      "title": "Crowds gather on Bondi Beach to mark anniversary of mass shooting",
      "is_live": false,
      "section": "Australia",
      "image_url": "https://ichef.bbci.co.uk/news/480/cpsprodpb/2c88/live/2eb74670-f165-11f1-8477-69f8b8f099c0.jpg",
      "updated_at": "2026-12-06T10:51:18Z",
      "description": "Thousands gathered in Sydney to commemorate a year since a deadly mass shooting at a Hanukkah celebration.",
      "content_type": "article"
    }
  ],
  "pagination": {
    "next": null,
    "page": 1,
    "per_page": 35,
    "total_pages": null,
    "total_results": null
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] |  |
| `results[].id` | string |  |
| `results[].url` | string |  |
| `results[].title` | string |  |
| `results[].is_live` | boolean |  |
| `results[].section` | string |  |
| `results[].image_url` | string |  |
| `results[].updated_at` | string |  |
| `results[].description` | string |  |
| `results[].content_type` | string |  |
| `pagination` | object |  |
| `pagination.next` | null |  |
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
- **One API key, hundreds of sources** — BBC plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape BBC?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice. Article text is usually protected by copyright: monitoring headlines and links is common, but republishing full articles generally requires the publisher's permission.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/bbc/article` **100**, `/v2/bbc/search` **100**. See the [Piloterr website](https://www.piloterr.com) for plans.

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
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library).
- 🔑 [Get your API key](https://app.piloterr.com).

---

<p align="center">
  <a href="https://www.piloterr.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>BBC is a trademark of its respective owner. This repository is not affiliated with or endorsed by BBC. Examples are released under the MIT license.</sub>
