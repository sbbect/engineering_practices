# Anthropic: agent tool design, context and evaluations
**SB_Org consulting interpretation | Not an Anthropic internal management handbook**

## Publicly described principles
Anthropic publishes practical engineering work on Claude Code, agent architecture and evaluation methodology. Themes include deliberate task/context boundaries, tools with appropriate affordances, model evaluation, human control and detection of unreliable behavior.

**Sources:** [Anthropic Engineering](https://www.anthropic.com/engineering), [Research on agent evaluations](https://www.anthropic.com/research/demystifying-evals-for-ai-agents).

## How an SB_Org client could adapt the approach
| Need | Proposed mechanism |
|---|---|
| Agent development | Defined workflow, constrained tools, clear success/failure cases |
| SDLC integration | Approved rules, reusable skills, explicit human sign-off |
| Evaluation | Representative scenarios, adversarial failures and evaluation ownership |
| Adoption | Safe tool permissions, staged rollout and incident feedback |
| Talent | Experienced engineers teach tool design, verification and domain reasoning |
| Metrics | Accurate task completion, severe failure rate, cost, human escalations |

## Example
For an internal architecture-review helper, limit the agent to approved public or permissioned documents. Ask it to produce decisions, alternatives and citations; evaluate against a human-reviewed reference set; log omissions and false assertions; prevent unsupervised approvals.

## Anti-patterns
Mistaking polished language for correct engineering, storing confidential material in unapproved contexts, broad tool permissions, assuming benchmark performance transfers to domain workflows, failing to revisit evaluations after model updates.

## Governance rule
Agent autonomy should increase only when evidence of reliability and acceptable risk justifies the expansion.
