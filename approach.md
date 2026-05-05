# Approach — On-site engagement

## Brief

Build a robust Gemini prompt library for an Australian health-sector communications team, on-site at Camberwell, Melbourne, scoped as one full day or two half-days. The deliverable is a working set of Gemini Gems covering the team's highest-volume patient-facing and internal communication patterns, with documented guardrails and a written runbook for the team.

## Honest scoping note

A full audit, a comprehensive prompt library, accuracy red-teaming, settings review, and team handover is realistically more than eight hours of work if the bar is unsupervised production use in a healthcare context. The day is scoped to ship a strong v1 covering the highest-volume comms patterns, with every guardrail tested, plus a written backlog of v2 items (lower-frequency patterns, multilingual variants, deeper red-teaming, integration work) for a follow-up session. Better to ship three Gems that have been adversarially tested than ten that have not.

## Day plan

| Time | Activity | Output |
|---|---|---|
| 0:00–0:45 | Audit current comms flows: short interviews with two or three staff, sample review of recent (de-identified) comms across patient-facing and internal channels | Prioritised list of comms patterns by volume and risk |
| 0:45–1:15 | Prioritisation and scope lock: agree which three to five patterns make the v1 cut | Agreed v1 prompt list, signed off by the named tone owner |
| 1:15–4:30 | Build Gems: system prompts, XML input templates, reasoning scaffolds, output contracts, hard constraints, escalation flags | Working Gems in the team's Workspace, named and described |
| 4:30–5:30 | Red-team testing: ambiguous inputs, hostile complaints, clinical-sounding queries that must be deflected, prompt-injection attempts in patient-supplied text | Test log with input, expected behaviour, observed behaviour, and revisions made |
| 5:30–6:00 | Workspace and Gemini admin settings review: data residency, retention, training opt-out, audit logging, sharing scope on each Gem | Settings checklist confirmed and signed off |
| 6:00–7:00 | Handover doc and team walkthrough: written runbook covering when to use each Gem, when not to, how to escalate when a guardrail fires, how to log issues | Written runbook plus live demo with the team |
| 7:00–8:00 | Buffer plus v2 backlog write-up | Prioritised next-session list with effort estimates |

## What I'd want from them before day one

- Five to ten anonymised real comms examples per pattern under consideration — actual phrasing the team uses, with patient identifiers stripped.
- A named owner for tone sign-off — usually the practice manager, patient relations lead, or clinical lead — empowered to make final calls during the day.
- Confirmation of the Workspace edition in use, and admin access to Gemini settings for the day.
- A non-production Gemini workspace or sandbox to build and test in, so nothing being iterated on during the day is visible to live users.
- A written list of patterns the team explicitly does not want in scope (e.g. anything involving prescriptions, results delivery, billing disputes) — surfaced before the day starts, not discovered during it.

## Out of scope for the day

- Integration with the EHR or practice management system.
- Formal clinical-safety review or sign-off — these prompts are communication scaffolds, and any clinical-safety process the organisation runs is separate from this work.
- Multilingual variants — English-language v1 only; translation-quality work is its own engagement.
- Automated send pipelines — every output is reviewed by a human before send in v1.
- Long-term monitoring, drift detection, or ongoing prompt maintenance — covered in a separate retainer arrangement if useful.
