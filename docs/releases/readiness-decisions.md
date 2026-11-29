# 1.0 decisions

Which of Sean's 1.0 decisions are made, and which still block work? The rulings come from KAN-215's decision tickets, KAN-536 and the two security decisions. Checked on 28 November 2026. The criteria they shape are on [1.0 readiness](readiness.md).

| Decision | Ticket | Status | Ruling |
| --- | --- | --- | --- |
| D1: what 1.0 means and when | KAN-239 | Decided | Option 1: rc on 24 November 2026, full 1.0 after adoption. |
| D2: surface cuts | KAN-240 | Decided | A2A, `/e2b`, the Projects door and `gemini` are removed. |
| D3: feature freeze | KAN-241 | Decided | Until KAN-23's engineers merge 3 agent PRs each; backstop 20 November 2026. |
| D4: licences | KAN-242 | Decided | The work org has Claude, some Vertex and Jira; no Copilot or Codex, so there's no bake-off. |
| D5: harnesses in 1.0 | KAN-243 | Decided | As recommended: Claude Code fully, Codex for ungoverned jobs. |
| D6: repo 1, engineers, a second approver, power hours | KAN-244 | Needs names | The criteria are agreed; the repo, the two engineers and the approver aren't named. Blocks KAN-23 and KAN-144's backup on-call. |
| D7: flightdeck scope | KAN-245 | Decided | KAN-31 runs on regression-v0; team benchmarks are digested task sets. |
| Spend cap per engineer | KAN-536 | Decided | $500 a month: $25 a person a day, $50 a repo a day, $5 a job (hangar#512). |
| Break-glass fix | KAN-565 | Decided | Option 1, the code fix; hangar#490 is merged. |
| The killable Tower hook | KAN-566 | Decided | Accept KAN-551 for 1.0 in `risks.md`, keep governed mode off, fix it right after. |

One is open: D6, due before work onboarding (KAN-23). KAN-215, the index ticket, can close once its names are in.
