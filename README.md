# Web Crawling & Scraping Examples (Python & Node.js)

![Python 3.10 or newer badge](https://img.shields.io/badge/python-3.10+-blue) ![Node.js 18 or newer badge](https://img.shields.io/badge/node.js-18+-green)

[![HasData, the web scraping API these examples call](banner.png)](https://hasdata.com/?utm_source=github&utm_medium=syndication&utm_campaign=find-all-urls-on-a-domain&utm_content=find-urls-from-any-domain-readme)

This repository contains practical examples of website link collection using **Python** and **Node.js**. It covers the whole route, from basic sitemap parsing with `requests` to crawling entire websites and scraping Google SERPs with HasData’s API.

`crawler_hasdata.py` collects a site's URLs with a HasData crawler job. The Map endpoint of the [HasData Web Scraping API](https://hasdata.com/apis/web-scraping-api?utm_source=github&utm_medium=syndication&utm_campaign=find-all-urls-on-a-domain&utm_content=find-urls-from-any-domain-readme-link) is a second way: it combines sitemap URLs with the links on the starting page.

[Get an API key](https://app.hasdata.com/sign-up?utm_source=github&utm_medium=syndication&utm_campaign=find-all-urls-on-a-domain&utm_content=find-urls-from-any-domain-readme-link) · [Map documentation](https://docs.hasdata.com/apis/web-scraping-api/map?utm_source=github&utm_medium=syndication&utm_campaign=find-all-urls-on-a-domain&utm_content=find-urls-from-any-domain-readme-link)

## Table of Contents

1. [Requirements](#requirements)
2. [Project Structure](#project-structure)
3. [Scraping & Crawling Examples](#scraping--crawling-examples)
   * [Sitemap Scraping (Requests)](#sitemap-scraping-requests)
   * [Sitemap Scraping (HasData)](#sitemap-scraping-hasdata)
   * [Full Website Crawling (HasData)](#full-website-crawling-hasdata)
   * [Crawling with AI Extraction (HasData)](#crawling-with-ai-extraction-hasdata)
   * [Google SERP Scraping (HasData)](#google-serp-scraping-hasdata)

## Requirements

**Python 3.10+** or **Node.js 18+**

### Python Setup

Required packages:

* `requests`

Install:

```bash
pip install requests
```

That is the only Python dependency.

### Node.js Setup

Required packages:

* `axios`
* `xml2js`

Install:

```bash
npm install axios xml2js
```

The HasData examples need an API key, free after sign-up.

## Project Structure

The two folders mirror each other, one script per method.

```
find-urls-from-any-domain/
│
├── Python/
│   ├── sitemap_scraper_requests.py
│   ├── sitemap_scraper_hasdata.py
│   ├── crawler_hasdata.py
│   ├── crawler_ai_hasdata.py
│   ├── google_serp_scraper_hasdata.py
│
├── NodeJS/
│   ├── sitemap_scraper_requests.js
│   ├── sitemap_scraper_hasdata.js
│   ├── crawler_hasdata.js
│   ├── crawler_ai_hasdata.js
│   ├── google_serp_scraper_hasdata.js
│
└── README.md
```

Each script is focused on a specific use case. No frameworks. Just clean and minimal examples to get things done.

## Scraping & Crawling Examples
Read full article about [scraping URLs from any website](https://hasdata.com/blog/find-all-urls-on-a-domain?utm_source=github&utm_medium=syndication&utm_campaign=find-all-urls-on-a-domain&utm_content=find-urls-from-any-domain-readme).

### Sitemap Scraping (Requests)

A basic script that fetches and parses a sitemap XML using `requests` and `xml.etree.ElementTree`. No external services involved. Good for simple sites with clean sitemaps.

Change this data:

| Parameter     | Description                  | Example                                      |
| ------------- | ---------------------------- | -------------------------------------------- |
| `sitemap_url` | URL of the sitemap to scrape | `'https://vuejs.org/sitemap.xml'` |
| `output_file` | File name to save links      | `'sitemap_links.txt'`                        |

The list lands in `sitemap_links.txt`, one URL per line.



### Sitemap Scraping (HasData)

Uses HasData's API to process a sitemap and extract links. Easier to scale, works even if the sitemap is large or spread across multiple files.

Change this data:

| Parameter    | Description                  | Example                                      |
| ------------ | ---------------------------- | -------------------------------------------- |
| `API_KEY`    | Your HasData API key         | `'111-1111-11-1'`                            |
| `sitemapUrl` | URL of the sitemap to scrape | `'https://vuejs.org/sitemap.xml'` |

Same parse as above, the request just travels through a HasData datacenter proxy.


### Full Website Crawling (HasData)

Launches a full crawl of a website using [HasData’s crawler](https://docs.hasdata.com/scrapers/websites-crawler/quickstart?utm_source=github&utm_medium=syndication&utm_campaign=find-all-urls-on-a-domain&utm_content=find-urls-from-any-domain-readme). Useful when the sitemap is missing or incomplete. Returns all discovered URLs.

Change this data:

| Parameter       | Description                         | Example                            |
| --------------- | ----------------------------------- | ---------------------------------- |
| `API_KEY`       | Your HasData API key                | `'111-1111-11-1'`                  |
| `payload.limit` | Max number of links to collect      | `20`                               |
| `payload.urls`  | List of URLs to crawl               | `['https://vuejs.org']` |
| `output_path`   | Filename to save the collected URLs | `'results_<job_id>.json'`          |

Twenty pages is a polite default, raise `limit` once the first run looks right.



### Crawling with AI Extraction (HasData)

Same as above, but adds AI-powered content extraction. You can define what kind of data you want from each page using `aiExtractRules`. Great for structured scraping.

Change this data:

| Parameter        | Description                        | Example                   | 
| ---------------- | ---------------------------------- | ------------------------- | 
| `API_KEY`        | Your HasData API key               | `'111-1111-11-1'`         | 
| `urls`           | List of URLs to crawl              | `["https://example.com"]` | 
| `limit`          | Max number of pages to crawl       | `20`                      | 
| `aiExtractRules` | JSON schema for AI content parsing | See script                | 
| `outputFormat`   | Desired output format(s)           | `["json", "text"]`        | 

The AI pass costs more credits per page, so point it at the pages worth structuring.

### Google SERP Scraping (HasData)

Sends a search query to HasData and gets back links from Google search results. No browser automation needed. Simple and fast way to collect SERP data.

Change this data:

| Parameter     | Description                | Example                         |
| ------------- | -------------------------- | ------------------------------- |
| `api_key`     | Your HasData API key       | `'YOUR-API-KEY'`                |
| `query`       | Search query for Google    | `'site:hasdata.com inurl:blog'` |
| `location`    | Search location            | `'Austin,Texas,United States'`  |
| `deviceType`  | Device type for search     | `'desktop'`                     |
| `num_results` | Number of results to fetch | `100`                           |

One query returns up to a hundred indexed URLs, no browser involved.

## Disclaimer

The examples fetch publicly available pages and sitemaps. Whether and how such collection is appropriate depends on jurisdiction, the site, and the use, and nothing in this repository is legal advice. [Is Web Scraping Legal?](https://hasdata.com/blog/is-web-scraping-legal?utm_source=github&utm_medium=syndication&utm_campaign=find-all-urls-on-a-domain&utm_content=find-urls-from-any-domain-readme) covers how we think about the question.

## More Resources

- [How to Find All URLs on a Domain](https://hasdata.com/blog/find-all-urls-on-a-domain?utm_source=github&utm_medium=syndication&utm_campaign=find-all-urls-on-a-domain&utm_content=find-urls-from-any-domain-readme), the article these examples come from
- [Web Crawling with Python](https://hasdata.com/blog/web-crawling-with-python?utm_source=github&utm_medium=syndication&utm_campaign=find-all-urls-on-a-domain&utm_content=find-urls-from-any-domain-readme)
