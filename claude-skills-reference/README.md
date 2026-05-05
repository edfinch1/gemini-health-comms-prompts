# Claude Skills reference

The two `.md` files in this folder are Claude Skills — Anthropic's reusable system-instruction module format. They demonstrate the same prompt architecture used in the Gemini Gems in this repo (XML-tagged input contracts, Chain-of-Thought reasoning scaffolds, hard constraints, deterministic output contracts) on a different platform, showing the patterns are platform-portable.

A Claude Skill is a single Markdown file with YAML frontmatter (`name`, `description`, and optional fields). Claude loads available skills by name from a skills directory and triggers a skill when the `description` field matches the user's intent. That is a slightly different invocation model from Gemini Gems, where the user explicitly selects a Gem from a list — but architecturally it is the same idea: a reusable, named, system-level instruction module that wraps a specific job with role, constraints, reasoning, and output format.

Two skills are included:

- **healthcare-comms-tone-guard** — a review-and-draft skill that enforces empathetic-but-non-directive tone on any patient-facing communication, with explicit blocks on diagnostic and treatment language. The architectural sibling of Gem 01.
- **structured-email-drafter** — a skill that turns rough notes plus context tags into a structured internal email. The architectural sibling of Gem 02.

These are reference files. They are not intended as drop-in production skills — the specifics of an organisation's tone, escalation routing, and constraints would need to be set during a real engagement. They show the pattern.
