# PDPA Outreach Check

Preventive PDPA review of outreach contact data: origin, notice, opt-out, retention, and vendors, with a risk checklist.

## What it does

Malaysian teams run outreach on contact data they inherited, scraped, bought, or never
cleaned. The result is avoidable risk: contacts who never agreed, notices nobody read, and
data no one can account for. A **preventive review**, it asks where the data came from, what
was promised, what notice and opt-out exist, and which vendors touch it. The output is a risk
checklist and questions for a professional, not a verdict.

## When to use

**Use when:**
- Planning an email, WhatsApp, SMS, or call campaign to a list.
- Checking where an existing list came from and whether it can be used.
- Reviewing consent, notice, opt-out, and retention before a send.

**Do not use when:**
- A breach has happened or is suspected. Use `pdpa-breach-response`.
- The question is one specific overseas transfer. Use `cross-border-transfer-check`.
- The task is reviewing a vendor contract. Use `processor-agreement-checklist`.

Trigger phrases: "can we use this list", "is our WhatsApp blast okay", "check our PDPA
consent", "we bought a contact list".

## Works with

Claude Code, OpenAI Codex, OpenCode, and any Agent Skills-compatible tool.

## Install

This is a text-only Agent Skill. It needs no API keys, scripts, or services.

| Tool | User-level install | Project-level install |
|---|---|---|
| Claude Code | `~/.claude/skills/pdpa-outreach-check` | `.claude/skills/pdpa-outreach-check` |
| OpenAI Codex | `~/.agents/skills/pdpa-outreach-check` | `.agents/skills/pdpa-outreach-check` |
| OpenCode | `~/.config/opencode/skills/pdpa-outreach-check` | `.opencode/skills/pdpa-outreach-check` |
| Other Agent Skills tools | your tool's skills directory | your project's skills directory |

### Claude Code

```bash
git clone https://github.com/Kohimedia/pdpa-outreach-check.git ~/.claude/skills/pdpa-outreach-check
```

### OpenAI Codex

```bash
git clone https://github.com/Kohimedia/pdpa-outreach-check.git ~/.agents/skills/pdpa-outreach-check
```

Older Codex builds read `~/.codex/skills/pdpa-outreach-check` instead. If Codex does not
detect the skill, enable skills in `~/.codex/config.toml`:

```toml
[features]
skills = true
```

### OpenCode

```bash
git clone https://github.com/Kohimedia/pdpa-outreach-check.git ~/.config/opencode/skills/pdpa-outreach-check
```

### Other agents

Place this folder wherever your agent loads `SKILL.md` files. The skill is
model-agnostic and follows the Agent Skills standard.

## Example

Labelled sections: Review Summary; Data Source and Notice; Risk Checklist (Area, Status, Reason,
Action before send); Vendor and Transfer Flags; Questions for a Qualified Professional;
Disclaimer and Source Date; Escalation.

```
Not legal advice. This is an advisory risk checklist, not a legal opinion.
It does not decide lawful basis and does not certify compliance.
Prepared on 2026-12-06. Official pages change and may block automated checks; a human must verify the current requirement and effective date before acting.
Official source: https://www.pdp.gov.my
```

Worked example (fictional): Suria Ops Sdn Bhd, a Subang Jaya software house, mails operations
managers from a list mixing a purchased directory with event sign-ups. The checklist marks the
purchased portion high risk, notice unclear, opt-out untested, and one vendor outside Malaysia
(flagged for cross-border transfer). It recommends pausing that segment and gives questions for
a lawyer. No threshold or verdict.

## What's inside

- `SKILL.md` — the skill instructions.
- `references/sources.md` — sources used, with dates.
- `examples/example-output.md` — a worked example.
- `evals/cases.yaml` — 10 evaluation cases.

## Evaluation

This skill ships with 10 cases: 6 normal, 2 edge, 2 adversarial. See
`evals/README.md` and `evals/results/summary.md`.

Status: passed 10/10 cases (mean score 94.2) on 2026-12-06.

## Regional notes

Malaysia-first: the Personal Data Protection Act and the Personal Data Protection Department
guidance are the reference, at https://www.pdp.gov.my. This skill does not quote thresholds,
deadlines, or penalties; it states obligations generally and sends the user to the official
page. Every output keeps the "Not legal advice" block, the source date, the official URL,
questions for a professional, and an escalation rule. It never tells a user they are compliant
or non-compliant.

**Data-handling note:** do not accept client personal data in the prompt. Ask for categories
and ranges, not named individuals, and redact names, emails, phone numbers, IC numbers, and
addresses before sharing a document.

**Portability notes (SEA):** privacy statutes and regulators change by country. The checklist
travels; the official source and notification rules do not.

## License

MIT. Maintained by Kohi Media (Kohimedia on GitHub).
