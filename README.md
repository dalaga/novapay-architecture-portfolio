# novapay-architecture-portfolio
Architecture review and cost model of a payments platform on AWS, led by directing AI agents (Claude Code): discovered read only, diagram as code, single point of failure found, priced from the AWS Price List.

# NovaPay: AI-Agent-Driven Architecture Review & Cost Model on AWS

**Role:** Cloud Architect

Hands-on engagement based on a real fintech scenario: an architecture review of a payments platform deployed in my own AWS account, led by directing a team of AI agents (Claude Code).

![The platform's architecture, with the single point of failure and the risks in red](novapay.png)

## The problem
The platform had no architecture documentation: no diagram, no recorded decisions, and no idea of the monthly cost. The CTO (the stakeholder in this scenario) needed to understand how it works, what it costs and what could break, explained in one page.

## What I did
* Directed a team of role agents in Claude Code. Each agent is a file in `.claude/agents/`, and the team shares a written memory (`CLAUDE.md`).
* Kept the review strictly read only. A hook in the repository (`.claude/settings.json`) blocks every AWS command that would change something, and I tested it.
* Had the `cloud-architect` agent discover the platform from the account itself (the CloudFormation stack, its resources and the `project=novapay` tags) and draw it as code (Python `diagrams`, real AWS icons, plus a draw.io copy), with the source of every box.
* Had the `cost-analyst` agent build a cost model from the AWS Price List: unit price, usage, monthly total, source.
* Had the `security-architect` agent take a read only look at the legacy server and report what an attacker would see.
* Reviewed every plan before approving it, challenged the conclusions and checked the evidence myself.
* Verified in CloudTrail that the agents' identity made no start, stop, create or delete calls.
* Wrote the findings for the CTO in business terms: one page, every number with its source.

## Results
* **Found an undocumented single point of failure.** One legacy EC2 server is the only thing that pays the merchants every evening at 18:00. It wakes at 17:55 Chicago time and stops itself after about 30 idle minutes. Evidence: the schedule that wakes it, the payout records in the `novapay-payouts` table, and the payout history.
* **Found double payouts.** Two scheduled jobs on that server paid every merchant twice on 7 evenings, a total of $1,334.02 sent out by mistake over 7 days.
* **Flagged 6 risks in red on the diagram**, each with what it would cost the business:

| Risk | What it would cost the business |
|---|---|
| R1 Two jobs pay every merchant twice | $1,334.02 went out by mistake in 7 days |
| R2 The legacy server is a single point of failure | If it fails, no merchant is paid that evening. Not priced: depends on how many merchants wait and what is owed |
| R3 SSH and the admin page open to the internet | Someone could reach the only server that pays merchants. Not priced |
| R4 Receipts bucket reported public | Customer receipts could be read by anyone with a link. Not priced |
| R5 Empty backups bucket, unencrypted disk, no snapshot | Nothing to restore from if the server or disk is lost. Not priced |
| R6 No alarm on the checkout API | Customers fail to pay until someone notices. Not priced |

I only put a dollar figure where the data supported one. Everything else says "not priced" and names what the cost depends on.

* **Cost model:** about **$2.43 a month** in total (from `architecture/PRICES.md`, AWS Price List, US West Oregon). The biggest cost driver is the legacy server and its alarms, about $1.44 of the total (roughly 59%).

| Piece | Per month |
|---|---|
| Legacy server: disk (8 GB) | $0.64 |
| Legacy server: compute (assumed 1 hour a day) | $0.25 |
| Legacy server: public IP | $0.15 |
| Alarms (8 in total, 4 on the legacy server) | $0.80 |
| Secret | $0.405 |
| Serverless pieces (CloudFront, S3, API Gateway, Lambda, DynamoDB, EventBridge) | [about $0.19, check against your PRICES.md] |
| **Total** | **$2.43** |

Server hours and web traffic are assumptions, not measurements, and no free tier or credits are applied.

* **Delivered:** the diagram as code, `PRICES.md` and `ARCHITECTURE.md` ("How NovaPay works", one page for the CTO), versioned on GitHub.

## Evidence
| What it shows | Screenshot |
|---|---|
| The agent's plan and my "go" | ![plan](01-plan-and-go.png) |
| The agents, CLAUDE.md and the read-only hook | ![hook](02-agents-claude-md-hook.png) |
| The hook blocking a change | ![blocked](03-hook-blocks-a-change.png) |
| The price table | ![prices](05-prices.png) |
| The one page for the CTO | ![architecture](06-architecture-md.png) |

## How it works
1. The platform runs in my own AWS account (one CloudFormation stack).
2. The agents get their own limited AWS identity, read only, plus a hook that blocks every change.
3. The `cloud-architect` agent discovers and draws the platform. I review its plan, then approve.
4. The `cost-analyst` agent prices it, the risks go in red, and the one page goes to the CTO.

## What I learned
* AI agents are fast at discovery, but deciding what matters is still the architect's job. I checked the agents' numbers against their sources, and when one cost figure turned out to cover more than the platform, I had it scoped back to NovaPay.
* A guardrail only counts once you test it. When the agent tried to stop the legacy server, the hook blocked the command, and the agent explained what it wanted instead of looking for a way around the rule.
* Leaders need consequences, not ports. "Port 8081 is open" means little to a CTO, so every risk got one sentence about what it would cost the business, and I wrote "not priced" instead of inventing a number.

## Stack
AWS (CloudFormation, CloudFront, S3, API Gateway, Lambda, DynamoDB, EventBridge, CloudWatch, EC2, Price List) · Python `diagrams` · draw.io · Claude Code · AI agents · Git/GitHub

---
David Alaga · https://www.linkedin.com/in/davidalaga/

Built hands-on during the AI Agents Bootcamp (The Cloud Bootcamp).

