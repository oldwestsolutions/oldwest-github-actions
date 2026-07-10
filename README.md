# OldWest GitHub Actions

Reusable GitHub Actions for OldWest repositories.

## Available Actions

| Action | Description |
|--------|-------------|
| [setup-node](actions/setup-node/) | Setup Node.js with OldWest defaults |
| [lint](actions/lint/) | Run ESLint + Prettier checks |
| [test](actions/test/) | Run test suite with coverage |
| [security-scan](actions/security-scan/) | CodeQL + secret scanning |
| [release](actions/release/) | Semantic release with changelog |
| [contributor-recognition](actions/contributor-recognition/) | Label and recognize contributors |
| [reward-queue](actions/reward-queue/) | Queue contribution rewards |
| [issue-triage](actions/issue-triage/) | Auto-label and duplicate detection |
| [docs-publish](actions/docs-publish/) | Publish documentation site |
| [ai-summary](actions/ai-summary/) | AI-powered issue/PR summaries |

## Usage

```yaml
jobs:
  ci:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: oldwest/oldwest-github-actions/setup-node@v1
      - uses: oldwest/oldwest-github-actions/lint@v1
      - uses: oldwest/oldwest-github-actions/test@v1
        with:
          coverage: true
```

## Reward Queue Action

Automatically queues contribution rewards on PR merge:

```yaml
- uses: oldwest/oldwest-github-actions/reward-queue@v1
  if: github.event.pull_request.merged == true
  with:
    api-url: https://api.oldwest.dev
    api-token: ${{ secrets.OLDWEST_API_TOKEN }}
```

## AI Summary Action

Generates issue/PR summaries using oldwest-ai:

```yaml
- uses: oldwest/oldwest-github-actions/ai-summary@v1
  with:
    type: pull_request
    openai-api-key: ${{ secrets.OPENAI_API_KEY }}
```

## Contributing

New actions require:
1. `action.yml` metadata
2. README with usage examples
3. Integration test in `.github/workflows/test-actions.yml`

## Versioning

Actions follow semver tags (`v1`, `v1.2.0`). Major versions receive security updates for 12 months.
