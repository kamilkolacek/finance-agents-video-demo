# Finance agents video demo

Video demos of Kamil Kolacek's open-source finance agents, built with Claude Code.

## Narrated portfolio reel

<a href="media/Finance%20Agents%20Narrated%20Portfolio%20Reel.mp4">Finance Agents Narrated Portfolio Reel.mp4</a> (2 min 5 s, 1080p, narrated, with subtitles and a quiet original music bed)

All eleven agents in one light-mode reel, grouped into order to cash, close and controls, planning, and treasury. Each agent gets about nine seconds: its own screen from its step-by-step video, the cursor clicks the headline figure, and a card shows that figure with the human-approval step. The screens are mock-ups of each repo's synthetic sample data for fictional companies, and every figure is the one that agent's own narrated video shows, taken from a run of its sample. The voice is Kokoro "Michael" (Apache 2.0, open source).

| Area | Agent | Headline in the reel | Repo |
|---|---|---|---|
| Order to cash | Cash application | 99.3% of $6,188,951.06 in deposits ready to apply, posted only after a named person approves | [cash-applications-agent](https://github.com/kamilkolacek/cash-applications-agent) |
| Order to cash | Collections | 13 collection emails drafted and none sent, with $694K of cash at risk | [collections-agent](https://github.com/kamilkolacek/collections-agent) |
| Order to cash | Days Sales Outstanding | DSO up 5.3 days to 74.4, with 3.61 of those days from one customer | [Days-Sales-Outstanding-Agent](https://github.com/kamilkolacek/Days-Sales-Outstanding-Agent) |
| Close and controls | Close System | A $12.4M intercompany gap caught and the fix drafted, with the bank rec at a $0 difference | [close-system](https://github.com/kamilkolacek/close-system) |
| Close and controls | COA mapping | 82 of 88 acquired accounts right on the first pick with the rules alone | [coa-mapping-agent](https://github.com/kamilkolacek/coa-mapping-agent) |
| Close and controls | Sales commission audit | $46,622 paid or drafted above what the plan allows | [sales-commission-agent](https://github.com/kamilkolacek/sales-commission-agent) |
| Planning | Headcount | Engineering five heads over budget, with 77 people against 76 company-wide | [headcount-agent](https://github.com/kamilkolacek/headcount-agent) |
| Planning | SaaS metrics | $90.2K of monthly recurring revenue, up 361% in 24 months, and a retention alert | [saas-metrics-agent](https://github.com/kamilkolacek/saas-metrics-agent) |
| Planning | Software renewals | $161,940 a year in 7 contracts renewing within 30 days | [software-renewal-alert-agent](https://github.com/kamilkolacek/software-renewal-alert-agent) |
| Treasury | Cash forecast | $69.4M ending cash after 13 weeks, with the low point $20.6M above the floor | [cash-forecast-agent](https://github.com/kamilkolacek/cash-forecast-agent) |
| Treasury | Debt covenant monitor | Leverage passes at 3.02x today, and the downside case breaches at 3.46x in June 2027 | [debt-covenant-monitor-agent](https://github.com/kamilkolacek/debt-covenant-monitor-agent) |

## Portfolio reel

<a href="media/Finance%20Agents%20Portfolio%20Reel.mp4">Finance Agents Portfolio Reel.mp4</a> (92 seconds, 1080p, with an original score)

A dark-mode tour of four agents, about 20 seconds each, with every figure taken from each repo's sample run on synthetic data for the fictional Lumina Streaming Co.

| Agent | What the reel shows | Repo |
|---|---|---|
| Debt covenant monitor | A downside breach at Jun 30, 2027 (3.46x against a 3.25x step-down), and each EBITDA add-back checked against the credit agreement | [debt-covenant-monitor-agent](https://github.com/kamilkolacek/debt-covenant-monitor-agent) |
| Sales commission audit | $46,622 of commission paid or drafted above what the plan allows, and each exception request ruled on with the plan section | [sales-commission-agent](https://github.com/kamilkolacek/sales-commission-agent) |
| COA mapping | 88 of 88 acquired accounts mapped right, all 17 number traps caught, and every mapped trial balance tied to its source | [coa-mapping-agent](https://github.com/kamilkolacek/coa-mapping-agent) |
| Days Sales Outstanding | DSO up 5.3 days to 74.4, with 3.61 of those days traced to one customer, and the accounts to act on | [Days-Sales-Outstanding-Agent](https://github.com/kamilkolacek/Days-Sales-Outstanding-Agent) |

The rule behind all four: Python does the math, Claude explains it, and a person approves it.

Kamil Kolacek, Finance Tech Lead · [LinkedIn](https://www.linkedin.com/in/kamil-kolacek) · [GitHub](https://github.com/kamilkolacek)
