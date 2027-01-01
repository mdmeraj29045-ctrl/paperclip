# Del's Research Companies

Del's Research Companies is an on-demand research organization led by **Claude**, Chief Executive Officer. Specialists receive scoped briefs, produce evidence-backed outputs, and report back to Claude.

## Workflow

The company uses an on-demand hub-and-spoke workflow:

1. Claude triages a research request and identifies the required specialist work.
2. The Market Researcher defines the market, customer, and demand evidence.
3. The Competitive Analyst maps the competitor landscape and differentiators.
4. The Financial Analyst assesses valuation signals, financial health, and key risks.
5. The Research Writer synthesizes the specialist findings into a concise, sourced report.

Each specialist can be summoned directly for an appropriate on-demand task. Claude remains accountable for assignment, prioritization, and final synthesis.

## Organization

| Agent | Title | Reports to | Skills |
| --- | --- | --- | --- |
| Claude | Chief Executive Officer | None | `paperclip` |
| Market Researcher | Market Research Specialist | Claude | `research`, `company-research` |
| Competitive Analyst | Competitive Intelligence Analyst | Claude | `research`, `competitive-analysis` |
| Financial Analyst | Financial Research Analyst | Claude | `research`, `financial-analysis` |
| Research Writer | Research Report Writer | Claude | `research-writing`, `synthesis` |

## Getting Started

Preview the package:

```bash
paperclipai company import ./companies/dels-research-companies \
  --include company,agents,projects,issues,tasks,skills \
  --target new \
  --new-company-name "Del's Research Companies" \
  --dry-run
```

Import it:

```bash
paperclipai company import ./companies/dels-research-companies \
  --include company,agents,projects,issues,tasks,skills \
  --target new \
  --new-company-name "Del's Research Companies" \
  --yes
```

This package follows the [Agent Companies specification](https://agentcompanies.io/specification) and is intended for [Paperclip](https://github.com/paperclipai/paperclip).
