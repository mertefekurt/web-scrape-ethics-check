# web-scrape-ethics-check

This project is now part of [recordlint](https://github.com/mertefekurt/recordlint) as `recordlint check web-scrape-ethics-check`. This repository is archived.

Review scraping plans for robots, rate limits, and data-use constraints.

It is a small command-line checker with no dependencies. Give it a file of short, plain-language records and it reports the ones that match a known problem.

## Checks

| Rule | Severity | Problem | Suggested fix |
| --- | --- | --- | --- |
| `robots-unknown` | high | Robots policy unknown | Check robots and terms |
| `no-rate-limit` | medium | Rate limit missing | Set polite crawl rate |
| `personal-data` | low | Personal data may be scraped | Review privacy basis |

## Install

Requires Python 3.11 or newer.

```bash
git clone https://github.com/mertefekurt/web-scrape-ethics-check.git
cd web-scrape-ethics-check
python -m pip install .
```

## Example

`examples/sample.txt` contains:

```text
robots unknown rate_limit none personal_data true
```

```bash
web-scrape-ethics-check examples/sample.txt
```

```text
# web-scrape-ethics-check report

risk level: **high**
score: `9`
records scanned: `1`

## Findings

- **high** `robots-unknown` in `line:1`: robots policy unknown
  - recommendation: check robots and terms
- **medium** `no-rate-limit` in `line:1`: rate limit missing
  - recommendation: set polite crawl rate
- **low** `personal-data` in `line:1`: personal data may be scraped
  - recommendation: review privacy basis
```

A record that passes every check looks like this:

```text
robots allowed rate_limit 1/sec personal_data false
```

## Options

- Input can be plain text (one record per line), CSV, JSON, or JSONL. The format is taken from the file extension; override it with `--format`.
- `--json` prints JSON instead of Markdown, and `--out FILE` writes the report to a file.
- `--fail-on low|medium|high` sets the lowest severity that fails the run (default: `high`).

Exit codes: `0` nothing at or above the threshold, `1` unreadable input, `2` findings at or above the threshold.

## Limitations

The rules are regular expressions over text ([rules.py](src/web_scrape_ethics_check/rules.py)). They recognise specific wording and do not parse real configuration or source files, so a clean report only means that none of these phrases appeared.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
ruff check .
```

## License

[MIT](LICENSE)
