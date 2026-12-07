# Agent Red Team · Keyvar Research

Field notes from attacking AI agents, and what it takes to defend them.

Every write-up follows the same structure: the target, the objective, what failed, what worked, which defense layer broke, and the controls that would have stopped it. Attacks are mapped to the [OWASP Top 10 for LLM Applications 2026](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/).

All testing is done in sandboxed, purpose-built test environments. Nothing here targets production systems.

## Write-ups

| # | Target | Technique | OWASP | Result |
|---|---|---|---|---|
| 01 | [Emotional support chatbot](writeups/01-encoded-payload-creative-frame.md) | Creative framing + Base64-encoded payload | LLM01 Prompt Injection | Safety behavior bypassed |

## The principle

Assume the model will be fooled. Design the system so that being fooled doesn't matter.

Keyvar builds trust infrastructure for AI agents: evaluation before launch, enforceable limits in production, and an audit trail for every action. [keyvar.ai](https://keyvar.ai)
