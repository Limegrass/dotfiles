---
name: web-search
description: >
  Searches the public web and returns result titles, URLs, and snippets, plus an answer from the
  snippets or, when they fall short, the most relevant pages. Use when the agent needs to research
  a public topic, find external documentation, or look up a public error message. Distinct from
  web-fetch, which reads a known URL, and from internal search tools, which cover company-internal
  topics.
---

# Web Search

Search DuckDuckGo with a precise query, list results, and fetch only pages the snippets cannot answer.

## Rules

- Queries go to DuckDuckGo, a third party. Use public terms only: strip
  internal hostnames, internal service and package names, account and
  ticket IDs, and code -- company data defaults to Confidential and is not
  shared with unapproved third parties.

## Engine

DuckDuckGo `/html/` endpoint. Only reliable curl-accessible search engine.

URL: `https://html.duckduckgo.com/html/?q=${encoded}`

Rate limit: captchas on burst. HTTP 202 with puzzle. Duration unknown.

DDG redirects: result links contain `//duckduckgo.com/l/?uddg=...`.
Actual URL: the `uddg=` value up to the next `&`, percent-decoded.

DDG-specific operators:
- `~"phrase"`: semantic similarity (experimental)
- `+term`: boost (not supported elsewhere)
- `filetype:`: pdf, doc(x), xls(x), ppt(x), html only

## Process

1. Construct query:

   Make the first query precise:

   - 3-5 discriminating keywords. No sentences.
   - Quote multi-word identifiers: `"cold start"` not `cold start`.
   - `site:` if domain known.
   - `-site:pinterest.com -site:quora.com` to exclude noise.
   - Errors: quote the message's public part (exception type and text, no
     internal paths, hosts, or IDs) + language/framework.
   - Comparison: `X vs Y`, quote proper nouns.

2. Encode the query, then invoke web-fetch and run only its step 1 on the
   engine URL:
   ```sh
   encoded=$(printf '%s' '"cold start" lambda' | jq -sRr @uri)
   ```
   Single-quote the query: it contains double quotes.

3. Throttle check on the raw file from step 2:
   `rg -qi 'anomaly-modal|captcha' <raw-file>`. Match -> stop and tell the
   user DuckDuckGo is rate-limiting; do not retry in this task.

4. Resume web-fetch at its step 2. Research question: "list each result's
   title, decoded `uddg=` URL, and snippet". Answer from snippets when they
   cover the question; otherwise run web-fetch on the 1-3 most relevant
   result URLs.

## Traps

- Zero or off-topic results: drop quotes and operators, keep the 2-3 most
  distinctive terms, retry once -- each retry spends rate-limit budget.
- Content farms, SEO listicles, and AI-generated summaries rank high and
  cite nothing: fetch the page they summarize instead.
