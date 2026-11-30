---
name: web-fetch
description: >
  Reads a public web page or file by URL and returns a condensed summary or
  answer that keeps code and commands verbatim. Use when the agent needs
  information from a specific external URL. Distinct from web-search, which
  finds URLs when none is given.
---

# Web Fetch

Fetch a URL to disk, extract its main content, and have a sub-agent condense it so page text stays out of main context.

## Process

1. `scripts/fetch.sh <url>`
   stdout: path to saved file. On exit 1: report stderr to user, suggest
   they paste the page content, stop.

2. `scripts/extract.sh <path> [--selector SEL] >/dev/null`
   Discard stdout: it repeats the full extracted text. stderr `saved: <file>`
   names the extracted file. On exit 2: retry `--selector body`.

3. Delegate the saved file path (or the step 1 raw file path if step 2 still
   exits 2) to a readonly sub-agent, which reads the file itself:
   - Forward your communication/markdown rules
   - Code, commands, blockquotes: copy verbatim -- the caller runs or quotes
     them, and a paraphrase breaks both
   - Preserve structure (headings, lists, links)
   - Source URL at top of output
   - Research question or "summarize for user"
   - Text under 100 chars of prose, only scripts, or mostly navigation:
     reply with which, instead of a summary

4. Write delegate output beside the step 1 file: its path with `-raw`
   replaced by `-summary.md`.

5. Use delegate output only.

## Traps

- htmlq missing: extract.sh warns, ignores `--selector`, skips metadata, and
  converts the whole page. pandoc missing: no warning; sed strips single-line
  tags, so script text and multi-line tags survive. Install hint:
  `cargo install htmlq` (binary lands in `~/.cargo/bin`, found only if that
  directory is on PATH).
- Boilerplate in output (delegate reports nav or footer text): the cascade
  kept the first match of `article`, `main`, then
  `.content, .post-content, #content, .markdown-body, .entry-content`. Retry
  `--selector` with a later candidate or the page's own container id or class
  from the raw file.
- SPA/JS-rendered: delegate reports under 100 chars or only scripts.
  Report "requires JavaScript rendering." Suggest user paste.
- Login wall: SSO-protected sites can redirect to a sign-in page that returns
  200, so fetch.sh exits 0. A sign-in host in the `effective-url` stderr line
  means auth is required: report, suggest user paste.
- Large page: extracted file over 100KB (`wc -c <file>`): tell delegate to
  focus on sections relevant to research question.
