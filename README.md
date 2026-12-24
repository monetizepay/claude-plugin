# Monetize.Pay plugin for Claude Code

This repository is the Claude Code marketplace for Monetize.Pay; it is generated, so open changes as issues rather than pull requests.

One install connects Claude Code to the Monetize.Pay MCP server and adds two skills that
carry the same connection check and integration prompts as the sandbox console.

```bash
export MONETIZEPAY_TEST_API_KEY=zp_test_...        # free: sign up at https://monetize.pay; never paste it in chat
claude plugin marketplace add monetizepay/claude-plugin
claude plugin install monetize-pay@monetizepay
```

Set `MONETIZEPAY_MCP_URL` to another server's `/mcp` address to use a different deployment; it
defaults to the hosted sandbox. Restart Claude Code after changing either variable.

In Windows PowerShell, run `setx MONETIZEPAY_TEST_API_KEY zp_test_...` instead of `export`, then open a new window.

Then, in a session:

- `/monetize-pay:connect` checks the connection read-only and reports your platform and
  that `livemode` is false.
- `/monetize-pay:build-payments terminal` (or `keyed`, or `explore`) inspects your app,
  checks the reviewed component library before writing any payment plumbing, wires what fits
  to your routes and models, and proposes a plan you approve before any
  code changes or sandbox payments.

The server's own prompts also appear as `/mcp__plugin_monetize-pay_monetizepay__getting_started`,
`..._integrate_card_present` and `..._integrate_keyed`.

Questions and issues: write to support@monetize.pay.
