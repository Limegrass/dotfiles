---
name: token-estimate
description: >
  Counts tokens locally in files, directories, or piped text and reports per-file and total counts.
  Use when sizing a prompt, skill, document, or diff against a context or token budget, or
  comparing token cost between versions of a text, even when the request asks how big or how
  long something is rather than naming tokens.
compatibility: Python 3.8-3.13 with anthropic-tokenizer (default) or tiktoken; jq for the filter example.
---

# Token Estimate

```sh
python3 scripts/estimate.py [targets...] [-t anthropic,tiktoken]
```

- `targets`: file paths, directories (recursive), or `-` for stdin (the default when no target is given)
- `-t`: comma-separated tokenizers (default: `anthropic`; `tiktoken` uses GPT-4's cl100k_base)
- Directory targets count every file, hidden and `.git` included; for a repository pass `$(git ls-files)` instead.
- Skill size: count `SKILL.md` apart from `scripts/` and `references/`; only `SKILL.md` loads on activation.

## Output

Output shape (illustrative counts):

```json
{"files": [{"path": "SKILL.md", "tokens": {"anthropic": 210}}, {"path": "<stdin>", "content": "hello", "tokens": {"anthropic": 1}}], "total": {"anthropic": 211}}
```

```sh
# stdin entries echo the piped text; drop it when the text is already in context
echo "hello" | python3 scripts/estimate.py | jq 'del(.files[].content)'
```
