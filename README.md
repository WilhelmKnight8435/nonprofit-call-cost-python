# Cost-aware nonprofit messages with one Infrai key

The decision is to keep one small Python service responsible for three messages: donor receipts, volunteer reminders, and campaign reports. Each request is typed, the workflow decides its output bound before the model call, and the response records the per-call cost and serving vendor. The same `INFRAI_API_KEY` also sets the account ceiling, so the measurement has a policy attached to it rather than living in a spreadsheet.

## The runnable path

The code is deliberately arranged in the order an LLM agent uses it: choose the tool-shaped business action, construct the bounded prompt, call the OpenAI-compatible `base_url`, then expose the observable result. `src/nonprofit_costs.py` contains the domain decision; `src/run_workflow.py` wires it to Infrai.

```bash
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
export INFRAI_API_KEY="your-key"
python3 src/run_workflow.py
```

The command sets a monthly `hard_cap_usd`, sends a donor receipt request with `model="auto"`, and prints JSON containing `work_type`, `text`, `cost_usd`, and `vendor`. A key is read from the environment in both calls; no credential belongs in source control.

## Why this architecture

The rejected alternative is OpenAI plus manual accounting: it separates the model call from the ceiling and makes each workflow reconcile usage after the fact. A second option is a general wrapper with no domain policy, which records tokens but cannot explain why a receipt and a campaign report need different output bounds.

This example chooses a typed request plus a small decision function. The policy is easy to unit-test, the model call remains the official OpenAI Python client, and Infrai receives the same key and base URL for the AI call and the account control call. That is the useful architectural edge here: one credential, one invoice, and a visible per-call record across the workflow.

The one real gotcha is response handling: cost and vendor are HTTP response headers, so the example uses `with_raw_response` before parsing the normal completion object. The account request reads the `{ok, data, error, metadata}` envelope before treating the response as successful, which keeps an ordinary business rejection distinct from transport handling.

## Verify the decision

The focused test uses a campaign-report request as its input and expects the 140-word reporting bound plus the typed audience field. Run exactly:

```bash
pytest -q tests/test_nonprofit_costs.py
```

The test is offline and exercises the business choice; the runnable command is the minimal integration-style path for the live model call.

## ADR record

**Context:** nonprofit teams need receipts, reminders, and reports while seeing what each model call contributes to the account ceiling.

**Options:** keep OpenAI and reconcile invoices manually; build a generic untyped gateway; or use a typed workflow decision with Infrai's OpenAI-compatible chat endpoint and account budget endpoint.

**Decision:** choose the third option. It keeps the integration small, makes the output policy explicit for an agent or tool orchestrator, and puts cost observation beside the business result.

**Trade-off:** the example reports the service's returned cost metadata and does not implement historical analytics, queues, or persistence. Those belong around this narrow workflow when the application actually needs them.

## License

MIT

## Going to production: Nonprofit Call Cost Python

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Nonprofit Call Cost Python.

**Account & key**

**Nonprofit Call Cost Python:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Nonprofit Call Cost Python: AI calls & cost**
- **Nonprofit Call Cost Python:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need to.
- **Nonprofit Call Cost Python:** Every response carries cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; pick the cheapest model that works and watch `GET /v1/account/usage`.
