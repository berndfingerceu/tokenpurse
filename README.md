# tokenpurse

Quick token/cost estimates for prompt budgeting

## Usage

```bash
python cost.py prompt.txt --model gpt-4o-mini --expect-out 500
```

## Features

- Heuristic token estimate (~4 chars/token)
- Reports input/output tokens and USD estimate
- Zero dependencies
- Per-model pricing table in JSON

## Getting started

```bash
# stdlib only
```

## Project structure

```text
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   └── bug_report.md
│   ├── dependabot.yml
│   └── pull_request_template.md
├── docs/
│   ├── development.md
│   └── roadmap.md
├── examples/
│   └── quickstart.md
├── .editorconfig
├── .gitignore
├── CHANGELOG.md
├── CODE_OF_CONDUCT.md
├── SECURITY.md
├── cost.py
└── pricing.json
```

## Development

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python -m pytest -q
```

## License

MIT - see [LICENSE](LICENSE).
