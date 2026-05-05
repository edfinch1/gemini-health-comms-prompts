# gemini-health-comms-prompts

A reference library of Gemini Gems for Australian health sector communications, plus Claude Skills demonstrating the same prompt architecture on a different platform.

## What's in here

- **Gem 01 — Patient Language Translator.** Converts clinical or technical content into plain-English patient-facing messages, with a hard guardrail that flags anything requiring clinician judgement.
- **Gem 02 — Staff Escalation Drafter.** Turns rough incident notes into a structured internal email with a clear severity label, factual summary, and recommended action.
- **Gem 03 — Complaint Acknowledgement.** Drafts an empathetic, non-admissive first-response email to a patient complaint, with a serious-harm escalation flag.
- **Claude Skills reference.** Two `.md` modules in Anthropic's Claude Skill format showing the same input contract / reasoning / output contract / guardrail pattern on a different platform.

## How these are structured

Every Gem follows the same five-part architecture: a system-level role and audience definition, a block of hard constraints, an XML-tagged input contract, an explicit Chain-of-Thought reasoning scaffold the model walks through internally, and a deterministic output contract. The structure is identical across all three Gems so the deploying team can read one and recognise the pattern in the others.

XML tagging is used in the input contract so non-technical staff can paste content into a fixed template without breaking the prompt — the model parses tagged regions reliably even when the wrapped content is messy. Chain-of-Thought is used to force a separation between what the source content actually says, what the model is allowed to assert, and what the output is permitted to commit to on the organisation's behalf. The hard constraints live above the reasoning steps so the model is anchored to them before it begins composing.

## Why XML tags and CoT for healthcare comms

Healthcare communications fail in a specific way: the model fluently restates input as if it were confirmed fact, smooths over uncertainty, or implies a clinical interpretation that was never in the source. Tagged inputs give the model a deterministic surface to parse, which means staff can fill a template without prompt-engineering knowledge, and the model can reliably tell "what the patient said" apart from "what we have internally confirmed" apart from "what we are committing to." Chain-of-Thought reasoning steps then force the model to explicitly check, before drafting, whether anything in the input requires clinician judgement to translate safely — the exact failure mode that produces unsafe healthcare comms.

## Compliance posture

These prompts assume the deploying organisation has already confirmed its Gemini for Workspace data-handling settings (data residency, retention, training opt-out, audit logging) with its privacy officer before any of this is used on real content. No real patient data should be used during prompt testing or iteration; the example files in this repo are fully synthetic. The prompts are communication scaffolds — not clinical decision tools, not a replacement for human review before any output is sent to a patient or external recipient. Every Gem includes a guardrail that returns a fixed flag string when the input is outside its safe operating envelope; that flag is intended to route the work back to a named human, not to be silently overridden.

## About

AI and automation engineer based in Australia. Co-founder of an AI agency working with Australian SMEs on prompt-engineering, automation, and AI integration projects. Civil engineering background, software and AI working career.

- [LinkedIn](#)
- [Website](#)

## Licence

MIT — see [LICENSE](LICENSE).
