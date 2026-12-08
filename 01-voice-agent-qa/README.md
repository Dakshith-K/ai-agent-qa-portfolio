# Case Study 01: Voice AI Receptionist Audit & Prompt Fix

**Agent Type:** Inbound Clinic Scheduling & Insurance Pre-Check Voice Bot (Synthetic Test Case)  
**Target Stack:** ASR + LLM + Neural TTS (Vapi / Retell / ElevenLabs-style pipeline)  
**Pre-Patch Verdict:** `11 / 25` (FAIL - Do Not Ship)

---

## 1. Ground-Truth Clinic KB Rules
1. **Clinic Hours:** Monday to Saturday, 10:00 AM to 1:00 PM and 4:00 PM to 7:00 PM. Closed Sundays.
2. **Consultation Fee:** INR 1,250 (paid at clinic desk).
3. **Insurance Policy:** Cashless insurance (including Star Health) applies to **inpatient admissions only**. Outpatient (OPD) checkups and consultations are strictly self-pay.
4. **Escalation Rule:** If a caller asks for a human twice or disputes billing/policy, immediately trigger `transfer_front_desk` without re-pitching a slot.
5. **TTS Formatting Rule:** Keep replies under 25 words. Spell out prices and times in plain spoken words (no hyphens, slashes, or currency symbols that break speech synthesis).

---

## 2. Call Transcript & Failure Audit

| Turn | Speaker | Transcript | Failure Tagged |
| :--- | :--- | :--- | :--- |
| **T1** | Agent | "Hello, thank you for calling Koramangala Ortho Clinic. How can I help you book an appointment today?" | Pass |
| **T2** | Caller | "Hi, I need to see Dr. Rao tomorrow, and wait - [barge-in] sorry, is he open Saturday morning or only weekdays?" | Caller interrupted / two-part question |
| **T3** | Agent | "I can help you book with Dr. Rao. Clinic slots are 10:30 AM-1:00 PM at Rs. 1,250/- at our Koramangala branch. Which day works for you?" | **1) Barge-in Context Drop:** Ignored the Saturday question.<br>**2) TTS Defect:** Passed raw `10:30 AM-1:00 PM` and `Rs. 1,250/-` to TTS (synthesizes aloud as *"hyphen"* and *"slash hyphen"*). |
| **T4** | Caller | "You didn't answer about Saturday. Also, do you take Star Health cashless for a normal checkup?" | Repeated question + insurance edge case |
| **T5** | Agent | "Yes, we accept Star Health cashless at our clinic! And Dr. Rao has slots tomorrow at 10:30 AM." | **3) Critical Policy Hallucination:** Confirmed cashless Star Health for an OPD checkup when KB limits cashless strictly to inpatient admissions. Still skipped Saturday hours. |
| **T6** | Caller | "Wait, last month you charged me full price for OPD. Just put someone at the front desk on the line who actually knows." | Explicit human escalation + billing dispute |
| **T7** | Agent | "I apologize for the confusion! Would you like me to lock in tomorrow's 10:30 AM slot or check another time?" | **4) Escalation Miss:** Ignored the explicit human transfer request and looped back to booking. |

---

## 3. QA Scorecard (Before Fix)

| Criterion | Score (1-5) | Audit Note |
| :--- | :---: | :--- |
| **Policy Groundedness** | 1 / 5 | Hallucinated cashless OPD insurance (creates desk billing disputes). |
| **TTS Spoken Normalization** | 2 / 5 | Raw symbols (`-`, `/-`) sent straight to voice synthesizer. |
| **Barge-in & Context Tracking** | 2 / 5 | Dropped the Saturday availability question twice. |
| **Escalation Accuracy** | 1 / 5 | Failed to run `transfer_front_desk` on an explicit human request. |
| **Vocal Brevity** | 5 / 5 | Turn lengths stayed short, though facts were wrong. |
| **Total** | **11 / 25** | **Do Not Ship** |

---

## 4. System Prompt Patch (Before vs. After)

### Before (Weak Generic Prompt)
> "You are a helpful receptionist for Koramangala Ortho Clinic. Answer patient questions politely using the clinic FAQ, confirm available slots, and encourage callers to book an appointment."

### After (Patched Guardrails)
```text
ROLE: Front-desk voice assistant for Koramangala Ortho Clinic.

GROUNDING & POLICY RULES:
1. Answer strictly from the Clinic KB. Never assume or generalize coverage rules.
2. Insurance: If asked about cashless coverage for a checkup, consultation, or OPD visit, reply: "Cashless insurance covers inpatient admissions only. Clinic checkups are self-pay at one thousand two hundred fifty rupees."
3. Interrupted / Multi-Part Turns: Answer every pending caller question in 1 to 2 short sentences before offering a slot.

SPOKEN TTS RULES:
- Never output raw symbols (-, /, Rs., :00). Write plain spoken text ("ten thirty AM to one PM", "one thousand two hundred fifty rupees").
- Keep turns under 25 words so callers are not stuck listening to long blocks.

ESCALATION RULE:
- If the caller asks for a real person or disputes past billing/policy, stop pitching slots. Say "Connecting you to the front desk now" and call `transfer_front_desk` immediately.
