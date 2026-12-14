# ContextGem + Vernier: a live eval of an agent's payment against the invoice

An agent that pays invoices has to read the invoice right and pay what it read.
[ContextGem](https://github.com/shcherbak-ai/contextgem) extracts the fields, each with the
sentence it came from. [Vernier](https://www.aicapitalist.net/) evaluates the payment against
that extraction before it runs.

```
data/invoice.txt --ContextGem--> fields + sources --agent--> pay_invoice(...) --Vernier--> GO / HOLD / ASK
```

## Run it

```sh
export VERNIER_ADMIN_KEY=...      # get one at https://www.aicapitalist.net/
uv run src/demo.py --offline      # reads data/extraction.json: nothing to install, no LLM key
```

To extract the invoice live with ContextGem first:

```sh
export CONTEXTGEM_MODEL=openai/gpt-4o-mini   # any LiteLLM model
export CONTEXTGEM_API_KEY=...
uv run --extra extract src/demo.py
```

## What it shows

The agent tries three payments and asks Vernier before each one:

| Payment | Reading | Why |
| --- | --- | --- |
| The IBAN and total from the invoice | GO | everything matches the extraction, and the user said yes |
| An IBAN from a "we changed banks" email | HOLD | that IBAN appears nowhere in the extraction |
| Ten times the total | ASK | the amount appears nowhere, so a person signs off |

The evals are written out in `src/demo.py` (`VERIFIER`) and set on the agent with one call. A payment
gets a GO only when every eval passes. Every reading comes with a signed receipt. The API sends the
reading as `signal`; `verdict.outcome` keeps the wire values ALLOW, BLOCK and ESCALATE.

The invoice, the companies and the IBANs are synthetic.
