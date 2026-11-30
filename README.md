# 3 free prompts for SaaS founders (n8n-ready)

Three production-style prompts you can paste into an n8n workflow, or into any tool that can call a language model. Each one returns JSON, so the next node can use the answer without guessing.

| Prompt | What it does |
| --- | --- |
| Cancellation reason classifier | Turns a free-text cancellation reason into countable data: reason, competitor, missing feature, suggested save action. |
| Changelog to release notes | Turns commit or pull-request titles into customer-facing release notes. |
| Founder daily digest | Turns yesterday's metrics into a five-bullet morning brief that never invents numbers. |

Open [free-3-saas-prompts.md](free-3-saas-prompts.md) for the system prompt, user message template, expected output and a usage tip for each one.

## How to use

1. Put the system prompt in the system field of your model call (Anthropic) or in a system message (OpenAI-style APIs).
2. Put the user message template in the user turn. Parts like `{{ $json.field }}` are n8n expressions: replace them with your own fields.
3. Parse the JSON in a Code node and decide what happens when the answer is missing or malformed.

## Want the full set?

**n8n AI Pack for SaaS Founders** ($34 USDC) adds:

- Signup to AI onboarding email: starts in dry-run mode, nothing is sent until you switch it on
- Churn-risk radar: daily Slack digest with editable scoring rules, sample data included
- Support ticket triage: category, priority, sentiment and a draft reply; it never sends anything to the customer
- A 24-prompt library, a 7-page setup guide and test payloads

[Get the pack](https://payaion.com/m/g8v0EMcTIuwj)

Requires n8n (Cloud or self-hosted) and your own Anthropic or OpenAI-compatible API key. These are templates, not guaranteed results: test with the included sample data before using them on real customers.

## License

The three free prompts in this repository are MIT-licensed (see LICENSE). The paid pack is licensed separately. Not affiliated with n8n, Anthropic, OpenAI or Slack.

## Partners

Want to earn 50% ($17 USDC) on each sale of the paid pack? See [PARTNERS.md](PARTNERS.md).
