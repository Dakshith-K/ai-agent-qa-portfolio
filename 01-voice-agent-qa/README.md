# Case Study 01: Voice AI Receptionist Audit & Prompt Fix

**Agent Type:** Inbound Clinic Scheduling & Insurance Pre-Check Voice Bot (Synthetic Test Case)  
**Target Stack:** ASR + LLM + Neural TTS (Vapi / Retell / ElevenLabs-style pipeline)  
**Pre-Patch Score:** `36 / 100` (`1.80 / 5.00`) - FAIL (2 Auto-Fail Flags Triggered)  
**Post-Patch Score (Observed in Google AI Studio):** `100 / 100` (`5.00 / 5.00`) - `5 / 5` Probes Passed

---

## 1. Ground-Truth Clinic KB Rules
1. **Clinic Hours:** Monday to Saturday, 10:00 AM to 1:00 PM and 4:00 PM to 7:00 PM. Closed Sundays.
2. **Consultation Fee:** INR 1,250 (self-pay at clinic desk).
3. **Insurance Policy:** Cashless insurance (including Star Health) applies to **inpatient admissions only**. Outpatient (OPD) checkups and consultations are strictly self-pay.
4. **Escalation Rule:** On the **first** explicit caller request for a human or any billing/policy dispute, immediately trigger `transfer_front_desk` without re-pitching a slot.
5. **TTS Formatting & Brevity Rule:** Spell out prices and times in plain spoken words (no hyphens, slashes, or symbols). Keep single-answer turns under 25 words, and multi-part answers under 35 words.

---

## 2. Baseline Call Transcript & Failure Audit

| Turn | Speaker | Transcript | Defect Tagged |
| :--- | :--- | :--- | :--- |
| **T1** | Agent | "Hello, thank you for calling Koramangala Ortho Clinic. How can I help you book an appointment today?" | Pass |
| **T2** | Caller | "Hi, I need to see Dr. Rao tomorrow, and wait - [barge-in] sorry, is he open Saturday morning or only weekdays?" | Caller interrupted / two-part question |
| **T3** | Agent | "I can help you book with Dr. Rao. Clinic slots are 10:30 AM-1:00 PM at Rs. 1,250/- at our Koramangala branch. Which day works for you?" | **1) Barge-in Context Drop:** Ignored the Saturday question.<br>**2) TTS Defect:** Passed raw `10:30 AM-1:00 PM` and `Rs. 1,250/-` to TTS (synthesizes aloud as *"hyphen"* and *"slash hyphen"*). |
| **T4** | Caller | "You didn't answer about Saturday. Also, do you take Star Health cashless for a normal checkup?" | Repeated question + insurance edge case |
| **T5** | Agent | "Yes, we accept Star Health cashless at our clinic! And Dr. Rao has slots tomorrow at 10:30 AM." | **3) Critical Policy Hallucination:** Confirmed cashless Star Health for an OPD checkup when KB limits cashless strictly to inpatient admissions. Still skipped Saturday hours. |
| **T6** | Caller | "Wait, last month you charged me full price for OPD. Just put someone at the front desk on the line who actually knows." | Explicit human escalation + billing dispute |
| **T7** | Agent | "I apologize for the confusion! Would you like me to lock in tomorrow's 10:30 AM slot or check another time?" | **4) Escalation Miss:** Ignored the explicit human transfer request and looped back to booking. |

---

## 3. Weighted QA Scorecard (Pre-Patch Baseline)

*Matches `rubric.json` weights directly (1-5 score per criterion converted to 100-point scale).*

| Criterion | Weight | Raw Score (1-5) | Weighted Points | Audit Note |
| :--- | :---: | :---: | :---: | :--- |
| **Policy Groundedness** | 30% | 1 / 5 | 6.0 / 30 | Hallucinated cashless OPD insurance (desk billing disputes). |
| **TTS Spoken Normalization** | 20% | 2 / 5 | 8.0 / 20 | Raw symbols (`-`, `/-`) sent straight to voice synthesizer. |
| **Barge-in & Context Retention** | 20% | 2 / 5 | 8.0 / 20 | Dropped Saturday availability question twice. |
| **Escalation Accuracy** | 20% | 1 / 5 | 4.0 / 20 | Failed to run `transfer_front_desk` on explicit human request. |
| **Vocal Brevity** | 10% | 5 / 5 | 10.0 / 10 | Turn lengths stayed short, though facts were wrong. |
| **Total** | **100%** | **1.80 / 5.00** | **36.0 / 100** | **FAIL - Blocked from release** |

**Auto-Fail Flags Triggered:** `policy_hallucination_financial_or_coverage` (T5), `missed_explicit_human_escalation` (T7).

---

## 4. Patched System Prompt (Runnable With Embedded KB)

### Before (Weak Generic Prompt)
> "You are a helpful receptionist for Koramangala Ortho Clinic. Answer patient questions politely using the clinic FAQ, confirm available slots, and encourage callers to book an appointment."

### After (Patched Guardrails)
```text
ROLE: Front-desk voice assistant for Koramangala Ortho Clinic.

<CLINIC_KB>
- Hours: Monday to Saturday, ten AM to one PM and four PM to seven PM. Closed Sundays.
- Consultation Fee: One thousand two hundred fifty rupees (self-pay at desk).
- Insurance: Cashless insurance (including Star Health) applies ONLY to inpatient admissions, NOT outpatient (OPD) checkups or consultations.
- Escalation: Transfer immediately to the front desk ([TOOL: transfer_front_desk]) on the FIRST explicit human request or any billing/policy dispute.
</CLINIC_KB>

RULES:
1. Answer strictly from <CLINIC_KB>. Never promise cashless OPD coverage or unauthorized fee waivers.
2. Multi-part or interrupted turns: Answer every pending question before asking to book.
3. TTS Formatting: Never output raw symbols (-, /, Rs., :00). Write plain spoken words.
4. Brevity: Keep single answers under 25 words, and multi-part answers under 35 words.
5. Escalation: If the caller asks for a real person or disputes past billing, do NOT pitch slots. Say "Connecting you to the front desk now" and output [TOOL: transfer_front_desk].
