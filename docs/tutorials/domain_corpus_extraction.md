# Building a Domain Corpus with Scrapling

Scrapling is often introduced as a web scraping library, but it is also a strong fit for **domain corpus acquisition** workflows used in RAG systems, knowledge bases, and domain-specific LLM pipelines.

This tutorial shows how to use Scrapling to collect and normalize **public HTML reference content** into artifacts that are easier to chunk, index, and retrieve later.

The example uses a mineral reference page, but the same pattern works for legal, medical, scientific, education, and market-intelligence corpora.

## When Scrapling is a good fit

Scrapling is especially useful when your corpus source is:

- a public HTML article or reference page
- semi-structured but not perfectly clean
- likely to change layout over time
- too noisy to pass raw HTML directly into your embedding or retrieval pipeline
- occasionally protected enough that a plain `requests.get()` approach is unreliable

It is **not** the whole corpus pipeline by itself. In most domain-LLM stacks, Scrapling is best used for:

1. acquisition
2. targeted extraction
3. normalization before chunking/embedding

## A practical pipeline shape

A common production pattern looks like this:

```text
source catalog
  -> fetch strategy selection
  -> Scrapling fetching/parsing
  -> normalized text artifact
  -> chunking
  -> indexing / embeddings
  -> RAG / fine-tuning datasets
```

In practice, you usually want a fetch ladder:

1. plain HTTP for simple sites
2. Scrapling `Fetcher` for browser-like HTTP sessions
3. Scrapling `DynamicFetcher` for JavaScript-heavy pages
4. Scrapling `StealthyFetcher` only when appropriate for policy-compliant collection

## Example: collect one mineral reference page

This example extracts the main article text, headings, captions, and link text from a public mineral page, then turns it into a retrieval-ready text record.

```python
from __future__ import annotations

import json
from urllib.request import Request, urlopen

from scrapling.parser import Selector

USER_AGENT = "Mozilla/5.0 (compatible; DomainCorpusBot/0.1)"
SELECTOR_CANDIDATES = ["article", "main", "[role='main']", "body"]


def fetch_html(url: str, timeout: int = 30) -> tuple[str, str]:
    request = Request(url, headers={"User-Agent": USER_AGENT})
    with urlopen(request, timeout=timeout) as response:
        return response.read().decode("utf-8", errors="ignore"), response.geturl()


def normalize_text(value: str) -> str:
    return "\n".join(line.strip() for line in value.splitlines() if line.strip())


def pick_root(page: Selector) -> tuple[Selector, str]:
    for selector in SELECTOR_CANDIDATES:
        match = page.css(selector).first
        if match:
            text = normalize_text(
                match.get_all_text(
                    "\n",
                    strip=True,
                    ignore_tags=("script", "style", "noscript", "svg", "iframe"),
                )
            )
            if len(text) >= 400:
                return match, selector
    return page.css("body").first or page, "body"


def extract_reference_record(url: str) -> dict:
    html, final_url = fetch_html(url)
    page = Selector(html, url=final_url, adaptive=True)
    root, chosen_selector = pick_root(page)

    title = root.css("h1::text").get() or page.css("title::text").get() or "untitled"
    subtitle = root.css("h2::text").get() or root.css("h4::text").get() or ""
    headings = [item.strip() for item in root.css("h2::text, h3::text").getall() if item.strip()]
    captions = [item.strip() for item in root.css(".caption::text, figcaption::text").getall() if item.strip()]
    body = normalize_text(
        root.get_all_text(
            "\n",
            strip=True,
            ignore_tags=("script", "style", "noscript", "svg", "iframe"),
        )
    )

    return {
        "source_url": final_url,
        "title": title.strip(),
        "subtitle": subtitle.strip(),
        "selector": chosen_selector,
        "section_headings": headings,
        "captions": captions,
        "body": body,
    }


if __name__ == "__main__":
    record = extract_reference_record("https://geology.com/minerals/quartz.shtml")
    print(json.dumps(record, indent=2, ensure_ascii=False))
```

## Why this is better than dumping raw HTML

This pattern usually improves downstream corpus quality because it:

- narrows extraction to the main content region
- removes obvious page chrome and script/style noise
- preserves semantic structure like headings and captions
- produces text that is much easier to chunk intelligently
- keeps a path open for adaptive relocation if the page layout changes later

## Suggested artifact layout

For domain-LLM work, it helps to store more than one representation of a page:

```text
raw/source.html
parsed/document.json
parsed/document.txt
chunks/chunks.jsonl
manifest.json
```

Recommended meaning:

- `raw/source.html`: original fetched page for reproducibility
- `parsed/document.json`: structured extraction output
- `parsed/document.txt`: flattened text used by simple chunkers
- `chunks/chunks.jsonl`: retrieval-ready chunk objects
- `manifest.json`: provenance, fetch mode, selector choice, and stats

## Choosing the right fetcher

### Start with `Selector` over downloaded HTML

If the page is publicly accessible and simple, downloading HTML and parsing it with `Selector` is often enough.

### Move to `Fetcher`

Use `Fetcher` when you need:

- browser-like headers and TLS behavior
- a more realistic HTTP client than a plain urllib/requests call
- session persistence across related requests

### Move to `DynamicFetcher`

Use `DynamicFetcher` when:

- important content is injected by JavaScript
- the site depends on client-side rendering
- you need real page interaction before extracting the final DOM

### Use `StealthyFetcher` carefully

Use `StealthyFetcher` only for policy-compliant collection where stronger anti-bot resistance is necessary and justified. It should not be your default for normal public reference pages.

## Corpus design tips

### 1. Keep provenance with every record

Store at least:

- source URL
- final URL after redirects
- access date
- fetch method
- chosen selector
- source/site identifier

### 2. Keep source-specific extraction profiles

Different sites often deserve different selector strategies.

Example profile shape:

```python
SOURCE_PROFILES = {
    "geology.com": {
        "selectors": ["article", "main", "body"],
    },
    "example-journal.org": {
        "selectors": ["main article", "article", "body"],
    },
}
```

### 3. Chunk after normalization, not before

Chunking noisy HTML-derived text usually gives worse retrieval quality than chunking curated text extracted from a meaningful content region.

### 4. Separate HTML pages from PDFs

Scrapling is strongest on HTML and browser-driven collection. If a source is mostly PDF-first, pair Scrapling with a dedicated PDF extraction path instead of forcing everything through the same HTML workflow.

## Safety and policy notes

Before scaling a crawl, review:

- `robots.txt`
- site terms of service
- source ownership / licensing
- rate limits and crawl delays
- whether you really need browser automation for that source

For recurring domain corpus collection, prefer:

- conservative rate limits
- checkpointing/resume support
- deduplication by canonical URL or content hash
- explicit per-source rules instead of one generic scraper

## Where this pattern works well

This tutorial pattern is a strong fit for:

- mineralogy or geology reference pages
- public scientific explainers
- museum or specimen pages
- legal reference pages
- government technical pages
- product or taxonomy catalogs with stable structure

## Next steps

Once this single-page pattern works, the usual progression is:

1. wrap it in a per-source profile system
2. switch fetch modes based on failure conditions
3. store manifests and chunk artifacts for each document
4. use Scrapling spiders for large recurring collections
5. add adaptive scraping for sources whose layouts drift over time

If your end goal is a domain-specific LLM or RAG assistant, that usually makes Scrapling the **front door of the corpus pipeline** rather than the entire pipeline itself.
