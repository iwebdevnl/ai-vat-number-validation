# AI VAT Number Validation

Verify EU VAT numbers from your AI assistant, with a consultation number as evidence.

This plugin connects to the hosted MCP server at `https://mcp-vat.iwebdevelopment.com`. On first
use your client asks for authorization and sends you to a sign-up form: your email address and
the VAT number of your own organization. You get a sign-in link by email.

One tool, read-only:

| Tool | What it does |
| --- | --- |
| `company_verify_vat` | Checks a VAT number via VIES and cross-checks the name and address you supply |

And two commands: `/vat-check` and `/vat-evidence`.

## Install

```
/plugin marketplace add iwebdevnl/ai-vat-number-validation
/plugin install ai-vat-number-validation@iwebdevnl-vat-number-validation
```

Then sign in with `/mcp`.

## Example questions

- "Is VAT number NL123456789B01 valid?"
- "Verify this customer's VAT number and check the name and address against VIES."
- "Give me the consultation number as evidence that I verified this VAT number today."

## What the plugin runs and sends

The plugin runs nothing on your machine: no scripts, no hooks. It connects to one host,
`mcp-vat.iwebdevelopment.com`, and sends the VAT number and the name and address you supply. It
reads no files, environment variables or credentials from your machine. How we handle data is
described in the [privacy policy](https://www.iwebdevelopment.com/privacybeleid).

## More

Allowances, privacy and the per-client guides are in the
[main README](https://github.com/iwebdevnl/ai-vat-number-validation). Product questions:
<support@iwebdevelopment.com>.

MIT licensed. VIES is a service of the European Commission. This plugin is built by
iWebDevelopment and is not affiliated with or endorsed by the European Commission.
