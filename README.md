# 5dive Agent Templates

Copy-paste `5dive.yaml` configs for 30 real use cases. Pick one, swap in your Telegram bot tokens, run `5dive up`.

**[Get started at 5dive.com →](https://5dive.com)**

---

## How to use

1. Copy the template for your use case
2. Set the required env vars (see `${...}` placeholders)
3. Run `5dive up -f your-template.5dive.yaml`

Or import a template directly:
```bash
5dive team import <slug> --auth-profile=<your-account>
```

---

## Templates

### Solo & individual

| Template | Slug | Agents |
|----------|------|--------|
| [Solo founder](solo-founder.5dive.yaml) | `solo-founder` | Ops + Research |
| [Personal assistant](personal-assistant.5dive.yaml) | `personal-assistant` | Assistant |
| [Writer studio](writer-studio.5dive.yaml) | `writer-studio` | Researcher + Writer + Publisher |

### Business functions

| Template | Slug | Agents |
|----------|------|--------|
| [Sales team](sales-team.5dive.yaml) | `sales-team` | SDR + AE + Revenue Ops |
| [Support team](support-team.5dive.yaml) | `support-team` | L1 + Escalation + Docs Writer |
| [Recruiting team](recruiting-team.5dive.yaml) | `recruiting-team` | Sourcer + Screener + Coordinator |
| [Legal review](legal-review.5dive.yaml) | `legal-review` | Analyst + Compliance + Redliner |
| [Finance ops](finance-ops.5dive.yaml) | `finance-ops` | Bookkeeper + Analyst + Tax Preparer |
| [HR ops](hr-ops.5dive.yaml) | `hr-ops` | People Ops + Policy Writer + Onboarding |
| [Consulting firm](consulting-firm.5dive.yaml) | `consulting-firm` | EM + Analyst + Deck Builder |

### Content & marketing

| Template | Slug | Agents |
|----------|------|--------|
| [Newsletter](newsletter.5dive.yaml) | `newsletter` | Curator + Writer + Send Operator |
| [Social media](social-media.5dive.yaml) | `social-media` | Strategist + Writer + Scheduler |
| [Podcast studio](podcast-studio.5dive.yaml) | `podcast-studio` | Prep + Show Notes + Clips + Distributor |
| [SEO blog](seo-blog.5dive.yaml) | `seo-blog` | Keyword Strategist + Writer + Editor |

### Research & intelligence

| Template | Slug | Agents |
|----------|------|--------|
| [Competitive intel](competitive-intel.5dive.yaml) | `competitive-intel` | Scanner + Analyst + Brief Writer |
| [VC due diligence](vc-due-diligence.5dive.yaml) | `vc-due-diligence` | Scout + Market Researcher + Memo Writer |
| [Market research](market-research.5dive.yaml) | `market-research` | Survey Designer + Analyst + Report Writer |
| [Academic research](academic-research.5dive.yaml) | `academic-research` | Lit Reviewer + Experimenter + Paper Writer |
| [Grant writing](grant-writing.5dive.yaml) | `grant-writing` | Researcher + Proposal Writer + Reviewer |

### Engineering

| Template | Slug | Agents |
|----------|------|--------|
| [Dev team](dev-team.5dive.yaml) | `dev-team` | Tech Lead + Backend + Frontend + QA |
| [DevOps ops](devops-ops.5dive.yaml) | `devops-ops` | Infra + Monitoring + Incident Response |
| [Security audit](security-audit.5dive.yaml) | `security-audit` | Scanner + Reviewer + Report Writer |
| [Code review](code-review.5dive.yaml) | `code-review` | Reviewer + Fixer + Docs Updater |

### Specialised

| Template | Slug | Agents |
|----------|------|--------|
| [Ecommerce](ecommerce.5dive.yaml) | `ecommerce` | Product + Customer Ops + Marketing |
| [Community manager](community-manager.5dive.yaml) | `community-manager` | Moderator + Engagement + Events |
| [Book writing](book-writing.5dive.yaml) | `book-writing` | Researcher + Writer + Editor + Formatter |
| [Product team](product-team.5dive.yaml) | `product-team` | PM + UX Researcher + Spec Writer |
| [Data analysis](data-analysis.5dive.yaml) | `data-analysis` | Data Engineer + Analyst + Insight Reporter |
| [Event planning](event-planning.5dive.yaml) | `event-planning` | Logistics + Content + Promotion |
| [Real estate](real-estate.5dive.yaml) | `real-estate` | Scout + Analyst + Client Comms |

---

## Required env vars

Every template that uses Telegram needs bot tokens per agent. Before running:

```bash
export TEAM_AUTH_PROFILE=your-claude-account
export OPS_TG_TOKEN=your-bot-token   # one per agent
# etc.
```

Templates without `channels: telegram` skip the token requirement — just set `TEAM_AUTH_PROFILE`.

Full docs: [5dive.com/docs](https://5dive.com/docs)

---

## Contributing

Open a PR. Each template must:
- Use env var placeholders for all tokens and credentials
- Include a `goals:` field per agent
- Have a `reports_to:` chain (no orphan agents except the top of the org)
- Pass `5dive up --dry-run -f <file>` without errors

---

*Built by [5dive](https://5dive.com) — the zero-install multi-agent platform.*
