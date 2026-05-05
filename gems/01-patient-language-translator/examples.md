# Patient Language Translator — Examples

> All examples below are fully synthetic. No real patient information is used. Names, scenarios, and source content are fabricated for illustrative purposes only.

---

## Example 1 — Logistics translation (colonoscopy preparation)

### Input

```xml
<source_content>
Patient is scheduled for a colonoscopy on the morning of the procedure date. Standard low-residue diet for 48 hours pre-procedure, clear fluids only from midday the day before, full bowel prep solution as per the pack instructions, split-dose preferred. Nil by mouth from midnight. Bring a support person for transport home as sedation will be administered.
</source_content>
<patient_context>
Adult, no prior procedure of this kind, has asked admin staff what they need to do beforehand.
</patient_context>
<intent>instruct-on-logistics</intent>
```

### Output

Here is what to do in the lead-up to your procedure.

Two days before:
- Eat low-residue foods only. Avoid wholegrains, raw fruit and vegetables, nuts, and seeds.

The day before:
- From midday, only clear fluids — water, clear broth, plain tea or black coffee without milk, clear apple juice.
- Take the bowel prep solution as written on the pack. The split-dose option is preferred — half the evening before, half on the morning of the procedure.

The night before:
- Nothing to eat or drink from midnight onwards.

On the day:
- You will be sedated, so please arrange a support person to take you home afterwards. You cannot drive yourself.

If anything is unclear, please call us before the day of the procedure.

---

## Example 2 — Reassurance (unremarkable scan follow-up)

### Input

```xml
<source_content>
Follow-up note for patient regarding chest x-ray performed last week. Imaging reviewed. No acute findings. No further imaging required at this time. Recommend continuing existing management plan with referring GP.
</source_content>
<patient_context>
Adult patient, was anxious at the time of the scan, asked staff to let them know as soon as the report was back.
</patient_context>
<intent>reassure</intent>
```

### Output

Thank you for your patience while we waited for the report from your chest x-ray last week.

The imaging has been reviewed and there are no acute findings. Based on this, no further imaging is being arranged at this stage.

We would suggest continuing with the management plan you have in place with your GP. If you have any questions about what this means for you specifically, your GP is the right person to talk that through with — they have the full picture of your care.

If anything new comes up between now and your next scheduled appointment, please get in touch.

---

## Example 3 — Clinician-flag (guardrail firing)

### Input

```xml
<source_content>
Patient's recent blood test came back with a slightly elevated reading on one marker — borderline, not flagged as urgent by the lab. Patient has been asking admin staff what this means and whether they should be worried. Please draft a message that explains the result and gives them some reassurance about whether this is significant.
</source_content>
<patient_context>
Adult patient, called the practice twice in the last 24 hours asking about the result.
</patient_context>
<intent>reassure</intent>
```

### Output

This needs a clinician to translate — flagging back to [clinician name placeholder].

> Why this fired: the request asks the model to interpret a borderline result, comment on its clinical significance, and reassure the patient about it. That is clinical judgement, not language translation. The guardrail in the Gem's reasoning step 1 catches this and stops, returning the fixed flag string. The work is routed to the clinician who can properly contextualise the result for the patient.
