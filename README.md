# Youssef Ben Mahmoud

**AI architect and former CTO. I build LLM systems that companies actually run.**

I run [SFAX.io](https://sfax.io), a small applied AI practice. Most of my work is getting an AI idea from "would this help?" to something in production that a team trusts enough to use daily.

[sfax.io](https://sfax.io) · [LinkedIn](https://www.linkedin.com/in/youssbm) · [Writing](https://youssbm.medium.com)

---

## Latest build: Hammerlane

[![Hammerlane: pixel-art trucks on a night road pass under a scanner that rates each one's crash risk](https://raw.githubusercontent.com/youssbm/hammerlane/main/docs/assets/banner.gif)](https://github.com/youssbm/hammerlane)

**Which trucking carriers will crash next year?** Commercial trucking is hard to insure, and much of the carrier risk data sits inside closed, paid software. [Hammerlane](https://github.com/youssbm/hammerlane) is my open benchmark on that question: the LimiX-2 tabular foundation model against XGBoost, LightGBM and logistic regression, on public US federal data for 34,212 carriers.

The catch is that bigger fleets crash more, so fleet size alone already scores 0.763 AUC (0.5 is a coin flip). A model has to show it knows something beyond that.

| Model | Training carriers | AUC, same year | AUC, one year later |
|---|---|---:|---:|
| **LimiX-2** | 5,000 | **0.806** | **0.802** |
| XGBoost | 5,000 | 0.798 | 0.796 |
| XGBoost | all (29k to 34k) | 0.807 | 0.803 |
| Fleet size only | all (29k to 34k) | 0.763 | 0.767 |

On the same 5,000 rows, the foundation model edges out every classic model I tried. Give boosted trees about six times the data and they draw level. And LimiX-2 took about 18 minutes on a CPU for a job XGBoost does in a second.

It predicts crashes, not insurance losses. The data, the code and the full results are in the repo, so you can check all of it: **[run it yourself](https://github.com/youssbm/hammerlane#quick-start)**, or [tell me which model to test next](https://github.com/youssbm/hammerlane/issues).

---

### What I do

**Agents.** Multi-agent systems on MCP and A2A. The hard part is rarely the model. It is tool permissions, memory scope, and knowing when a human should approve the next step.

**Retrieval.** Search over company data: embeddings, chunking, vector stores, and answers that cite where they came from.

**Evals.** Benchmarks that compare accuracy, latency and cost across Claude, GPT, Gemini and DeepSeek, so picking a model is a decision and not a hunch.

**Governance.** Identity, access control, audit trails, cost caps. I turn SOC 2 and ISO requirements into things engineers can actually implement.

### Things I have shipped

- Cut analyst research time by 60% at a $50M AUM hedge fund. The pipeline reads earnings filings, macro feeds and news, then drafts investment memos.
- Removed $50k a week of manual processing errors at a EUR 4M-seed hospitality company: payout reconciliation, invoicing, disputes, all automated.
- Reached EUR 600k a month in financing volume at Netarage, on an open banking pipeline for cash-flow analysis and underwriting.

### Where I have worked

- Founder and AI Architect, [SFAX.io](https://sfax.io), 2025 to now
- CTO, Impactfull Partners, a $50M AUM hedge fund, 2023 to 2025
- Tech Lead, SOUS, 2024 to 2025
- Co-Founder and CTO, Netarage, 2022 to 2023
- Entrepreneur in Residence, Antler, EF and Startupbootcamp, 2019 to 2022

### Code

- **[OpenCashFlow](https://github.com/youssbm/opencashflow)** Open-source cash-flow underwriting for SME credit risk. It turns open-banking transactions into 151 features, probability-of-default scores and explanations, with LimiX-2 as the primary tabular foundation model. Python.
- **[agent-dream](https://github.com/youssbm/agent-dream)** An MCP server that verifies and organizes durable memory for coding agents using their past sessions. TypeScript.
- **[opencode-goal-plugin](https://github.com/youssbm/opencode-goal-plugin)** Long-running goal mode for AI coding agents: `/goal` commands, persistent objectives, completion evidence, a TUI indicator. TypeScript.
- **[Zero-Knowledge-Proofs-MVP-API](https://github.com/youssbm/Zero-Knowledge-Proofs-MVP-API)** An SDK that makes zero-knowledge assertions usable by developers who are not cryptographers. Python.
- **[Multi-Object-Tracking](https://github.com/youssbm/Multi-Object-Tracking)** Face tracking that re-locks the target after occlusion. Python.
- **[Multi-scale finite elements for homogenization](https://github.com/youssbm/A-SHORT-AND-VARSATILE-FINITE-ELEMENT-MULTI-SCALE-CODE-FOR-HOMOGENIZATION-PROBLEMS)** My M.S. work at ENSTA Paris. MATLAB.

### Writing

I wrote the **State of LLM-Based AI Agents 2025-2026** report on how enterprises adopt, evaluate and govern production agents. LinkedIn Top AI Voice, 20k+ followers. M.S. in AI and Applied Mathematics at ENSTA Paris, on a French government scholarship.

---

<sub>Open to CTO, Head of AI and Principal AI Engineer roles in Paris or London.</sub>
