<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=oceanio-scraper"><img src="images/banner.png" alt="Ocean.io Scraper API by Piloterr – scrape Ocean.io data as JSON" width="100%"></a>
</p>

# Ocean.io Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=oceanio-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Ocean.io Scraper API** lets you extract public data from Ocean.io as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Oceanio Search API** — Search Ocean.io by domain or company name and get the matched company, similar companies and the people linked to the domain.

Use it for lead generation, CRM enrichment, market mapping, investment research or job market analytics.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Oceanio Search API](#oceanio-search-api) | `/v2/oceanio/search` | 100 | Search Ocean.io by domain or company name and get the matched company, similar companies and the people linked to the domain. |

## Table of contents

- [How it works](#how-it-works)
- [Oceanio Search API](#oceanio-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=oceanio-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Oceanio Search API

Search Ocean.io by domain or company name and get the matched company, similar companies and the people linked to the domain.

`GET | POST https://api.piloterr.com/v2/oceanio/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Company domain, company name or website link. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/oceanio/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "stripe.com",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type OceanioSearch = {
  total?: number;
  people?: {
    "stripe.com"?: unknown[];
  };
  results?: {
    url?: string;
    logo?: string;
    name?: string;
    score?: number;
    domain?: string;
    countries?: string[];
    locations?: {
      locality?: string;
    }[];
    industries?: string[];
    description?: string;
    company_size?: string;
    people_count?: number;
    year_founded?: number;
    website_status?: number;
    social_networks?: {
      url?: string;
      platform?: string;
    }[];
  }[];
  companies?: {
    url?: string;
    logo?: string;
    name?: string;
    domain?: string;
    countries?: string[];
    locations?: {
      locality?: string;
    }[];
    industries?: string[];
    description?: string;
    company_size?: string;
    people_count?: number;
    year_founded?: number;
    website_status?: number;
    social_networks?: {
      url?: string;
      platform?: string;
    }[];
  }[];
};

const params = new URLSearchParams({
  "query": "stripe.com",
});

const response = await fetch(`https://api.piloterr.com/v2/oceanio/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as OceanioSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/oceanio/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "stripe.com"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "total": 11123,
  "people": {
    "stripe.com": []
  },
  "results": [
    {
      "url": "https://omise.co",
      "logo": "https://cdn.ocean.io/logos/omise.co/d48b1be4c2945ade0084ca70c26d2ae5d1106997.png",
      "name": "Omise",
      "score": 1,
      "domain": "omise.co",
      "countries": [
        "jp",
        "my"
      ],
      "locations": [
        {}
      ],
      "industries": [
        "Payments",
        "Financial Services"
      ],
      "description": "Founded in 2013, Omise specializes in online payment solutions designed to help businesses thrive in the digital economy. We believe that…",
      "company_size": "1001-5000",
      "people_count": 376,
      "year_founded": 2013,
      "website_status": 0,
      "social_networks": [
        {},
        {}
      ]
    },
    {
      "url": "https://www.pesapal.com",
      "logo": "https://cdn.ocean.io/logos/pesapal.com/c40ae708fb556c7ed0fe32b319f6ce6f2d2d53ba.png",
      "name": "Pesapal",
      "score": 1,
      "domain": "pesapal.com",
      "countries": [
        "ke",
        "rw"
      ],
      "locations": [
        {}
      ],
      "industries": [
        "Payments",
        "Financial Services"
      ],
      "description": "We’re the leading payment services company with local know-how in building payments and business tools for Africa. Since 2009 we’ve empow…",
      "company_size": "1001-5000",
      "people_count": 301,
      "year_founded": 2009,
      "website_status": 0,
      "social_networks": [
        {},
        {}
      ]
    }
  ],
  "companies": [
    {
      "url": "https://stripe.com",
      "logo": "https://cdn.ocean.io/logos/stripe.com/bc743000320fa743a12384b7ba496bb3b68216c4.png",
      "name": "Stripe",
      "domain": "stripe.com",
      "countries": [
        "au",
        "br"
      ],
      "locations": [
        {}
      ],
      "industries": [
        "Payments",
        "Financial Services"
      ],
      "description": "Stripe builds programmable financial services. Millions of companies—from the world’s largest enterprises to the most ambitious startups—…",
      "company_size": "50000+",
      "people_count": 15271,
      "year_founded": 2009,
      "website_status": 0,
      "social_networks": [
        {},
        {}
      ]
    }
  ]
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `total` | integer | Number of similar companies the site reports, more than the number returned. |
| `people` | object | People grouped by domain: first_name, last_name, job_title, photo and id when known. |
| `people.stripe.com` | any[] |  |
| `results[]` | object[] | Similar companies: name, domain, url, firmographic fields and a relevance score when given. |
| `results[].url` | string |  |
| `results[].logo` | string |  |
| `results[].name` | string |  |
| `results[].score` | integer |  |
| `results[].domain` | string |  |
| `results[].countries` | string[] |  |
| `results[].locations[]` | object[] |  |
| `results[].industries` | string[] |  |
| `results[].description` | string |  |
| `results[].company_size` | string |  |
| `results[].people_count` | integer |  |
| `results[].year_founded` | integer |  |
| `results[].website_status` | integer |  |
| `results[].social_networks[]` | object[] |  |
| `companies[]` | object[] | The matched company, with the same fields as a result. |
| `companies[].url` | string |  |
| `companies[].logo` | string |  |
| `companies[].name` | string |  |
| `companies[].domain` | string |  |
| `companies[].countries` | string[] |  |
| `companies[].locations[]` | object[] |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Oceanio Search |
|---|---|
| cURL (Bash) | [`search`](examples/curl/search.sh) |
| PHP | [`search`](examples/php/search.php) |
| C# | [`search`](examples/csharp/Search.cs) |
| Go | [`search`](examples/go/search.go) |
| Java | [`search`](examples/java/SearchExample.java) |
| Ruby | [`search`](examples/ruby/search.rb) |
| Node.js | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Lead generation** — Build target account lists from public company data.
- **CRM enrichment** — Keep firmographics, websites and descriptions up to date.
- **Market mapping** — Map competitors and segments across countries and industries.
- **Investment research** — Screen companies, funding and signals for deal flow.
- **Job market analytics** — Track hiring, roles and salaries where available.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Ocean.io plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=oceanio-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Ocean.io?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/oceanio/search` **100**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=oceanio-scraper) for plans.

### What data does the Ocean.io API return?

Each endpoint returns structured JSON: **Oceanio Search** — `total`, `people`, `people.stripe.com`, `results[]`, `results[].url`, `results[].logo`.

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

- [Capterra Scraper API](https://github.com/piloterr/capterra-scraper)
- [ClearedJobs Scraper API](https://github.com/piloterr/clearedjobs-scraper)
- [Company Database Scraper API](https://github.com/piloterr/company-data-api)
- [Crunchbase Scraper API](https://github.com/piloterr/crunchbase-scraper)
- [Europages Scraper API](https://github.com/piloterr/europages-scraper)
- [Fiverr Scraper API](https://github.com/piloterr/fiverr-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=oceanio-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=oceanio-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=oceanio-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=oceanio-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Ocean.io is a trademark of its respective owner. This repository is not affiliated with or endorsed by Ocean.io. Examples are released under the MIT license.</sub>
