# Away AI - Agentic Fare Negotiation & Booking Guardrail Trace (Concept)

An unofficial engineering concept built by **Khushboo Malik** for Away AI (`heyaway.ai`).

> I was reading about how Away AI negotiates flight fares across online and offline travel networks and thought about what makes travelers trust an autonomous booking agent with real payments. So I built a small policy guardrail simulator showing target fare checks, baggage/refund rules, and an explicit approval pause before charging a card.

## What it demonstrates
- **Multi-Source Fare Negotiation Trace**: Compares OTA, NDC direct, and consolidator quotes with live policy rule checks (non-stop preference, cabin baggage, cancellation fee ceiling).
- **Pre-Booking Payment Guardrail**: Pauses autonomously before card tokenization if a fare violates a refundability rule or exceeds the target price cap, requiring human sign-off.
- **Security Hygiene**: Uses masked card/API placeholders (`card_tok_••••(sample_masked)`).

## Live Demo
https://khushboo-malik.github.io/away-fare-negotiation-guardrail/
