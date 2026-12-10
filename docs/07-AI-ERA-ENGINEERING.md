# Industry-standard engineering in the AI era
No single standard covers hiring, management, software delivery, architecture and agent governance. Combine frameworks for their intended use.

| Dimension | Relevant framework/lens | How to use responsibly |
|---|---|---|
| Skill and competence | SFIA | Evidence-backed skills and role-level expectations; map to local job families |
| Software delivery | DORA | System-level lead time, deployment frequency, change failures, recovery and rework |
| Developer experience | SPACE | Balance delivery with satisfaction, collaboration and wellbeing |
| Reliability | SRE principles / service objectives | Production health, risk budgets, accountable incident response |
| Secure development | NIST SSDF, OWASP | Secure SDLC, supply-chain controls, code and dependency risks |
| AI risk | NIST AI RMF | Define AI context, map risks, measure and manage them |
| Agent applications | OWASP LLM/agent guidance | Prompt-injection, tool misuse, sensitive-data exposure and excessive agency |
| Large-scale coordination | Lean flow / selected Agile practices | Preserve feedback and adaptability, avoid cargo-cult ceremonies |

## AI-assisted SDLC lifecycle
**Frame** customer outcome and failure consequences. **Specify** executable acceptance tests, architecture constraints and authorized data/tools. **Design** solution and operational economics. **Build** with people and agents. **Verify** security, correctness, evaluation cases and human approval. **Operate** with telemetry and incident learning. Feed production evidence back into **Frame**.

## Metrics
- Lead time and deployment frequency: how effectively changes reach production.
- Change failure and recovery: operational stability.
- Escaped defects and user-visible outcomes: delivered quality.
- Evaluation pass rate, false positives, serious unsafe completions, human override rate: agent trustworthiness.
- Developer satisfaction, friction and adoption: human effectiveness.
- Unit economics, cost per resolved task, reusable IP and customer value: business sustainability.

**Do not** rank engineers by number of lines written, PR counts or story points. Treat DORA as an eligible team's system performance measure, not an individual personnel score.

## Controls
Use approved AI tools, clear data-handling rules, minimum necessary tool permissions, separation of duties, cost ceilings, protected secrets and human approval for irreversible or sensitive actions. Record material AI model/tool changes and re-evaluate risk when moving to a new vendor or autonomous mode.

## Source references
- [DORA](https://dora.dev/)
- [SFIA](https://sfia-online.org/)
- [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework)
- [NIST SSDF](https://csrc.nist.gov/Projects/ssdf)
- [OWASP](https://owasp.org/)
- [SPACE framework paper](https://queue.acm.org/detail.cfm?id=3454124)
