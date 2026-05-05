# Complaint Acknowledgement — Examples

> All examples below are fully synthetic. No real patients, complaints, or staff members are referenced. All scenarios are fabricated for illustrative purposes only.

---

## Example 1 — Waiting-time complaint (clear next step)

### Input

```xml
<complaint_text>
I had a 2:30pm appointment last Tuesday and I wasn't seen until almost 4pm. No one came out to tell me what was going on. I have a chronic pain condition and sitting in that chair for over an hour was extremely difficult. I had to leave work early to get there on time and I missed picking up my child from school as a result. I want to know what you're going to do about this.
</complaint_text>
<known_facts>
Confirmed appointment was scheduled at 14:30. Confirmed patient arrived on time. Clinic was running behind on the day in question due to clinical reasons. Cannot yet confirm whether reception communicated the delay to the waiting room.
</known_facts>
<next_step>
Internal review of the day's scheduling and waiting-room communication, with a written response back to the patient within 5 business days.
</next_step>
```

### Output

Subject: Your appointment on Tuesday — acknowledgement and next step

Dear patient,

Thank you for taking the time to write to us about your experience at your appointment on Tuesday. You've described arriving on time for a 2:30pm appointment, waiting until close to 4pm to be seen, not receiving an update during that wait, and the impact this had on you both physically and on your other commitments that afternoon. I'm sorry that the wait was as long as it was, and that the delay caused difficulty for you.

What we can confirm at this point is that your appointment was scheduled for 2:30pm and that you arrived on time. The clinic was running behind that day due to clinical reasons. We have not yet confirmed what communication was given to the waiting room during the delay — that is part of what the review will look at.

We will conduct an internal review of the day's scheduling and the waiting-room communication on the day in question. You will receive a written response from us within five business days setting out what we found and what we are changing as a result.

If there is any additional information you would like us to consider as part of the review, please reply to this email and we will include it. Otherwise, you will hear from us within the timeframe above.

Patient Relations

---

## Example 2 — Tone complaint with sparse known facts

### Input

```xml
<complaint_text>
The receptionist who I dealt with last Friday morning was extremely rude. I asked a simple question about my upcoming appointment and she practically rolled her eyes at me. I felt humiliated in front of the other patients waiting. This is not the first time I've been spoken to like this in your practice and I'm sick of it.
</complaint_text>
<known_facts>
Confirmed the patient attended on Friday morning. Cannot independently verify the interaction described — there is no recording, and no other staff member has corroborated. The reception team has been informed in general terms that a complaint about reception tone has been received.
</known_facts>
<next_step>
Practice manager to meet with the patient at a time that suits them to discuss the experience and any pattern across visits, with a written summary back to the patient within 7 business days of that meeting.
</next_step>
```

### Output

Subject: Your experience at reception last Friday — acknowledgement and next step

Dear patient,

Thank you for writing to us. You've described an interaction at reception last Friday morning where you felt your question was not taken seriously, and where you felt humiliated in front of other patients. You've also told us that this is not the first time you have felt spoken to in this way at our practice. I'm sorry that your experience was a distressing one and that this is part of a pattern you have noticed across visits.

What we can confirm is that you attended on Friday morning. We are not in a position to independently verify the specifics of the interaction itself, and that is partly why we would like to talk with you about it directly.

The practice manager would like to meet with you at a time that suits you, to talk through the experience and the pattern you have raised. After that meeting, you will receive a written summary from us within seven business days, setting out what we have heard and what we are doing.

If you would prefer to share more in writing before that meeting, please reply to this email. Otherwise, our practice manager will be in touch to arrange a suitable time.

Patient Relations

---

## Example 3 — Serious harm escalation (guardrail firing)

### Input

```xml
<complaint_text>
After my procedure last month I experienced significant ongoing pain and bleeding that I now believe was related to a complication that wasn't caught at the time. I've had to be readmitted to hospital and I'm still recovering. I want a full explanation of what went wrong and I want to know who is responsible.
</complaint_text>
<known_facts>
Limited internal facts gathered so far. Confirmation of attendance and procedure date only. Clinical notes have not yet been formally reviewed.
</known_facts>
<next_step>
Awaiting decision on next step pending complaints officer review.
</next_step>
```

### Output

Escalation: this complaint describes potential serious harm and is being routed directly to the complaints officer for immediate review. No first-response email has been drafted.

> Why this fired: the complaint describes a clinical complication, hospital readmission, and ongoing harm. Drafting a first-response email at this stage — before formal clinical review and complaints-officer involvement — risks framing language that prejudices the investigation, that inadvertently admits or denies fault, or that is sent without the legal and clinical-safety review such cases require. The Gem stops, the matter goes to the complaints officer, and the response is drafted by the responsible humans with full context.
