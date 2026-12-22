![Willidrop order automation: Airtable to n8n to Llama 3.2 or JavaScript to Gmail](docs/banner.png)

# Willidrop order automation

An n8n workflow that finds confirmed transport orders in Airtable, emails each carrier a confirmation, and records the result so no order is picked up again by a later run.

I built it as a test project. It writes the email in two ways, so the approaches can be compared: with a **local language model** and with a **plain JavaScript template**.

## The workflow

```mermaid
flowchart TB
    A[Manual trigger] --> B[(Airtable<br/>confirmed and not sent)]
    B --> C[Mark as 'sending']
    C --> D[JavaScript template]
    C --> E[AI Agent<br/>Llama 3.2 on Ollama]
    D --> F[Gmail] --> G[(Mark as 'sent')]
    E --> H[Gmail] --> I[(Mark as 'sent')]
    E -. on error .-> J[(Reset to 'not sent')]
```

1. **Find orders.** An Airtable filter returns orders that are `Confirmed` and whose confirmation email is `not sent`.
2. **Claim them.** Each order is set to `sending` before any email is written.
3. **Write the email.** Either branch turns carrier, route and price into a formatted HTML message.
4. **Send and record.** Gmail delivers it and the order becomes `sent`. If the AI model fails, orders still at `sending` go back to `not sent` for the next run.

## The email

Output of the JavaScript branch, with example data:

<img src="docs/email-preview.png" alt="Transport order confirmation email with a table showing route, price and status" width="620">

## Two ways to write it

| | JavaScript template | AI Agent |
|---|---|---|
| Result | Same layout every time | Wording varies between runs |
| Needs | Nothing extra | Ollama running Llama 3.2 |
| Failure handling | Workflow stops | Order is reset and can be retried |
| Order data | Goes only to Airtable and Gmail | Same, because the model runs locally |

Gemini and GPT-3.5 Turbo nodes are also in the file, not connected, as alternatives to the local model.

## Try it

You need n8n, an Airtable base, a Gmail account and, for the AI branch, [Ollama](https://ollama.com) with `ollama pull llama3.2`.

1. In n8n, import [`workflow/order-confirmation.json`](workflow/order-confirmation.json).
2. Create an Airtable table with the fields below, and select it in every Airtable node.
3. Add your own Airtable, Gmail and Ollama credentials. None are included in the file.
4. **Disconnect one of the two branches.** Both are connected in the export, so each order would otherwise get two emails.
5. Put your own address in `contact email` and run the workflow.

| Airtable field | Type | Values |
|---|---|---|
| `carrier name`, `route`, `price`, `contact email` | Text | |
| `Status` | Single select | `Todo`, `In progress`, `Done`, `Confirmed`, `Pending` |
| `confirmation email` | Single select | `not sent`, `sending`, `sent` |

## Possible next steps

- Start on a schedule or an Airtable change instead of by hand
- Add the same error handling to the JavaScript branch
- Check the model's HTML before sending it

---

Built by [Salim Gdoura](https://github.com/salim202)
