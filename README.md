# Youssef Ben Mahmoud

**AI architect and former CTO. I make LLM systems that companies operate in production.**

I operate [SFAX.io](https://sfax.io), a small applied AI practice. Most of my work starts with one question: "Can AI help here?" It ends with a system that a team uses each day.

[sfax.io](https://sfax.io) · [LinkedIn](https://www.linkedin.com/in/youssbm) · [Substack](https://youssefbm.substack.com) · [Medium](https://youssbm.medium.com)

---

## Latest project: Hammerlane

[![Hammerlane: pixel-art trucks on a night road. A scanner gives each truck a crash risk.](https://raw.githubusercontent.com/youssbm/hammerlane/main/docs/assets/banner.gif)](https://github.com/youssbm/hammerlane)

**Which trucking carriers will crash next year?** It is difficult to insure commercial trucking. Much of the carrier risk data comes from closed, paid software. [Hammerlane](https://github.com/youssbm/hammerlane) is my open benchmark for this question. It compares the LimiX-2 tabular foundation model with XGBoost, LightGBM and logistic regression. It uses public US federal data for 34,212 carriers.

Large fleets have more crashes. Thus fleet size alone gets an AUC of 0.763. An AUC of 0.5 is equal to chance. A good model must know more than the fleet size.

| Model | Training carriers | AUC, same year | AUC, one year later |
|---|---|---:|---:|
| **LimiX-2** | 5,000 | **0.806** | **0.802** |
| XGBoost | 5,000 | 0.798 | 0.796 |
| XGBoost | all (29k to 34k) | 0.807 | 0.803 |
| Fleet size only | all (29k to 34k) | 0.763 | 0.767 |

With the same 5,000 rows, LimiX-2 has a higher score than each classic model. With approximately six times more rows, boosted trees get an equal score. On a CPU, LimiX-2 takes approximately 18 minutes. XGBoost takes one second.

The models predict crashes, not insurance losses. The repository has the data, the code and all results. Thus you can examine each number. **[Run it on your computer](https://github.com/youssbm/hammerlane#quick-start)**, or [tell me which model to test next](https://github.com/youssbm/hammerlane/issues).

---

### Writing

I write about enterprise AI agents, AI costs and evaluation on [Substack](https://youssefbm.substack.com). New here? Read the [Start Here guide](https://youssefbm.substack.com/p/start-here). My newest post is [OpenCode Crew: Claude Plans, DeepSeek Does the Work](https://youssefbm.substack.com/p/opencode-crew-claude-plans-deepseek).

### My work

**Agents.** I make multi-agent systems with MCP and A2A. The model is usually not the most difficult part. The difficult parts are tool permissions, memory limits and the time for human approval.

**Retrieval.** I make search systems for company data. They use embeddings, text chunks and vector stores. Each answer shows its sources.

**Evaluations.** I compare the accuracy, response time and cost of Claude, GPT, Gemini and DeepSeek. Thus you select a model from data, not from an opinion.

**Governance.** I set controls for identity, access, audit records and cost limits. I change SOC 2 and ISO requirements into tasks that engineers can do.

### Results of my work

- At a $50M AUM hedge fund, I decreased analyst research time by 60%. The system reads earnings reports, macro data and news. Then it writes draft investment memos.
- At a hospitality company with a EUR 4M seed round, I removed $50k of manual errors each week. Payout checks, invoices and disputes are now automatic.
- At Netarage, financing reached EUR 600k each month. It used an open banking system for cash-flow analysis and underwriting.

### Where I worked

- Founder and AI Architect, [SFAX.io](https://sfax.io), 2025 to the present
- CTO, Impactfull Partners, a $50M AUM hedge fund, 2023 to 2025
- Tech Lead, SOUS, 2024 to 2025
- Co-Founder and CTO, Netarage, 2022 to 2023
- Entrepreneur in Residence, Antler, EF and Startupbootcamp, 2019 to 2022

### Code

- **[Hammerlane](https://github.com/youssbm/hammerlane)** An open benchmark for the crash risk of trucking carriers. It compares the LimiX-2 tabular foundation model with classic machine learning on public US federal data. Python.
- **[OpenCashFlow](https://github.com/youssbm/opencashflow)** An open-source tool for small business credit risk. It changes open-banking transactions into 151 features. Then it gives the probability of default and the reasons. LimiX-2 is the primary tabular foundation model. Python.
- **[agent-dream](https://github.com/youssbm/agent-dream)** An MCP server for the memory of coding agents. It reads past sessions. Then it examines and organizes the memory. TypeScript.
- **[opencode-crew](https://github.com/youssbm/opencode-crew)** An MCP server that lets Claude plan and review work while OpenCode sub-agents do it. Any OpenCode model can run the tasks, such as DeepSeek V4.1 Flash. It has durable background tasks and a heartbeat watcher. MIT licence. TypeScript.
- **[opencode-goal-plugin](https://github.com/youssbm/opencode-goal-plugin)** A plugin that gives AI coding agents a long-term goal mode. It has `/goal` commands, saved objectives, proof of completion and a terminal status display. TypeScript.

<!-- Hidden projects
- **[Zero-Knowledge-Proofs-MVP-API](https://github.com/youssbm/Zero-Knowledge-Proofs-MVP-API)** A software kit for zero-knowledge proofs. Developers who are not cryptographers can use it. Python.
- **[Multi-Object-Tracking](https://github.com/youssbm/Multi-Object-Tracking)** A face tracker. It finds the target again after an object hides it. Python.
- **[Multi-scale finite elements for homogenization](https://github.com/youssbm/A-SHORT-AND-VARSATILE-FINITE-ELEMENT-MULTI-SCALE-CODE-FOR-HOMOGENIZATION-PROBLEMS)** My M.S. work at ENSTA Paris. MATLAB.
-->

### Publications

I wrote the **State of LLM-Based AI Agents 2025-2026** report. It shows how companies select, evaluate and control production agents. I am a LinkedIn Top AI Voice with more than 20k followers. I have an M.S. in AI and Applied Mathematics from ENSTA Paris. I studied there with a French government scholarship.

---

<sub>I am available for CTO, Head of AI and Principal AI Engineer positions in Paris or London.</sub>
