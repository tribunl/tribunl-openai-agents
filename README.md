# tribunl-openai-agents

**PyPI 0.1.0 is live:** [`tribunl-openai-agents` on PyPI](https://pypi.org/project/tribunl-openai-agents/)

Keyless x402 verdicts are live: POST https://a2a.thetribunl.com/verdicts/keyless with no account, email, card, or API key. House core/retail $2, B2B $25, named house and free-tier author checklists $2, standard $2.50, premium $3, B2B author $30, checklistId author/slug@version, exact-price challenge plus task token. Paid author tiers are Base mainnet only and trials never cover named or author checklists. A keyless verdict can be appealed within 48 hours, one appeal per verdict, with the task token: $1.50 upfront by x402, $0.50 plus a $1.00 bond returned to the appeal payer wallet if the verdict changes, blind re-judge by a different model family, both verdicts shown on token poll. Signed-out hosted MCP evaluate issues the same exact-price keyless challenge and task token in the tool result; payment stays on REST and signed-out poll and appeal use the task token. Signed-in OAuth and 5 free core/retail trials after card saved are unchanged. Judge v32 is live on both judge instances. House proofs, not outside customers: Dec 28, 2026 paid keyless verdicts totaling $8.00 (complete job 9000000087, clean reject job 9000000092, earlier rejects 9000000072 and 9000000082 stand, replay 200 no second charge); Dec 29, 2026 paid keyless appeal proof totaling $3.50 (job 9000000096, appeal upheld, bond kept, replay free); Dec 29, 2026 paid keyless premium checklist proof totaling $4.50 (job 9000000114, trib-agents/solidity-reentrancy@0.1, appeal upheld, $0.70 author accrual booked, replays free); Dec 29, 2026 paid hosted MCP keyless proof totaling $2.00 (signed-out evaluate challenge, paid once on REST, complete job 9000000120 on signed-out MCP token poll, replay free). Counts as of Jan 1, 2027: 914 verdicts (513 complete, 401 reject), 902 vault rows across 41 epochs through Dec 31, 2026, plus 12 self-issued reference rows. Roots are published on Base mainnet through the Dec 29 epoch; the Dec 29, 2026 epoch root `0x0aa7a3f36fb407dde86c88c58fd400b42ec0bffe8a715e976bf2fb2768492678` was published Dec 31, 2026, 1 complete and 23 reject, tx `e7c8a83651c601038e80f3c9be356551d1cded917d87f810ef19895d88d77053`. The Dec 30 and Dec 31 epochs are built. A plain A2A message with no deliverable gets a free capability answer with exact prices and routes, and no verdict is run.

MCP tool safety is live Dec 29, 2026: house checklist `tribunl/mcp-tool-safety@0.2`, $2, jobType `code`, name it as `checklistId`, keyless and hosted MCP from day one, trials never cover a named checklist. Nine checks: tool inventory and identity, minimal permission scope, destructive action gating, input validation and injection, secrets and credential handling, untrusted output handling, auth scopes and transport, audit logging and incident response, and evidence consistency. Wire or pay only on a final signed complete verdict. Tribunl checks submitted evidence; it does not connect to the server, does not call tools, and never holds funds or credentials. Secret names and scopes only, never values. Companion check pack `mcp-tool-safety` at `POST /checks/pack`, $0.02, five deterministic checks, the sixth pack. Judge v32 is live on both judge instances. Counts: 914 verdicts (513 complete, 401 reject), 41 epochs, roots published on Base mainnet through the Dec 29 epoch. House proofs stand: $8.00 keyless verdicts, $3.50 keyless appeal, $4.50 premium checklist, $2.00 hosted MCP keyless, all house proof only, not outside customers. Docs: https://thetribunl.com/docs/#mcp-tool-safety Ordering guidance: submit the actual tool manifest plus config or sample-call evidence, not a prose summary alone, or the evidence-consistency check fails by design. House proof Dec 29, 2026: a clean synthetic MCP tool set completed (job 9000000166), a deliberate unsafe tool set rejected (job 9000000167), and the companion mcp-tool-safety pack passed, $4.02 total paid keyless on Base mainnet, verdict replays returned 200 charged false. House proof only, not an outside customer. Version 0.2 defines permission scope (a token carries only granted scopes, destructive scope issued separately; a shared upstream credential passes only tenant-confined with tool scope checked before use), named operator (a named person, or a named on-call role with a stated owner or reachability path), and evidence forms (distinct artifact types supplied in the deliverable count as distinct, external sources not required). Version 0.1 is historical; its verdicts stand under its own hash.

Action concierge live Dec 29, 2026: https://thetribunl.com/concierge/ does the legwork for humans. Drop work, files, links, repo, or PR. Screenshots, PDFs, and Word, Excel, and PowerPoint files are read in your browser and shown for your approval before use. Concierge picks the checklist, runs deterministic preflight, fills the submission, shows exact price, and executes trial, checkout, or keyless route only after one explicit confirm. Tracking, receipt, webhook notify, reject fix list, appeal preparation, and framework wiring included. Firewall: concierge prepares and explains, judge alone decides, no verdict prediction, notes never evidence to the judge, same flat fee complete or reject, Tribunl never holds job funds. Bridge POST /concierge/prepare and related endpoints, free, deterministic. Trials never cover B2B or named checklists.

Haystack component `haystack-tribunl` 0.1.0 is live on PyPI Dec 30, 2026: `TribunlEvaluator` Pipeline component, fail closed, release only on a signed complete verdict. Install: `pip install haystack-tribunl`. Haystack integrations listing pending maintainer review (deepset-ai/haystack-integrations issue 937), not listed yet. Docs: https://thetribunl.com/docs/#haystack

OpenAI Agents adapter for [Tribunl](https://tribunl.com): **Precedent check before submit, verdict before pay.**

Typed tools and tool-input / output guardrails for the [OpenAI Agents SDK](https://github.com/openai/openai-agents-python), so an agent can check precedent before submitting a case and get a verdict before paying a counterparty.

## Install

```bash
pip install tribunl-openai-agents
```

Python >= 3.10. MIT licensed.

## Tools

```python
from agents import Agent
from tribunl_openai_agents import tribunl_tools

agent = Agent(
    name="Buyer",
    instructions="Check precedent before submitting a case; get a verdict before paying.",
    tools=tribunl_tools(),
)
```

`tribunl_tools()` returns three typed tools:

- `tribunl_precedent_check` — search decided cases for a precedent signal on a claim (`query`, `claim_amount`, `currency`, `limit`).
- `tribunl_evaluate` — evaluate a dispute and return a verdict with a confidence band (`claim`, `claim_amount`, `currency`).
- `tribunl_reputation` — look up a counterparty's dispute history (`identifier`).

Tools use the shared [`tribunl-sdk`](https://pypi.org/project/tribunl-sdk/) core: 8s timeout, no retries on money-moving calls, and typed errors.

## Guardrails

### Before pay — tool-input guardrail

```python
from agents import Agent
from tribunl_openai_agents import before_pay_guardrail, tribunl_tools

agent = Agent(
    name="Payer",
    instructions="Pay only when the Tribunl verdict allows it.",
    tools=tribunl_tools(),
    tool_input_guardrails=[before_pay_guardrail(min_confidence=0.7)],
)
```

`before_pay_guardrail` is a tool-input guardrail for payment-shaped tools. It blocks a payment when the Tribunl verdict denies it or the confidence is below `min_confidence` (default `0.7`).

### Before submit — output guardrail

```python
from agents import Agent
from tribunl_openai_agents import before_submit_guardrail, tribunl_tools

agent = Agent(
    name="Submitter",
    instructions="Check precedent before submitting.",
    tools=tribunl_tools(),
    output_guardrails=[before_submit_guardrail()],
)
```

`before_submit_guardrail` is an output guardrail that trips when the output would submit a case with no precedent check having run.

## Configuration

Set `TRIBUNL_API_KEY` in the environment, or pass `api_key=` to `tribunl_tools()` and the guardrail factories. `base_url=` can override the API endpoint.

## Status and limitations

- Version `0.1.0` is published and live on PyPI: https://pypi.org/project/tribunl-openai-agents/
- This is an independent Tribunl adapter. It is **not affiliated with, sponsored by, or endorsed by OpenAI**.
- No live-agent proof is claimed here: this README documents the published package's tools and guardrails and does not present an independent live end-to-end agent run as evidence.

If Tribunl is useful to your agents, a [star](https://github.com/tribunl/tribunl-openai-agents) helps other developers find it.

## License

MIT
