# tribunl-openai-agents

**PyPI 0.1.0 is live:** [`tribunl-openai-agents` on PyPI](https://pypi.org/project/tribunl-openai-agents/)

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

## License

MIT
