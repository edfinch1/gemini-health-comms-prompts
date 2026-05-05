# Staff Escalation Drafter — Examples

> All examples below are fully synthetic. No real patient information, no real staff members, and no real incidents are referenced. All scenarios are fabricated for illustrative purposes only.

---

## Example 1 — Needs-attention (medication fridge temperature out of range)

### Input

```xml
<incident_notes>
Came in this morning, fridge temp log shows it went up to 9.4 degrees overnight from about 11pm to 4am. Door looked closed when I checked. Vaccines and a couple of other temp-sensitive meds inside. Not sure if power dipped or if the seal is going. We need to know what to do with the stock and probably get the fridge looked at.
</incident_notes>
<recipient_role>Practice Manager</recipient_role>
<severity>needs-attention</severity>
<sender_role>Practice Nurse</sender_role>
```

### Output

Subject: Vaccine fridge temperature excursion overnight — stock review needed

The vaccine fridge logged temperatures above the acceptable range overnight, and the affected stock needs a decision on use or quarantine before this morning's clinic.

Facts:
- Fridge temperature log shows readings up to 9.4 degrees between approximately 23:00 and 04:00.
- Door was closed on inspection this morning.
- Stored stock includes vaccines and other temperature-sensitive items.
- Cause of the excursion has not been established — potential power interruption or seal integrity not confirmed.

Recommended action:
- Quarantine the affected stock pending advice from the relevant cold-chain reference (e.g. Strive for 5 guidance or the supplier).
- Arrange a fridge service inspection today.
- Decide on a backup storage option until the fridge is cleared.

Note: this may require external reporting — please confirm with the relevant lead.

Sent on behalf of: Practice Nurse

---

## Example 2 — Urgent (patient left waiting room before being seen)

### Input

```xml
<incident_notes>
Patient J.M., DOB 04/08/1962, was booked in at 10am with the GP. Reception confirmed arrival. By the time the GP came out at 10:25 the patient wasn't there. Reception thinks they saw them leave around 10:15 but didn't say anything to anyone. Patient was here for follow-up on chest pain symptoms from a visit last week. Phone goes to voicemail. Don't know if we have a duty of care obligation to keep trying to reach them or what.
</incident_notes>
<recipient_role>Clinical Lead</recipient_role>
<severity>urgent</severity>
<sender_role>Reception</sender_role>
```

### Output

Subject: URGENT — Patient left waiting room before being seen, follow-up on prior chest pain presentation

A patient booked for follow-up on a prior chest pain presentation left the waiting room before being seen and is currently uncontactable.

Facts:
- Patient J.M., DOB 04/08/1962, booked for a 10:00 GP appointment.
- Arrival was confirmed at reception.
- Patient was observed leaving the waiting room at approximately 10:15.
- The GP came to call the patient at 10:25 and the patient was no longer present.
- The appointment was a follow-up on chest pain symptoms from a presentation in the prior week.
- A phone call to the patient has gone to voicemail.

Recommended action:
- Confirm the appropriate clinical follow-up pathway given the prior chest pain presentation.
- Decide on the next contact attempt — repeat call, SMS, emergency contact, or other.
- Document the missed appointment and the actions taken in the patient's file.

Note: this may require external reporting — please confirm with the relevant lead.

Sent on behalf of: Reception

---

## Example 3 — Informational (recurring clinic room scheduling conflict)

### Input

```xml
<incident_notes>
Room 3 has been double-booked across the chronic disease clinic and the wound care clinic three times in the last fortnight. Each time it's been resolved by moving wound care into Room 5 but Room 5 doesn't have the same setup so it adds 15 minutes per appointment. It's an ongoing scheduling rule issue, not a one-off.
</incident_notes>
<recipient_role>Practice Manager</recipient_role>
<severity>informational</severity>
<sender_role>Admin</sender_role>
```

### Output

Subject: Recurring Room 3 scheduling conflict between chronic disease and wound care clinics

A recurring scheduling conflict between two clinics is causing repeated room reallocation and lost time. Worth a review of the scheduling rules.

Facts:
- Room 3 has been double-booked between the chronic disease clinic and the wound care clinic on three occasions in the past fortnight.
- Each instance has been resolved by relocating the wound care clinic to Room 5.
- Room 5 lacks the wound care setup, adding approximately 15 minutes per appointment for setup and pack-down.
- The pattern indicates a scheduling-rule issue rather than isolated booking errors.

Recommended action:
- Review the current scheduling rules to identify the source of the overlap.
- Decide whether the scheduling rule, the clinic timings, or the room assignment needs to change.
- Confirm the change with both clinic leads before it is implemented.

Sent on behalf of: Admin
